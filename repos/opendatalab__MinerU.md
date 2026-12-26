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
| ⭐ **Stars** | 85.8k |
| 🍴 **Forks** | 7.0k |
| 🐞 **Open issues + PRs** | [12](https://github.com/opendatalab/MinerU/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `extract-data` `layout-analysis` `ocr` `parser` `pdf` `pdf-converter` `python` `document-analysis` `pdf-parser` `pdf-extractor-llm` `pdf-extractor-pretrain` `pdf-extractor-rag` `ai4science` `docx` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2024-02-29 |
| 📦 **Latest release** | [mineru-4.5.4-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.4-released) — 2026-12-26 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 230.3 MB |
| 🌐 **Website** | https://opendatalab.github.io/MinerU/ |

## 📦 Recent releases

### [mineru-4.5.4-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.4-released) — MinerU 4.5.4
<sub>2026-12-26 · today</sub>

> 带噪点的扫描件现在能更快地生成切图，结果包也更小。本版还修复了文档库并发入库和目录监听恢复时可能遗漏文件的问题。
> - **扫描件切图。** 各档位生成的切图统一使用有损 WebP（`quality=90`、`method=0`）。在用户提供的 36 页合成扫描件上，本地测试中切图处理耗时从 2.56 秒降至 0.28 秒，默认结果包合计从 7.12 MB 降至 1.16 MB。实际收益取决于页面内容。有损压缩可能改变细线和色彩边缘的像素。[#5927](https://github.com/opendatalab/MinerU/issues/5927)
> - **文档库。** 多个刷新任务同时发现同一新文件时，文档库会一并保存文件哈希和首次解析任务。目录监听因错误中断后会自动重连，恢复时补扫一次，找回中断期间的变更。[#5935](https://github.com/opendatalab/MinerU/pull/5935) [#5934](https://github.com/opendatalab/MinerU/pull/5934)
> - **Word 和网页。** 保留 Word 注音对应的正文和 HTML 中直接嵌套的子列表。表格中的空链接或无效链接不再中断 DOCX 导出。本版要求 `docvortex>=0.9.5,<0.10`。[DocVortex 0.9.5](https://github.com/myhloli/DocVortex/releases/tag/v0.9.5)
> ---
> MinerU now encodes crops from noisy scans faster and produces smaller result packages. This release also fixes cases where Doclib could miss files during concurrent refreshes or after a folder watch was interrupted.
> …

### [mineru-4.5.3-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.3-released)
<sub>2026-12-25 · today</sub>

> 修复 Basic 和 Standard 解析盖章表格时，印章所在区域的文字被图片替换、格线被遮掉的问题。
> - **盖章表格。** 印章位于表内或压住表格边缘时，MinerU 会将检测到的印章单独输出，保留原始裁图和印章识别结果。对于能与正文区分的红章，表格识别时会淡化印色，减少章文混入单元格的情况。[#5926](https://github.com/opendatalab/MinerU/issues/5926)
> - **跨页续表。** 与表格重叠的印章不再打断原本可以合并的续表。阅读版合并表格，逐页结果保留印章的原始位置和顺序。此版本要求 `docvortex>=0.9.3,<0.10`。
> - **公式识别。** 嵌套的 LaTeX 环境在公式首尾被截断时，按嵌套顺序补齐缺失的标签，并正确区分 `align` 和 `align*`。[#5924](https://github.com/opendatalab/MinerU/pull/5924)
> ---
> Fixed an issue in Basic and Standard where an image could replace text and obscure grid lines beneath a stamp in a table.
> …

### [mineru-4.5.2-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.2-released) — MinerU 4.5.2
<sub>2026-12-25 · yesterday</sub>

> 改进命令行表格显示，方便在窄终端中区分文件，也方便将完整路径保存到文件。
> - **终端显示。** 资源列表和服务状态等表格统一采用无边框布局，改善中英文混排时的列对齐。列表中的长路径从左侧省略，优先显示文件名。详情、监控目录和规则中的长字段会换行显示。
> - **管道与重定向。** 将表格传给其他命令或写入文件时，保留完整路径，去掉行尾多余的空格。`--json` 输出格式保持不变。
> ---
> CLI tables make it easier to tell files apart in narrow terminals and save full paths to a file.
> - **Terminal output.** Resource lists and server status now use borderless tables for better alignment of Chinese and English text. Lists shorten long paths from the left to keep filenames visible. Detail views, watch directories, and rules wrap long fields across lines.
> …

### [mineru-4.5.1-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.1-released) — MinerU 4.5.1
<sub>2026-12-24 · yesterday</sub>

> 改进 Advanced 档的 PDF 版面识别。
> - **标题。** 使用 PDF 文本层解析时，如果标题被拆成多个页眉片段，MinerU 会核对每个片段的可见文字和位置，确认后将它们合并为标题。
> - **脚注。** 在文本层和 OCR 模式下，MinerU 能识别页面下半部被误当作正文的脚注，也能识别同栏紧随其后的续行，保留原有阅读顺序。
> - **表格。** OCR 模式下保留视觉语言模型识别出的表格结构，避免将名单、双栏词条等表格拆成普通文本。
> ---
> Improved PDF layout recognition in the Advanced tier.
> …

### [mineru-4.5.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.0-released) — MinerU 4.5.0
<sub>2026-12-24 · 2d ago</sub>

> 拍歪的合同、从屏幕上拍下的表格、整张展开的三折页，都可以直接交给 MinerU。4.5 会自动校正倾斜和透视变形，识别折页分界，还能从宽幅原图中识别小字。解析完成后，在 WebUI 里点击一段文字，就能回到原图核对。
> **覆盖更多真实场景，解析精度依然稳定**
> Standard 档在标准集 OmniDocBench 1.6 上取得 **95.71** 分。面对扫描、倾斜、屏摄、光照不均和纸张翘曲，Standard 在 Real5-OmniDocBench 上仅降 **0.64 分（0.67%）**，在 Wild-OmniDocBench 实拍集上下降 **4.03%**。
> 在这两项真实场景评测中，Standard 档的总分均超过近期 SOTA 模型 PaddleOCR-VL-1.8。
> | 真实场景评测集 | MinerU 4.5 Standard | PaddleOCR-VL-1.8 |
> | --- | ---: | ---: |
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/fbf5f21a14ecf328239016a24c4d764c626b4967) | github-actions[bot] |
| 2026-12-26 | [Merge pull request #5939 from myhloli/codex/release-4-5-4](https://github.com/opendatalab/MinerU/commit/5bcc2aec23fb6db3852de0529af02f90fbbc7015) | myhloli |
| 2026-12-26 | [chore(release): prepare MinerU 4.5.4](https://github.com/opendatalab/MinerU/commit/d6df2a4ac5b472bc6a83570e626a36b8751b71d3) | myhloli |
| 2026-12-26 | [Merge pull request #5938 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/69820687d76b478febd61707161d9b24b30eb7d6) | myhloli |
| 2026-12-26 | [build(deps): require DocVortex 0.9.5 for DOCX and HTML fixes](https://github.com/opendatalab/MinerU/commit/c8b025b3a2469b6343dd7e90d1b49e5f86e4f3e5) | myhloli |
| 2026-12-26 | [Merge pull request #5937 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/3ff53369ad39160c271390e6c90068fe0aa53018) | myhloli |
| 2026-12-26 | [Merge pull request #5936 from myhloli/dev](https://github.com/opendatalab/MinerU/commit/3160f4546e4a80a15f4c23ca93c2770d4841f92d) | myhloli |
| 2026-12-26 | [perf(pdf): use fast WebP Q90 crops from DocVortex 0.9.4](https://github.com/opendatalab/MinerU/commit/0ff999302e5d5c37cf743dc1fd2c6cc3e8cb5377) | myhloli |
| 2026-12-26 | [Merge pull request #5934 from Md-javid/fix/doclib-watch-recovery](https://github.com/opendatalab/MinerU/commit/ec08c32787f4d875c3727d1eb7ede76ca5e655da) | myhloli |
| 2026-12-26 | [Merge pull request #5935 from Md-javid/fix/doclib-concurrent-refresh](https://github.com/opendatalab/MinerU/commit/3f529afaba407c8d95a682234291401cd26d53fd) | myhloli |

[See all commits ↗](https://github.com/opendatalab/MinerU/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opendatalab/MinerU.git
```
