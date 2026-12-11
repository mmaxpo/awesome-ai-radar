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
| ⭐ **Stars** | 85.1k |
| 🍴 **Forks** | 7.0k |
| 🐞 **Open issues + PRs** | [13](https://github.com/opendatalab/MinerU/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `extract-data` `layout-analysis` `ocr` `parser` `pdf` `pdf-converter` `python` `document-analysis` `pdf-parser` `pdf-extractor-llm` `pdf-extractor-pretrain` `pdf-extractor-rag` `ai4science` `docx` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2024-02-29 |
| 📦 **Latest release** | [mineru-4.4.4-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.4-released) — 2026-12-11 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 197.3 MB |
| 🌐 **Website** | https://opendatalab.github.io/MinerU/ |

## 📦 Recent releases

### [mineru-4.4.4-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.4-released) — MinerU 4.4.4
<sub>2026-12-11 · today</sub>

> - 修复 Basic 和 OCR 解析 PDF 时部分代码块丢失缩进的问题，包括首行缩进。
> - 改进 PDF 字体 Unicode 映射错误的修复。单个字符映射错误也可触发 OCR，支持旋转文本。Flash 文本模式仅对受影响的行按需识别，识别置信度不足时保留原文。
> - 减少 pypdf 和 fontTools 处理可恢复问题时输出的警告。DocVortex 最低版本提升至 `0.8.7`。
> ---
> - Fixed lost indentation in some PDF code blocks, including the first line, in Basic and OCR parsing.
> - Improved recovery from faulty PDF font mappings. A single mis-mapped character can trigger OCR, including in rotated text. Flash text mode runs OCR on affected lines on demand and keeps the original text when confidence is low.
> …

### [mineru-4.4.3-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.3-released) — MinerU 4.4.3
<sub>2026-12-10 · yesterday</sub>

> 修复了部分 PDF 在 `txt` 模式下因字体 Unicode 映射错误而输出错字的问题。MinerU 现在会对受影响的横排文本片段尝试 OCR 识别，识别结果不可靠时保留原始文本。DocVortex 最低版本提升至 `0.8.6`。
> Fixed incorrect text extraction in `txt` mode for some PDFs with faulty Unicode font mappings. MinerU now retries affected horizontal text spans with OCR and keeps the original text when recognition is unreliable. The minimum DocVortex version is now `0.8.6`.

### [mineru-4.4.2-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.2-released) — MinerU 4.4.2
<sub>2026-12-10 · yesterday</sub>

> 修复了启用长页分页时，部分仍可读取的 PDF 因结构异常而解析失败的问题。遇到这类文件时，MinerU 会跳过分页并继续解析。按页码范围解析时也会检查原始 PDF，Doclib 会沿用跳过分页的决定。DocVortex 最低版本提升至 `0.8.4`。
> Fixed a parsing failure that affected some readable PDFs with structural errors when long-page pagination was enabled. MinerU now skips pagination for these files and continues parsing. When parsing a page range, MinerU also checks the original PDF, and Doclib preserves the decision to skip pagination. The minimum DocVortex version is now `0.8.4`.

### [mineru-4.4.1-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.1-released) — MinerU 4.4.1
<sub>2026-12-09 · 2d ago</sub>

> 修复了 WebUI 中超长单页图片拆分为多页 PDF 后无法选择解析页码范围的问题。
> Fixed a WebUI issue that prevented users from choosing which pages to parse after a tall image was split into a multi-page PDF.

### [mineru-4.4.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.0-released) — MinerU 4.4.0
<sub>2026-12-08 · 3d ago</sub>

> **4.4.0**
> - **新增长图与长页面 PDF 自适应分页**：自动将网页长截图等纵向长图和超长 PDF 页面切分为接近常规页面比例的多页后再解析。原生 PDF 优先矢量切分，保留文字层与图形；超高表格在完整行边界处分割。命令行、WebUI、API 与 Doclib 统一使用分页结果，WebUI 的预览与双向溯源自动切换到实际解析的 PDF。
> - **改善布局检测**：PP-DocLayoutV2 的 Torch 与 ONNX 后端统一使用 Pillow Lanczos 缩放，提高跨后端结果一致性；多个独立子表已覆盖整体表格框时过滤外层总框，减少表格重复输出。
> - **修复公式定界符配对**：修复公式识别结果中 `\left`/`\right` 跨花括号分组的配对和数量失衡问题，保留可见分隔符及其上下标，减少公式渲染失败。
> - **提升 Router 长时间运行稳定性**：修复任务租约续期导致的 HTTP 连接池耗尽，为续期请求设置读取期限，并将 worker 健康探测隔离到独立连接池，避免高负载下服务失去响应。API 客户端未指定页范围时不再提交空的 `page_range`。
> - **兼容 Transformers 5.26+**：加载布局模型时关闭默认启用的 Hub kernels，避免离线或受限网络环境下在线校验失败。
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/543e88a7572e71547f57fdf885cf7adfee42a8f3) | github-actions[bot] |
| 2026-12-11 | [chore(release): prepare MinerU 4.4.4](https://github.com/opendatalab/MinerU/commit/11ac340c083cb4070f5b624c1a3c0211fead19fc) | myhloli |
| 2026-12-11 | [Merge pull request #5873 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/d683085ec171935c3a0fb8ee0c073936596b8d70) | myhloli |
| 2026-12-11 | [Merge pull request #5872 from myhloli/fix/pdf-unicode-map-error-post-ocr](https://github.com/opendatalab/MinerU/commit/245cdf1f91cc93209774a2c7048f49f9acb7929c) | myhloli |
| 2026-12-11 | [Merge branch 'dev' into fix/pdf-unicode-map-error-post-ocr](https://github.com/opendatalab/MinerU/commit/5ea75aca91f0249239cee76b2bd34961a3bc0584) | myhloli |
| 2026-12-11 | [build: require DocVortex 0.8.7 or newer](https://github.com/opendatalab/MinerU/commit/4f1905d40b43da0b599718e4f764eac88231c8de) | myhloli |
| 2026-12-11 | [fix(logging): quiet recoverable pypdf xref and fontTools warnings](https://github.com/opendatalab/MinerU/commit/88e02f32537a04cc7da3495d220b994743b57a42) | myhloli |
| 2026-12-11 | [Merge pull request #5871 from opendatalab/master](https://github.com/opendatalab/MinerU/commit/dca569c2dceac1491ab32d53d4e4de50229df89e) | myhloli |
| 2026-12-11 | [fix(pdf): project code indentation and lazily repair single unicode m…](https://github.com/opendatalab/MinerU/commit/2a6d562141ba06aa6c007aefb3a02f500ec3bde0) | myhloli |
| 2026-12-10 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/9ea76b9faec641f2b8adbfe59f711f3b14e2e959) | github-actions[bot] |

[See all commits ↗](https://github.com/opendatalab/MinerU/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opendatalab/MinerU.git
```
