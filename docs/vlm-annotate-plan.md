# VLM YOLO 标注系统（vlm-annotate）设计方案

> 状态：已与用户确认定稿
> 日期：2025-11-16

## 1. 背景与目标

为个人 YOLO 检测数据集制作开发一套"纯 VLM"标注系统：

- **纯 VLM**：检测框完全由视觉大模型生成，不做任何本地 CV 辅助（无边缘检测、无传统检测模型预标注）
- VLM 明知不完美，因此**人工兜底修正**是核心工作流
- 单人单机使用，数据规模 1000 ~ 10000 张

## 2. 已确认的关键决策

| 决策点 | 结论 |
|---|---|
| 部署形态 | 本地 Web 应用（Python 后端 + 浏览器前端），个人使用无用户系统 |
| VLM 提供商 | DeepSeek 官方 API，`deepseek-flash`（DeepSeek-V4.1-Flash，原生多模态），OpenAI 兼容格式，base64 传图 |
| 类别体系 | 预定义类别，写入提示词（占位符 `{classes}` 注入），输出映射到固定 class_id |
| 任务格式 | YOLO detect：`labels/*.txt` 每行 `class_id cx cy w h`（归一化，Ultralytics 风格）；空 txt = 合法负样本 |
| 手动模式 | 人在回路：VLM 标一张 → 当场审核修正 → 点"下一张"→ VLM 标下一张 |
| 自动模式 | 无人值守：后台单线程连续标注整个文件夹直到完成，事后可再人工修 |
| 删图 | 图片质量不合格（模糊/损坏等，标准由提示词自定义）时 VLM 返回 rejected，系统**软删除**（移入 `rejected/`，可查看原因、可恢复），绝不物理删除 |
| 并发 | 单线程顺序调用，时间慢可接受；必须支持断点续跑、跳过已处理 |
| 前端交互 | 原生 HTML/JS + Canvas（不用 Gradio/Streamlit，画框/拖框/快捷键需要精细交互控制） |
| 状态存储 | SQLite（审核状态、进度、失败记录），不怕写坏 |
| API 配置 | `.env`：`DEEPSEEK_API_KEY` / `BASE_URL` / `MODEL`，可切换任何 OpenAI 兼容提供商 |

## 3. 架构

```
浏览器 (原生 HTML/JS + Canvas)
    │ HTTP / SSE（批量进度推送）
FastAPI 后端 (Python, 单进程)
    │ OpenAI 兼容 SDK
DeepSeek API (deepseek-flash)
SQLite (projects/state.db)
```

## 4. 数据目录结构（项目制）

```
projects/
  <数据集名>/
    project.json    # 类别列表、提示词模板、删图质量标准、可选模型覆盖
    images/         # 原图（只读，永不改动）
    labels/         # YOLO txt，与图片同名
    rejected/       # 软删除图片（含 VLM 给出的拒绝原因，存 state.db）
    thumbs/         # 缩略图缓存（懒生成，最长边 320）
    (状态存全局 projects/state.db)
```

图片状态机（state.db 中每张图一个状态）：

```
unprocessed ──AI标注──> auto_done ──人工保存──> reviewed
     │                     │
     └──AI标注失败──> failed ──重试──> unprocessed
     │
     └──VLM判不合格/手动删图──> rejected ──恢复──> (labels 存在则 auto_done，否则 unprocessed)
```

`project.json` 结构：

```json
{
  "name": "我的数据集",
  "classes": ["dog", "cat"],
  "prompt_template": "……{classes}……（用户自定义，内置默认模板）",
  "reject_criteria": "严重模糊、过曝、损坏……（用户自定义）",
  "model": null
}
```

## 5. VLM 调用设计

### 5.1 提示词

- 模板可自定义，占位符 `{classes}` 渲染为类别列表；删图质量标准独立字段注入
- 要求只输出 JSON

### 5.2 返回协议

```json
{ "quality": "ok", "boxes": [ {"label": "dog", "bbox": [x1, y1, x2, y2]} ] }
{ "quality": "rejected", "reason": "严重模糊", "boxes": [] }
```

- **坐标用 0~1000 归一化整数**（VLM 输出比 0~1 浮点/原始像素更稳），左上/右下角点
- 后端换算：`÷1000 → 0~1 归一化 xyxy → YOLO cx cy w h`，越界裁剪、x1>x2 自动交换、退化框（宽/高≤0）丢弃并记 warning

### 5.3 传图

- Pillow 预处理：EXIF 转正 → 最长边 > 1568 缩放 → JPEG 质量 85（省 token/带宽，单图 API 上限 384 tokens 反正会内部分辨率）
- 优先带 `response_format={"type":"json_object"}`，API 不支持则自动降级为纯提示词约束

### 5.4 错误处理

- 网络失败 / JSON 解析失败：重试 2 次（指数退避），仍失败标记 `failed` 并记录错误，不阻塞批量后续图片
- 图片损坏：直接 `failed`
- 解析出的 label 不在类别表中：跳过该框记 warning，不整体失败
- 无 API key：启动时终端警告 + 前端横幅提示

## 6. 界面（两个视图）

### ① 标注/审核视图（手动模式主战场）

