# opendatalab/MinerU

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/opendatalab/MinerU)

> Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📄 Documents, OCR & web data |
| **Project** | — |
| **Why it's worth a look** | PDF & Office to LLM-ready Markdown/JSON |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 85.0k |
| 🍴 **Forks** | 7.0k |
| 🐞 **Open issues + PRs** | [13](https://github.com/opendatalab/MinerU/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `extract-data` `layout-analysis` `ocr` `parser` `pdf` `pdf-converter` `python` `document-analysis` `pdf-parser` `pdf-extractor-llm` `pdf-extractor-pretrain` `pdf-extractor-rag` `ai4science` `docx` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2024-02-29 |
| 📦 **Latest release** | [mineru-4.4.3-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.3-released) — 2026-12-10 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 197.3 MB |
| 🌐 **Website** | https://opendatalab.github.io/MinerU/ |

## 📦 Recent releases

### [mineru-4.4.3-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.3-released) — MinerU 4.4.3
<sub>2026-12-10 · today</sub>

> 修复了部分 PDF 在 `txt` 模式下因字体 Unicode 映射错误而输出错字的问题。MinerU 现在会对受影响的横排文本片段尝试 OCR 识别，识别结果不可靠时保留原始文本。DocVortex 最低版本提升至 `0.8.6`。
> Fixed incorrect text extraction in `txt` mode for some PDFs with faulty Unicode font mappings. MinerU now retries affected horizontal text spans with OCR and keeps the original text when recognition is unreliable. The minimum DocVortex version is now `0.8.6`.

### [mineru-4.4.2-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.2-released) — MinerU 4.4.2
<sub>2026-12-10 · today</sub>

> 修复了启用长页分页时，部分仍可读取的 PDF 因结构异常而解析失败的问题。遇到这类文件时，MinerU 会跳过分页并继续解析。按页码范围解析时也会检查原始 PDF，Doclib 会沿用跳过分页的决定。DocVortex 最低版本提升至 `0.8.4`。
> Fixed a parsing failure that affected some readable PDFs with structural errors when long-page pagination was enabled. MinerU now skips pagination for these files and continues parsing. When parsing a page range, MinerU also checks the original PDF, and Doclib preserves the decision to skip pagination. The minimum DocVortex version is now `0.8.4`.

### [mineru-4.4.1-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.1-released) — MinerU 4.4.1
<sub>2026-12-09 · yesterday</sub>

> 修复了 WebUI 中超长单页图片拆分为多页 PDF 后无法选择解析页码范围的问题。
> Fixed a WebUI issue that prevented users from choosing which pages to parse after a tall image was split into a multi-page PDF.

### [mineru-4.4.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.0-released) — MinerU 4.4.0
<sub>2026-12-08 · 2d ago</sub>

> **4.4.0**
> - **新增长图与长页面 PDF 自适应分页**：自动将网页长截图等纵向长图和超长 PDF 页面切分为接近常规页面比例的多页后再解析。原生 PDF 优先矢量切分，保留文字层与图形；超高表格在完整行边界处分割。命令行、WebUI、API 与 Doclib 统一使用分页结果，WebUI 的预览与双向溯源自动切换到实际解析的 PDF。
> - **改善布局检测**：PP-DocLayoutV2 的 Torch 与 ONNX 后端统一使用 Pillow Lanczos 缩放，提高跨后端结果一致性；多个独立子表已覆盖整体表格框时过滤外层总框，减少表格重复输出。
> - **修复公式定界符配对**：修复公式识别结果中 `\left`/`\right` 跨花括号分组的配对和数量失衡问题，保留可见分隔符及其上下标，减少公式渲染失败。
> - **提升 Router 长时间运行稳定性**：修复任务租约续期导致的 HTTP 连接池耗尽，为续期请求设置读取期限，并将 worker 健康探测隔离到独立连接池，避免高负载下服务失去响应。API 客户端未指定页范围时不再提交空的 `page_range`。
> - **兼容 Transformers 5.26+**：加载布局模型时关闭默认启用的 Hub kernels，避免离线或受限网络环境下在线校验失败。
> …

### [mineru-4.3.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.3.0-released) — MinerU 4.3.0
<sub>2026-12-01 · 9d ago</sub>

> **4.3.0**
> - **增强 Flash 原生 PDF 解析**：基于逐页伪置信度自动回落，样本中约 7% 的页面使用布局模型，以较小的额外性能开销显著提升困难页面的解析精度。
> - **PDF 小页面自适应渲染**：根据页面尺寸自动提高渲染分辨率，改善小幅面文档的识别效果。
> - **改善表格解析**：优化表格结构与单元格文本恢复，自动处理换行文本拼接，支持保留原生粗体、斜体样式。
> - **优化 WebUI**：新增原文与解析结果的双向滚动联动，支持启动时配置转换并发数。
> - **新增命令行更新提示**：后台检查并提示新稳定版，不阻塞命令执行，支持按需关闭。
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/9ea76b9faec641f2b8adbfe59f711f3b14e2e959) | github-actions[bot] |
| 2026-12-10 | [chore(release): prepare MinerU 4.4.3](https://github.com/opendatalab/MinerU/commit/245a756a6a4c8a3623096ed709129080b42216f4) | myhloli |
| 2026-12-10 | [Merge upstream dev into master for MinerU 4.4.3](https://github.com/opendatalab/MinerU/commit/f9fd5e8ad0f815ce78d8e42af1e86fc55d13cf8b) | myhloli |
| 2026-12-10 | [chore(deps): require DocVortex 0.8.6](https://github.com/opendatalab/MinerU/commit/36f5a4f065577dee1560c4a39ea50b7ea51a87b5) | myhloli |
| 2026-12-10 | [Merge pull request #5868 from myhloli/fix/pdf-unicode-map-error-post-ocr](https://github.com/opendatalab/MinerU/commit/c61aa12b25aea5f68995f65c8cd7e907ff9a3901) | myhloli |
| 2026-12-10 | [fix(pdf): route unicode map error text spans to post-ocr](https://github.com/opendatalab/MinerU/commit/cc953062f845e2d33873cca69595bfbfa441b3db) | myhloli |
| 2026-12-10 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/69f6734af9249c801ac6d6bd4b9ad237045e0ea1) | github-actions[bot] |
| 2026-12-10 | [chore(release): prepare MinerU 4.4.2](https://github.com/opendatalab/MinerU/commit/26b3a4077c3aa1a929216dbacb65e83fbeebaf58) | myhloli |
| 2026-12-10 | [Merge upstream dev into master for MinerU 4.4.2](https://github.com/opendatalab/MinerU/commit/59a1586af3e2b7e471b36e1e5dda3a8b083a3319) | myhloli |
| 2026-12-10 | [Merge pull request #5865 from myhloli/dev](https://github.com/opendatalab/MinerU/commit/07e9237634348754970e1e68227cb3e10b7df6b2) | myhloli |

[See all commits ↗](https://github.com/opendatalab/MinerU/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opendatalab/MinerU.git
```
