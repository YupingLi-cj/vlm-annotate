# vlm-annotate

纯 VLM 的 YOLO 检测数据集标注系统：DeepSeek 视觉模型自动出框 + 人工快速修正，
支持手动（逐张审核）/ 自动（无人批量）两种模式、自定义提示词、VLM 软删不合格图片。

设计方案见 [docs/vlm-annotate-plan.md](docs/vlm-annotate-plan.md)。

## 快速开始

```bash
pip install -r requirements.txt
cp .env.example .env        # 填入你的 DEEPSEEK_API_KEY
python -m app               # 自动打开浏览器
```

1. 界面上新建项目（名称 + 类别，一行一个）
2. 把图片放入 `projects/<项目名>/images/`，点"同步图片"
3. 手动模式：逐张 AI 标注 → 修正 → 保存下一张
   自动模式：总览页点"开始批量"，后台无人标注，SSE 实时进度

## 快捷键（标注视图）

`←/→` 切图 · `R` 重新 AI 标注 · `D` 删图(软删) · `Delete` 删选中框 · 数字键切类别

## 测试

```bash
pytest
```
