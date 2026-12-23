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
| ⭐ **Stars** | 85.6k |
| 🍴 **Forks** | 7.0k |
| 🐞 **Open issues + PRs** | [16](https://github.com/opendatalab/MinerU/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `extract-data` `layout-analysis` `ocr` `parser` `pdf` `pdf-converter` `python` `document-analysis` `pdf-parser` `pdf-extractor-llm` `pdf-extractor-pretrain` `pdf-extractor-rag` `ai4science` `docx` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2024-02-29 |
| 📦 **Latest release** | [mineru-4.4.6-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.6-released) — 2026-12-13 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 219.5 MB |
| 🌐 **Website** | https://opendatalab.github.io/MinerU/ |

## 📦 Recent releases

### [mineru-4.4.6-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.6-released) — MinerU 4.4.6
<sub>2026-12-13 · 10d ago</sub>

> - **小尺寸 PDF 渲染**。默认 200 DPI 下，如果常规放大后页面长边仍不足 1600 像素，MinerU 会根据矢量内容或整页扫描图的实际分辨率，将符合条件的页面等比放大到长边 1600 像素。已达标页面的分辨率和 Flash 的解析路径保持不变。
> - **Apple 芯片上的 OCR**。PP-OCRv6 文字检测在 MPS 上复用 Metal 内核，减少处理不同尺寸图片时的重复编译。macOS arm64 的 PyTorch 最低版本升至 `2.14.0`，其他平台的 Torch 扩展仍支持 `2.7.0` 起的版本。
> - **升级说明**。DocVortex 依赖更新为 `>=0.8.8,<0.9`。`MINERU_PDF_MAX_UPSCALE_DPI` 和 `DOCVORTEX_PDF_MAX_UPSCALE_DPI` 不再生效。如需保留 320 DPI 上限，可在底层 Python 渲染调用中传入 `max_upscale_dpi=320`。
> ---
> - **Small PDF pages**. At the default 200 DPI, pages that still fall short of 1600 pixels on the long edge after regular upscaling can reach that target when vector content or the resolution of a full-page scan supports it. Larger page images keep their resolution. Flash routing is unchanged.
> - **OCR on Apple silicon**. PP-OCRv6 text detection reuses Metal kernels on MPS to reduce recompilation across image sizes. The minimum PyTorch version rises to `2.14.0` on macOS arm64 and stays at `2.7.0` for the Torch extra on other platforms.
> …

### [mineru-4.4.5-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.5-released) — MinerU 4.4.5
<sub>2026-12-12 · 11d ago</sub>

> - 修复部分 Linux 和 macOS 环境下 `mineru server start` 启动失败的问题。若日志或锁文件先在 `umask 0002` 下创建了默认目录 `~/.mineru`，Doclib 现在会在保护或写入本机凭证前移除该目录的组写权限和其他用户写权限。
> - 仅自动调整当前用户拥有的默认目录。显式指定 `MINERU_HOME` 或 `MINERU_CONFIG`、默认目录是符号链接，或仅通过环境变量提供凭证且没有配置文件时，保留原目录权限。凭证文件的权限检查保持不变。
> ---
> - Fixed a `mineru server start` failure on Linux and macOS when logs or locks created the default `~/.mineru` directory under `umask 0002`. Doclib now removes group and other write permissions from that directory before protecting or storing local credentials.
> - Automatic permission changes apply only to the current user's default directory. Doclib leaves directory permissions unchanged for explicit `MINERU_HOME` or `MINERU_CONFIG` paths, a symlinked default directory, and environment-only credentials with no config file. Credential file checks remain in place.
> [#5874](https://github.com/opendatalab/MinerU/pull/5874) · [Full changelog](https://github.com/opendatalab/MinerU/compare/mineru-4.4.4-released...mineru-4.4.5-released)

### [mineru-4.4.4-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.4-released) — MinerU 4.4.4
<sub>2026-12-11 · 12d ago</sub>

> - 修复 Basic 和 OCR 解析 PDF 时部分代码块丢失缩进的问题，包括首行缩进。
> - 改进 PDF 字体 Unicode 映射错误的修复。单个字符映射错误也可触发 OCR，支持旋转文本。Flash 文本模式仅对受影响的行按需识别，识别置信度不足时保留原文。
> - 减少 pypdf 和 fontTools 处理可恢复问题时输出的警告。DocVortex 最低版本提升至 `0.8.7`。
> ---
> - Fixed lost indentation in some PDF code blocks, including the first line, in Basic and OCR parsing.
> - Improved recovery from faulty PDF font mappings. A single mis-mapped character can trigger OCR, including in rotated text. Flash text mode runs OCR on affected lines on demand and keeps the original text when confidence is low.
> …

### [mineru-4.4.3-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.3-released) — MinerU 4.4.3
<sub>2026-12-10 · 12d ago</sub>

> 修复了部分 PDF 在 `txt` 模式下因字体 Unicode 映射错误而输出错字的问题。MinerU 现在会对受影响的横排文本片段尝试 OCR 识别，识别结果不可靠时保留原始文本。DocVortex 最低版本提升至 `0.8.6`。
> Fixed incorrect text extraction in `txt` mode for some PDFs with faulty Unicode font mappings. MinerU now retries affected horizontal text spans with OCR and keeps the original text when recognition is unreliable. The minimum DocVortex version is now `0.8.6`.

### [mineru-4.4.2-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.2-released) — MinerU 4.4.2
<sub>2026-12-10 · 13d ago</sub>

> 修复了启用长页分页时，部分仍可读取的 PDF 因结构异常而解析失败的问题。遇到这类文件时，MinerU 会跳过分页并继续解析。按页码范围解析时也会检查原始 PDF，Doclib 会沿用跳过分页的决定。DocVortex 最低版本提升至 `0.8.4`。
> Fixed a parsing failure that affected some readable PDFs with structural errors when long-page pagination was enabled. MinerU now skips pagination for these files and continues parsing. When parsing a page range, MinerU also checks the original PDF, and Doclib preserves the decision to skip pagination. The minimum DocVortex version is now `0.8.4`.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [Merge pull request #5898 from myhloli/ci/remove-cla-release-token](https://github.com/opendatalab/MinerU/commit/6ce7fe5cfc206092ffbec36634a947b68a9dc80c) | myhloli |
| 2026-12-22 | [ci(cla): remove unused RELEASE_TOKEN from CLA workflow](https://github.com/opendatalab/MinerU/commit/3475564dcc6d828a05cdf161273decdc4e1756b9) | myhloli |
| 2026-12-14 | [docs: keep the install command visible for three more seconds in the …](https://github.com/opendatalab/MinerU/commit/b9dce50fb3e5abd057003d83032cc7728e776df7) | myhloli |
| 2026-12-13 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/68cc59a6202a8a925654cc3e1b58207bcff71206) | github-actions[bot] |
| 2026-12-13 | [chore(release): prepare MinerU 4.4.6](https://github.com/opendatalab/MinerU/commit/6aeea477fabe8fc294315d63810bb41d49049ea2) | myhloli |
| 2026-12-13 | [Merge pull request #5877 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/7b57500deca5983c1b28ed38e256760a570183f1) | myhloli |
| 2026-12-13 | [Merge pull request #5876 from myhloli/dev](https://github.com/opendatalab/MinerU/commit/557c33bf09736cbaaf33a468afe4ab62974da818) | myhloli |
| 2026-12-13 | [docs: add a bilingual Stay Tuned section and MinerU star animation](https://github.com/opendatalab/MinerU/commit/e487632e77166207d04616a79a8e064db8fe43f5) | myhloli |
| 2026-12-13 | [docs: showcase MinerU paper parsing in the bilingual READMEs and home…](https://github.com/opendatalab/MinerU/commit/ad2808f2d39286d87394ce51e869604ca4059377) | myhloli |
| 2026-12-12 | [perf(ocr): enable shape-independent MPS detection on Apple Silicon](https://github.com/opendatalab/MinerU/commit/abd168a4bfbf31583414ee70bc7c563e3db1529f) | myhloli |

[See all commits ↗](https://github.com/opendatalab/MinerU/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opendatalab/MinerU.git
```
