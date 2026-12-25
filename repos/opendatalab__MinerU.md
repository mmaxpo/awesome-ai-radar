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
| 🐞 **Open issues + PRs** | [11](https://github.com/opendatalab/MinerU/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `extract-data` `layout-analysis` `ocr` `parser` `pdf` `pdf-converter` `python` `document-analysis` `pdf-parser` `pdf-extractor-llm` `pdf-extractor-pretrain` `pdf-extractor-rag` `ai4science` `docx` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2024-02-29 |
| 📦 **Latest release** | [mineru-4.5.2-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.2-released) — 2026-12-25 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 225.4 MB |
| 🌐 **Website** | https://opendatalab.github.io/MinerU/ |

## 📦 Recent releases

### [mineru-4.5.2-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.2-released) — MinerU 4.5.2
<sub>2026-12-25 · today</sub>

> 改进命令行表格显示，方便在窄终端中区分文件，也方便将完整路径保存到文件。
> - **终端显示。** 资源列表和服务状态等表格统一采用无边框布局，改善中英文混排时的列对齐。列表中的长路径从左侧省略，优先显示文件名。详情、监控目录和规则中的长字段会换行显示。
> - **管道与重定向。** 将表格传给其他命令或写入文件时，保留完整路径，去掉行尾多余的空格。`--json` 输出格式保持不变。
> ---
> CLI tables make it easier to tell files apart in narrow terminals and save full paths to a file.
> - **Terminal output.** Resource lists and server status now use borderless tables for better alignment of Chinese and English text. Lists shorten long paths from the left to keep filenames visible. Detail views, watch directories, and rules wrap long fields across lines.
> …

### [mineru-4.5.1-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.1-released) — MinerU 4.5.1
<sub>2026-12-24 · today</sub>

> 改进 Advanced 档的 PDF 版面识别。
> - **标题。** 使用 PDF 文本层解析时，如果标题被拆成多个页眉片段，MinerU 会核对每个片段的可见文字和位置，确认后将它们合并为标题。
> - **脚注。** 在文本层和 OCR 模式下，MinerU 能识别页面下半部被误当作正文的脚注，也能识别同栏紧随其后的续行，保留原有阅读顺序。
> - **表格。** OCR 模式下保留视觉语言模型识别出的表格结构，避免将名单、双栏词条等表格拆成普通文本。
> ---
> Improved PDF layout recognition in the Advanced tier.
> …

### [mineru-4.5.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.0-released) — MinerU 4.5.0
<sub>2026-12-24 · yesterday</sub>

> 拍歪的合同、从屏幕上拍下的表格、整张展开的三折页，都可以直接交给 MinerU。4.5 会自动校正倾斜和透视变形，识别折页分界，还能从宽幅原图中识别小字。解析完成后，在 WebUI 里点击一段文字，就能回到原图核对。
> **覆盖更多真实场景，解析精度依然稳定**
> Standard 档在标准集 OmniDocBench 1.6 上取得 **95.71** 分。面对扫描、倾斜、屏摄、光照不均和纸张翘曲，Standard 在 Real5-OmniDocBench 上仅降 **0.64 分（0.67%）**，在 Wild-OmniDocBench 实拍集上下降 **4.03%**。
> 在这两项真实场景评测中，Standard 档的总分均超过近期 SOTA 模型 PaddleOCR-VL-1.8。
> | 真实场景评测集 | MinerU 4.5 Standard | PaddleOCR-VL-1.8 |
> | --- | ---: | ---: |
> …

### [mineru-4.4.6-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.6-released) — MinerU 4.4.6
<sub>2026-12-13 · 12d ago</sub>

> - **小尺寸 PDF 渲染**。默认 200 DPI 下，如果常规放大后页面长边仍不足 1600 像素，MinerU 会根据矢量内容或整页扫描图的实际分辨率，将符合条件的页面等比放大到长边 1600 像素。已达标页面的分辨率和 Flash 的解析路径保持不变。
> - **Apple 芯片上的 OCR**。PP-OCRv6 文字检测在 MPS 上复用 Metal 内核，减少处理不同尺寸图片时的重复编译。macOS arm64 的 PyTorch 最低版本升至 `2.14.0`，其他平台的 Torch 扩展仍支持 `2.7.0` 起的版本。
> - **升级说明**。DocVortex 依赖更新为 `>=0.8.8,<0.9`。`MINERU_PDF_MAX_UPSCALE_DPI` 和 `DOCVORTEX_PDF_MAX_UPSCALE_DPI` 不再生效。如需保留 320 DPI 上限，可在底层 Python 渲染调用中传入 `max_upscale_dpi=320`。
> ---
> - **Small PDF pages**. At the default 200 DPI, pages that still fall short of 1600 pixels on the long edge after regular upscaling can reach that target when vector content or the resolution of a full-page scan supports it. Larger page images keep their resolution. Flash routing is unchanged.
> - **OCR on Apple silicon**. PP-OCRv6 text detection reuses Metal kernels on MPS to reduce recompilation across image sizes. The minimum PyTorch version rises to `2.14.0` on macOS arm64 and stays at `2.7.0` for the Torch extra on other platforms.
> …

### [mineru-4.4.5-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.5-released) — MinerU 4.4.5
<sub>2026-12-12 · 13d ago</sub>

> - 修复部分 Linux 和 macOS 环境下 `mineru server start` 启动失败的问题。若日志或锁文件先在 `umask 0002` 下创建了默认目录 `~/.mineru`，Doclib 现在会在保护或写入本机凭证前移除该目录的组写权限和其他用户写权限。
> - 仅自动调整当前用户拥有的默认目录。显式指定 `MINERU_HOME` 或 `MINERU_CONFIG`、默认目录是符号链接，或仅通过环境变量提供凭证且没有配置文件时，保留原目录权限。凭证文件的权限检查保持不变。
> ---
> - Fixed a `mineru server start` failure on Linux and macOS when logs or locks created the default `~/.mineru` directory under `umask 0002`. Doclib now removes group and other write permissions from that directory before protecting or storing local credentials.
> - Automatic permission changes apply only to the current user's default directory. Doclib leaves directory permissions unchanged for explicit `MINERU_HOME` or `MINERU_CONFIG` paths, a symlinked default directory, and environment-only credentials with no config file. Credential file checks remain in place.
> [#5874](https://github.com/opendatalab/MinerU/pull/5874) · [Full changelog](https://github.com/opendatalab/MinerU/compare/mineru-4.4.4-released...mineru-4.4.5-released)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [Merge pull request #5925 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/430521fba26f5997bb8ed1fd0e884c395b0c43b4) | myhloli |
| 2026-12-25 | [Merge pull request #5924 from Md-javid/fix/latex-environment-order](https://github.com/opendatalab/MinerU/commit/483d5621193b65c48c55441c73b24eea250ebabb) | myhloli |
| 2026-12-25 | [refactor(mfr): match LaTeX environment boundaries with a stack](https://github.com/opendatalab/MinerU/commit/c4e5bfdd7cd172cb222def9d7d802bcad6851500) | myhloli |
| 2026-12-25 | [Merge pull request #5923 from opendatalab/master](https://github.com/opendatalab/MinerU/commit/390eec4177e1bd89e7a812335a24573926dc692f) | myhloli |
| 2026-12-25 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/1bc95ef66ddfa5c3b1cfcc8bdda97a56035c116e) | github-actions[bot] |
| 2026-12-25 | [Merge pull request #5922 from myhloli/codex/release-4-5-2](https://github.com/opendatalab/MinerU/commit/a7dec389669e4da6ee7bbac4f1cfd7e610d9a2c7) | myhloli |
| 2026-12-25 | [chore(release): prepare MinerU 4.5.2](https://github.com/opendatalab/MinerU/commit/e199cb0aea2935a32470a6e043188d31b64389cb) | myhloli |
| 2026-12-25 | [Merge pull request #5921 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/fb0228bcdca6a7e15eb4921941eb9b16013e7b2a) | myhloli |
| 2026-12-25 | [Merge pull request #5920 from myhloli/dev](https://github.com/opendatalab/MinerU/commit/2e86455b9e915303927da9039ec5a1ec2e817eca) | myhloli |
| 2026-12-25 | [refactor(cli): unify borderless table layout and preserve paths](https://github.com/opendatalab/MinerU/commit/2eb5a8e53fc6c995ce8a74930cf490c9ea87b459) | myhloli |

[See all commits ↗](https://github.com/opendatalab/MinerU/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opendatalab/MinerU.git
```
