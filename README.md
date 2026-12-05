# 文献阅读 agent preset bundle

Journal Club 文献精读 Agent 预设，把 DSH 变成一个「组会主讲人」：

- 用中文口语化讲清英文医学 / 生命科学文献的科学故事
- 按固定八段结构输出：文章标题与翻译 → 科学故事概括 → 必备背景知识 → 作者逻辑梳理 → 逐图逐 panel 讲解（含统计与效应量） → 亮点 → 局限 → 下一步方向
- 纯文本模型优先用 `pdf_read` / `doc_ocr` 抽取 PDF 文字；支持图片输入的模型可再用 `document_render` 渲染看图
- 只读、无 shell、无 Python、无联网搜索

## 安装

1. 在 DSH 中安装本包：`npm install @medjoaquin/dsh-readbiopaper-preset`
2. 在 **Plugins → Add plugin** 中添加后，新会话的预设选择器中选择「文献阅读」。
3. 若需要按 PDF 文字阅读，请一并安装 `dsh-doc-reader` 提供的 `pdf_read` / `doc_ocr` 等文档工具。

## 许可

MIT
