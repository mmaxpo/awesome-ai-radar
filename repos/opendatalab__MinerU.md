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
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2024-02-29 |
| 📦 **Latest release** | [mineru-4.4.5-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.5-released) — 2026-12-12 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 197.4 MB |
| 🌐 **Website** | https://opendatalab.github.io/MinerU/ |

## 📦 Recent releases

### [mineru-4.4.5-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.5-released) — MinerU 4.4.5
<sub>2026-12-12 · today</sub>

> - 修复部分 Linux 和 macOS 环境下 `mineru server start` 启动失败的问题。若日志或锁文件先在 `umask 0002` 下创建了默认目录 `~/.mineru`，Doclib 现在会在保护或写入本机凭证前移除该目录的组写权限和其他用户写权限。
> - 仅自动调整当前用户拥有的默认目录。显式指定 `MINERU_HOME` 或 `MINERU_CONFIG`、默认目录是符号链接，或仅通过环境变量提供凭证且没有配置文件时，保留原目录权限。凭证文件的权限检查保持不变。
> ---
> - Fixed a `mineru server start` failure on Linux and macOS when logs or locks created the default `~/.mineru` directory under `umask 0002`. Doclib now removes group and other write permissions from that directory before protecting or storing local credentials.
> - Automatic permission changes apply only to the current user's default directory. Doclib leaves directory permissions unchanged for explicit `MINERU_HOME` or `MINERU_CONFIG` paths, a symlinked default directory, and environment-only credentials with no config file. Credential file checks remain in place.
> [#5874](https://github.com/opendatalab/MinerU/pull/5874) · [Full changelog](https://github.com/opendatalab/MinerU/compare/mineru-4.4.4-released...mineru-4.4.5-released)

### [mineru-4.4.4-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.4-released) — MinerU 4.4.4
<sub>2026-12-11 · yesterday</sub>

> - 修复 Basic 和 OCR 解析 PDF 时部分代码块丢失缩进的问题，包括首行缩进。
> - 改进 PDF 字体 Unicode 映射错误的修复。单个字符映射错误也可触发 OCR，支持旋转文本。Flash 文本模式仅对受影响的行按需识别，识别置信度不足时保留原文。
> - 减少 pypdf 和 fontTools 处理可恢复问题时输出的警告。DocVortex 最低版本提升至 `0.8.7`。
> ---
> - Fixed lost indentation in some PDF code blocks, including the first line, in Basic and OCR parsing.
> - Improved recovery from faulty PDF font mappings. A single mis-mapped character can trigger OCR, including in rotated text. Flash text mode runs OCR on affected lines on demand and keeps the original text when confidence is low.
> …

### [mineru-4.4.3-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.3-released) — MinerU 4.4.3
<sub>2026-12-10 · 2d ago</sub>

> 修复了部分 PDF 在 `txt` 模式下因字体 Unicode 映射错误而输出错字的问题。MinerU 现在会对受影响的横排文本片段尝试 OCR 识别，识别结果不可靠时保留原始文本。DocVortex 最低版本提升至 `0.8.6`。
> Fixed incorrect text extraction in `txt` mode for some PDFs with faulty Unicode font mappings. MinerU now retries affected horizontal text spans with OCR and keeps the original text when recognition is unreliable. The minimum DocVortex version is now `0.8.6`.

### [mineru-4.4.2-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.2-released) — MinerU 4.4.2
<sub>2026-12-10 · 2d ago</sub>

> 修复了启用长页分页时，部分仍可读取的 PDF 因结构异常而解析失败的问题。遇到这类文件时，MinerU 会跳过分页并继续解析。按页码范围解析时也会检查原始 PDF，Doclib 会沿用跳过分页的决定。DocVortex 最低版本提升至 `0.8.4`。
> Fixed a parsing failure that affected some readable PDFs with structural errors when long-page pagination was enabled. MinerU now skips pagination for these files and continues parsing. When parsing a page range, MinerU also checks the original PDF, and Doclib preserves the decision to skip pagination. The minimum DocVortex version is now `0.8.4`.

### [mineru-4.4.1-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.1-released) — MinerU 4.4.1
<sub>2026-12-09 · 3d ago</sub>

> 修复了 WebUI 中超长单页图片拆分为多页 PDF 后无法选择解析页码范围的问题。
> Fixed a WebUI issue that prevented users from choosing which pages to parse after a tall image was split into a multi-page PDF.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/c5a9bf07cb160be4a4fec6f8fc772736f6e3ed01) | github-actions[bot] |
| 2026-12-12 | [chore(release): prepare MinerU 4.4.5](https://github.com/opendatalab/MinerU/commit/59ddd5cf363c40b3cbe842e387165dbd801d8c47) | myhloli |
| 2026-12-12 | [Merge pull request #5875 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/694c48bf809e2c30065e9e204b8bf74f6cc3d6d2) | myhloli |
| 2026-12-12 | [Merge pull request #5874 from ryansgao/fix-mineru-home-umask](https://github.com/opendatalab/MinerU/commit/30418b877f0e5a0b47377ad9e0af60443dc78b8d) | myhloli |
| 2026-12-12 | [fix(doclib): limit credential directory permission changes to the def…](https://github.com/opendatalab/MinerU/commit/ae589959cfae7751cb3dcb751b10ceaa35249b26) | myhloli |
| 2026-12-12 | [fix(doclib): drop group write from the MinerU home before storing the…](https://github.com/opendatalab/MinerU/commit/ad1b40e28599519f0e1ee0f0f65fe87695da6363) | ryansgao |
| 2026-12-11 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/543e88a7572e71547f57fdf885cf7adfee42a8f3) | github-actions[bot] |
| 2026-12-11 | [chore(release): prepare MinerU 4.4.4](https://github.com/opendatalab/MinerU/commit/11ac340c083cb4070f5b624c1a3c0211fead19fc) | myhloli |
| 2026-12-11 | [Merge pull request #5873 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/d683085ec171935c3a0fb8ee0c073936596b8d70) | myhloli |
| 2026-12-11 | [Merge pull request #5872 from myhloli/fix/pdf-unicode-map-error-post-ocr](https://github.com/opendatalab/MinerU/commit/245cdf1f91cc93209774a2c7048f49f9acb7929c) | myhloli |

[See all commits ↗](https://github.com/opendatalab/MinerU/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opendatalab/MinerU.git
```