- 左侧 Canvas：显示图 + 框（类别配色区分）；空白处拖拽画新框（当前选中类别）、点选框拖动/八手柄缩放、Delete 删框、滚轮缩放、右键拖平移
- 右侧栏：类别面板（点击/数字键切换当前类别）、框列表（联动选中/删除）、提示词编辑器（含质量标准，保存即更新 project.json）
- 按钮组：`AI 重新标注(R)`、`保存并下一张(→)`、`删图(D)`
- 快捷键：`←/→` 切图、`R` 重标、`D` 删图、`Delete` 删框、数字键选类别
- 顶部进度：当前第 N / 待处理总数

### ② 总览/批量视图（自动模式入口）

- 批量控制：开始 / 暂停按钮、SSE 实时进度（已处理 x/剩余 y、最近活动）
- 统计卡片：unprocessed / auto_done / reviewed / rejected / failed 五色计数
- 图片网格：按状态筛选 + 分页，缩略图 + 状态角标，点击跳标注视图修正
- rejected 图片墙：原图 + VLM 拒绝原因 + 一键恢复
- failed 列表：错误信息 + 单张重试 / 全部重试

## 7. 核心数据流

- **手动**：进入视图 → 拉取未审核队列（auto_done 优先，其次 unprocessed）→ unprocessed 的自动触发 AI 标注 → 渲染框 → 用户修正 → 保存（状态 reviewed）→ 下一张
- **自动**：后台线程逐张：`跳过非 unprocessed → 调 VLM → 存框(auto_done) 或软删(rejected)`；SSE 推进度；暂停/中断后重启只处理剩余 unprocessed（**断点续跑天然成立**）
- 自动跑完后可在手动模式从第一张未审核继续人工过一遍

## 8. 项目文件结构

```
vlm_annotate/
├── app/                        # 所有源码（后端+前端）
│   ├── __init__.py
│   ├── __main__.py             # python -m app 启动（起服务+开浏览器）
│   ├── main.py                 # FastAPI 应用、路由注册、挂载 static/ 与 /media
│   ├── settings.py             # 读 .env
│   ├── db.py                   # SQLite 状态表 CRUD
│   ├── schemas.py              # pydantic 模型
│   ├── vlm/
│   │   ├── client.py           # DeepSeek 客户端：重试退避、json_object 降级
│   │   ├── prompt.py           # 提示词模板渲染
│   │   └── parse.py            # JSON 容错解析、坐标换算、YOLO txt 读写
│   ├── services/
│   │   ├── project_service.py  # 项目 CRUD、project.json 校验、图片同步入库
│   │   ├── annotate_service.py # 单张标注流水线、软删/恢复
│   │   ├── batch_service.py    # 自动模式后台线程、进度状态
│   │   └── image_service.py    # 传图预处理、缩略图懒生成
│   ├── routers/
│   │   ├── projects.py         # /api/projects CRUD + sync
│   │   ├── annotate.py         # files/label/save/reject/restore/ai-annotate/retry
│   │   ├── batch.py            # start/pause + SSE events
│   │   └── images.py           # 网格分页列表
│   └── static/                 # 前端（index.html / css / js×5）
├── tests/                      # pytest：coords / yolo_io / parse / prompt
├── docs/vlm-annotate-plan.md   # 本文档
├── requirements.txt
├── .env.example
├── .gitignore                  # 忽略 projects/、.env
└── README.md
```

## 9. API 摘要

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | /api/projects | 项目列表（含统计） |
| POST | /api/projects | 创建（name + classes） |
| GET/PUT | /api/projects/{p} | 读取/更新 project.json |
| POST | /api/projects/{p}/sync | 扫描 images/ 新图入库 |
| GET | /api/projects/{p}/files?status= | 文件名+状态列表（标注队列） |
| GET | /api/projects/{p}/label?filename= | 读 YOLO txt → 归一化 xyxy 框 |
| POST | /api/projects/{p}/save | 保存修正框，状态→reviewed |
| POST | /api/projects/{p}/reject | 软删除（移 rejected/） |
| POST | /api/projects/{p}/restore | 恢复 |
| POST | /api/projects/{p}/ai-annotate | 同步触发单张 AI 标注 |
| POST | /api/projects/{p}/retry-failed | failed 全部重置为 unprocessed |
| POST | /api/projects/{p}/batch/start / pause | 自动模式控制 |
| GET | /api/batch/events?project= | SSE 进度推送（0.5s） |
| GET | /media/... | 原图/缩略图静态服务 |

前后端传输框统一用 **0~1 归一化 xyxy**，落盘才转 YOLO cx cy w h。

## 10. 测试方案

- pytest 单元测试（纯逻辑、不调 API、不花钱）：
  - `test_coords.py`：0~1000 → 归一化换算、xyxy↔xywh、越界裁剪、角点交换
  - `test_parse.py`：标准 JSON、markdown 围栏剥离、前后杂质截取、坏 bbox、未知 label 跳过
  - `test_prompt.py`：占位符渲染、类别注入
  - `test_yolo_io.py`：txt 读写往返一致
- VLM 真实调用：少量图片手动验收（不在自动化测试内）

## 11. 明确不做（范围外）

- 多用户 / 权限系统
- 并发批量调用（单线程够用，成本可控）
- 分割（seg）/ 旋转框（OBB）/ 关键点（pose）
- 物理删除图片、删除 labels 的 UI 入口
- 模型训练 / 导出训练脚本（只产出标准 YOLO 数据集目录）
