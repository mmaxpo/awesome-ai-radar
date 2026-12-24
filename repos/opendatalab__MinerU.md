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
| ⭐ **Stars** | 85.7k |
| 🍴 **Forks** | 7.0k |
| 🐞 **Open issues + PRs** | [12](https://github.com/opendatalab/MinerU/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `extract-data` `layout-analysis` `ocr` `parser` `pdf` `pdf-converter` `python` `document-analysis` `pdf-parser` `pdf-extractor-llm` `pdf-extractor-pretrain` `pdf-extractor-rag` `ai4science` `docx` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2024-02-29 |
| 📦 **Latest release** | [mineru-4.5.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.0-released) — 2026-12-24 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 221.4 MB |
| 🌐 **Website** | https://opendatalab.github.io/MinerU/ |

## 📦 Recent releases

### [mineru-4.5.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.0-released) — MinerU 4.5.0
<sub>2026-12-24 · today</sub>

> 拍歪的合同、从屏幕上拍下的表格、整张展开的三折页，都可以直接交给 MinerU。4.5 会自动校正倾斜和透视变形，识别折页分界，还能从宽幅原图中识别小字。解析完成后，在 WebUI 里点击一段文字，就能回到原图核对。
> **覆盖更多真实场景，解析精度依然稳定**
> Standard 档在标准集 OmniDocBench 1.6 上取得 **95.71** 分。面对扫描、倾斜、屏摄、光照不均和纸张翘曲，Standard 在 Real5-OmniDocBench 上仅降 **0.64 分（0.67%）**，在 Wild-OmniDocBench 实拍集上下降 **4.03%**。
> 在这两项真实场景评测中，Standard 档的总分均超过近期 SOTA 模型 PaddleOCR-VL-1.8。
> | 真实场景评测集 | MinerU 4.5 Standard | PaddleOCR-VL-1.8 |
> | --- | ---: | ---: |
> …

### [mineru-4.4.6-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.6-released) — MinerU 4.4.6
<sub>2026-12-13 · 11d ago</sub>

> - **小尺寸 PDF 渲染**。默认 200 DPI 下，如果常规放大后页面长边仍不足 1600 像素，MinerU 会根据矢量内容或整页扫描图的实际分辨率，将符合条件的页面等比放大到长边 1600 像素。已达标页面的分辨率和 Flash 的解析路径保持不变。
> - **Apple 芯片上的 OCR**。PP-OCRv6 文字检测在 MPS 上复用 Metal 内核，减少处理不同尺寸图片时的重复编译。macOS arm64 的 PyTorch 最低版本升至 `2.14.0`，其他平台的 Torch 扩展仍支持 `2.7.0` 起的版本。
> - **升级说明**。DocVortex 依赖更新为 `>=0.8.8,<0.9`。`MINERU_PDF_MAX_UPSCALE_DPI` 和 `DOCVORTEX_PDF_MAX_UPSCALE_DPI` 不再生效。如需保留 320 DPI 上限，可在底层 Python 渲染调用中传入 `max_upscale_dpi=320`。
> ---
> - **Small PDF pages**. At the default 200 DPI, pages that still fall short of 1600 pixels on the long edge after regular upscaling can reach that target when vector content or the resolution of a full-page scan supports it. Larger page images keep their resolution. Flash routing is unchanged.
> - **OCR on Apple silicon**. PP-OCRv6 text detection reuses Metal kernels on MPS to reduce recompilation across image sizes. The minimum PyTorch version rises to `2.14.0` on macOS arm64 and stays at `2.7.0` for the Torch extra on other platforms.
> …

### [mineru-4.4.5-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.5-released) — MinerU 4.4.5
<sub>2026-12-12 · 12d ago</sub>

> - 修复部分 Linux 和 macOS 环境下 `mineru server start` 启动失败的问题。若日志或锁文件先在 `umask 0002` 下创建了默认目录 `~/.mineru`，Doclib 现在会在保护或写入本机凭证前移除该目录的组写权限和其他用户写权限。
> - 仅自动调整当前用户拥有的默认目录。显式指定 `MINERU_HOME` 或 `MINERU_CONFIG`、默认目录是符号链接，或仅通过环境变量提供凭证且没有配置文件时，保留原目录权限。凭证文件的权限检查保持不变。
> ---
> - Fixed a `mineru server start` failure on Linux and macOS when logs or locks created the default `~/.mineru` directory under `umask 0002`. Doclib now removes group and other write permissions from that directory before protecting or storing local credentials.
> - Automatic permission changes apply only to the current user's default directory. Doclib leaves directory permissions unchanged for explicit `MINERU_HOME` or `MINERU_CONFIG` paths, a symlinked default directory, and environment-only credentials with no config file. Credential file checks remain in place.
> [#5874](https://github.com/opendatalab/MinerU/pull/5874) · [Full changelog](https://github.com/opendatalab/MinerU/compare/mineru-4.4.4-released...mineru-4.4.5-released)

### [mineru-4.4.4-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.4-released) — MinerU 4.4.4
<sub>2026-12-11 · 13d ago</sub>

> - 修复 Basic 和 OCR 解析 PDF 时部分代码块丢失缩进的问题，包括首行缩进。
> - 改进 PDF 字体 Unicode 映射错误的修复。单个字符映射错误也可触发 OCR，支持旋转文本。Flash 文本模式仅对受影响的行按需识别，识别置信度不足时保留原文。
> - 减少 pypdf 和 fontTools 处理可恢复问题时输出的警告。DocVortex 最低版本提升至 `0.8.7`。
> ---
> - Fixed lost indentation in some PDF code blocks, including the first line, in Basic and OCR parsing.
> - Improved recovery from faulty PDF font mappings. A single mis-mapped character can trigger OCR, including in rotated text. Flash text mode runs OCR on affected lines on demand and keeps the original text when confidence is low.
> …

### [mineru-4.4.3-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.3-released) — MinerU 4.4.3
<sub>2026-12-10 · 13d ago</sub>

> 修复了部分 PDF 在 `txt` 模式下因字体 Unicode 映射错误而输出错字的问题。MinerU 现在会对受影响的横排文本片段尝试 OCR 识别，识别结果不可靠时保留原始文本。DocVortex 最低版本提升至 `0.8.6`。
> Fixed incorrect text extraction in `txt` mode for some PDFs with faulty Unicode font mappings. MinerU now retries affected horizontal text spans with OCR and keeps the original text when recognition is unreliable. The minimum DocVortex version is now `0.8.6`.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/8cfc1c8f34fa592ff731d4c6a52e86e56e84d81b) | github-actions[bot] |
| 2026-12-24 | [Merge pull request #5913 from myhloli/codex/release-4-5-0](https://github.com/opendatalab/MinerU/commit/13f3218d9229653e35919b8015c1f229a9835cd6) | myhloli |
| 2026-12-24 | [chore(release): prepare MinerU 4.5.0](https://github.com/opendatalab/MinerU/commit/bfc1cffdd0bfab6ee28a5f09ebcb4d1e32b08a1b) | myhloli |
| 2026-12-24 | [Merge pull request #5912 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/e4369c1fb82ab9c545467cb30876de9fe0729f22) | myhloli |
| 2026-12-24 | [Merge pull request #5911 from myhloli/dev](https://github.com/opendatalab/MinerU/commit/cdd15bec99609bc0d12f3c92f50db7f84a1e5a12) | myhloli |
| 2026-12-24 | [chore(deps): require DocVortex 0.9.2 or newer](https://github.com/opendatalab/MinerU/commit/eecaff8721e659b24c3c6a55c8296b0fd3eaa675) | myhloli |
| 2026-12-24 | [fix(mfr): keep the first CUDA graph alive when reusing its memory pool](https://github.com/opendatalab/MinerU/commit/80331d23bd700a7cf2ce95f7e9547d495dfb504b) | myhloli |
| 2026-12-23 | [perf(ocr): vectorize aligned 1x1 convolutions in the MPS detector](https://github.com/opendatalab/MinerU/commit/ef8d342498032d4da969d9f1a8d42783f29627f2) | myhloli |
| 2026-12-23 | [perf(ocr): prefetch exact-size batches and prefer same-adapter WebGPU…](https://github.com/opendatalab/MinerU/commit/08ccc09ebc7229ea5fa00fbd2132e44d706f4da0) | myhloli |
| 2026-12-23 | [Merge pull request #5908 from myhloli/dev](https://github.com/opendatalab/MinerU/commit/9d9e3a01c123d25d19e03cb216f02ce321d9da41) | myhloli |

[See all commits ↗](https://github.com/opendatalab/MinerU/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opendatalab/MinerU.git
```
