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
| ⭐ **Stars** | 87.9k |
| 🍴 **Forks** | 7.1k |
| 🐞 **Open issues + PRs** | [40](https://github.com/opendatalab/MinerU/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `extract-data` `layout-analysis` `ocr` `parser` `pdf` `pdf-converter` `python` `document-analysis` `pdf-parser` `pdf-extractor-llm` `pdf-extractor-pretrain` `pdf-extractor-rag` `ai4science` `docx` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2024-02-29 |
| 📦 **Latest release** | [mineru-4.5.6-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.6-released) — 2026-12-26 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 233.7 MB |
| 🌐 **Website** | https://opendatalab.github.io/MinerU/ |

## 📦 Recent releases

### [mineru-4.5.6-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.6-released) — MinerU 4.5.6
<sub>2026-12-26 · yesterday</sub>

> 图片、表格、图表和代码现在可以连同题注、脚注一起定位。只需要主体时，文档库截图和结构化导出仍保留原来的裁切范围。
> - **原文定位。** 在 WebUI 中选中整组内容可以看到说明文字覆盖的范围。多张子图共用一段图注时，仍可单独点击各张子图或图注。页眉恢复了显示 GitHub 星标数的 Shields.io 缓存徽章，离线时保留项目链接。
> - **坐标协议。** Middle JSON 升至 2.1，包括算法在内的视觉块用一级 `bbox` 表示主体及同页已绑定且有坐标的说明。PDF 和 OFD 必须提供主体框。自行裁图请读取 `block.body.bbox`。Content List V1/V2、Structured Content 和 Doclib 截图继续使用主体框。[坐标示例](https://github.com/opendatalab/MinerU/blob/mineru-4.5.6-released/docs/zh/reference/output_files.md#定位整组内容或单独裁图)
> - **升级。** 请配套升级 SDK、服务端和 WebUI。本版要求 `docvortex>=0.10.0,<0.11`。Doclib 可直接读取支持的历史缓存。独立保存的旧 Middle JSON 可用原始 Model JSON 2.0 和素材重新生成，或重新解析源文档。[迁移说明](https://github.com/opendatalab/MinerU/blob/mineru-4.5.6-released/docs/zh/reference/migration_4.md)
> ---
> Locate a figure, table, chart or code block together with its captions and footnotes. Doclib screenshots and structured exports keep the original body bounds.
> …

### [mineru-4.5.5-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.5-released) — MinerU 4.5.5
<sub>2026-12-26 · yesterday</sub>

> - **Apple 芯片 Mac。** 修复了使用 MPS 和 `safetensors 0.8.x` 时，首次加载版面模型可能卡住的问题。使用 Python 3.11 至 3.13 的用户现在也能在并行加载前完成预热，避免文档入库或解析服务启动时失去响应。[#5941](https://github.com/opendatalab/MinerU/issues/5941)
> - **文档库。** 在监听目录内重命名子文件夹，或将整个文件夹移入、移出监听目录时，文档库会同步更新其中的文件记录，无需手动重新扫描。[#5940](https://github.com/opendatalab/MinerU/pull/5940)
> ---
> - **Macs with Apple silicon.** Fixed a deadlock during the first load of the layout model with MPS and `safetensors 0.8.x`. MinerU now warms up the first weight read on Python 3.11 through 3.13 as well as 3.14, preventing document ingestion or parse server startup from hanging. [#5941](https://github.com/opendatalab/MinerU/issues/5941)
> - **Doclib.** When you rename a subfolder or move a folder into or out of a watched directory, Doclib updates the records for the files inside without a manual rescan. [#5940](https://github.com/opendatalab/MinerU/pull/5940)
> ---
> …

### [mineru-4.5.4-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.4-released) — MinerU 4.5.4
<sub>2026-12-26 · 2d ago</sub>

> 带噪点的扫描件现在能更快地生成切图，结果包也更小。本版还修复了文档库并发入库和目录监听恢复时可能遗漏文件的问题。
> - **扫描件切图。** 各档位生成的切图统一使用有损 WebP（`quality=90`、`method=0`）。在用户提供的 36 页合成扫描件上，本地测试中切图处理耗时从 2.56 秒降至 0.28 秒，默认结果包合计从 7.12 MB 降至 1.16 MB。实际收益取决于页面内容。有损压缩可能改变细线和色彩边缘的像素。[#5927](https://github.com/opendatalab/MinerU/issues/5927)
> - **文档库。** 多个刷新任务同时发现同一新文件时，文档库会一并保存文件哈希和首次解析任务。目录监听因错误中断后会自动重连，恢复时补扫一次，找回中断期间的变更。[#5935](https://github.com/opendatalab/MinerU/pull/5935) [#5934](https://github.com/opendatalab/MinerU/pull/5934)
> - **Word 和网页。** 保留 Word 注音对应的正文和 HTML 中直接嵌套的子列表。表格中的空链接或无效链接不再中断 DOCX 导出。本版要求 `docvortex>=0.9.5,<0.10`。[DocVortex 0.9.5](https://github.com/myhloli/DocVortex/releases/tag/v0.9.5)
> ---
> MinerU now encodes crops from noisy scans faster and produces smaller result packages. This release also fixes cases where Doclib could miss files during concurrent refreshes or after a folder watch was interrupted.
> …

### [mineru-4.5.3-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.3-released)
<sub>2026-12-25 · 2d ago</sub>

> 修复 Basic 和 Standard 解析盖章表格时，印章所在区域的文字被图片替换、格线被遮掉的问题。
> - **盖章表格。** 印章位于表内或压住表格边缘时，MinerU 会将检测到的印章单独输出，保留原始裁图和印章识别结果。对于能与正文区分的红章，表格识别时会淡化印色，减少章文混入单元格的情况。[#5926](https://github.com/opendatalab/MinerU/issues/5926)
> - **跨页续表。** 与表格重叠的印章不再打断原本可以合并的续表。阅读版合并表格，逐页结果保留印章的原始位置和顺序。此版本要求 `docvortex>=0.9.3,<0.10`。
> - **公式识别。** 嵌套的 LaTeX 环境在公式首尾被截断时，按嵌套顺序补齐缺失的标签，并正确区分 `align` 和 `align*`。[#5924](https://github.com/opendatalab/MinerU/pull/5924)
> ---
> Fixed an issue in Basic and Standard where an image could replace text and obscure grid lines beneath a stamp in a table.
> …

### [mineru-4.5.2-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.2-released) — MinerU 4.5.2
<sub>2026-12-25 · 3d ago</sub>

> 改进命令行表格显示，方便在窄终端中区分文件，也方便将完整路径保存到文件。
> - **终端显示。** 资源列表和服务状态等表格统一采用无边框布局，改善中英文混排时的列对齐。列表中的长路径从左侧省略，优先显示文件名。详情、监控目录和规则中的长字段会换行显示。
> - **管道与重定向。** 将表格传给其他命令或写入文件时，保留完整路径，去掉行尾多余的空格。`--json` 输出格式保持不变。
> ---
> CLI tables make it easier to tell files apart in narrow terminals and save full paths to a file.
> - **Terminal output.** Resource lists and server status now use borderless tables for better alignment of Chinese and English text. Lists shorten long paths from the left to keep filenames visible. Detail views, watch directories, and rules wrap long fields across lines.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [Merge dev into master for Doclib paths and bilingual SDK guides](https://github.com/opendatalab/MinerU/commit/61a9969cc6090da503be4c00dd91b761ae31cad3) | myhloli |
| 2026-12-27 | [Merge pull request #5948 from myhloli/codex/5946-python-sdk](https://github.com/opendatalab/MinerU/commit/adc2244c16fda9f2fec119c55b6c6152cdab85dd) | myhloli |
| 2026-12-27 | [docs: simplify Python SDK quick start and document Doclib usage](https://github.com/opendatalab/MinerU/commit/05d20bd80360b936f92d1a3886173801cc0ad417) | myhloli |
| 2026-12-27 | [fix(doclib): normalize parse request paths consistently](https://github.com/opendatalab/MinerU/commit/a5f129df254efce4c9608e00279988cb066e6b29) | myhloli |
| 2026-12-26 | [docs: sync coordinate links and fix the 4.5.6 changelog anchor](https://github.com/opendatalab/MinerU/commit/a59839375e15e946fe62fa9bf2e28b2e17b63f60) | myhloli |
| 2026-12-26 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/554bd2b87ecdd34704eb4e66fff2882e4db594a2) | github-actions[bot] |
| 2026-12-26 | [docs: use stable anchors for visual block coordinates in MkDocs](https://github.com/opendatalab/MinerU/commit/04764dbb25b1dd6a6f9bb0baa757a25d9b297d93) | myhloli |
| 2026-12-26 | [docs(release): document MinerU 4.5.6 and Middle JSON 2.1 migration](https://github.com/opendatalab/MinerU/commit/475e90cd868aa301d652974ef57367032c153cff) | myhloli |
| 2026-12-26 | [Merge Middle JSON 2.1 and the WebUI Star badge into dev](https://github.com/opendatalab/MinerU/commit/a928dce8e2f1bd46c57d66a5333a3588c7270d6c) | myhloli |
| 2026-12-26 | [Merge dev into master for MinerU 4.5.6](https://github.com/opendatalab/MinerU/commit/79513740a5b5acef2265bd08fb20489cc71af13e) | myhloli |

[See all commits ↗](https://github.com/opendatalab/MinerU/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opendatalab/MinerU.git
```
