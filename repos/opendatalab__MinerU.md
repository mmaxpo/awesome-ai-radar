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
| ⭐ **Stars** | 90.2k |
| 🍴 **Forks** | 7.2k |
| 🐞 **Open issues + PRs** | [13](https://github.com/opendatalab/MinerU/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `extract-data` `layout-analysis` `ocr` `parser` `pdf` `pdf-converter` `python` `document-analysis` `pdf-parser` `pdf-extractor-llm` `pdf-extractor-pretrain` `pdf-extractor-rag` `ai4science` `docx` `pptx` `xlsx` `iwork` `wps` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2024-02-29 |
| 📦 **Latest release** | [mineru-4.5.8-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.8-released) — 2026-12-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 252.2 MB |
| 🌐 **Website** | https://opendatalab.github.io/MinerU/ |

## 📦 Recent releases

### [mineru-4.5.8-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.8-released) — MinerU 4.5.8
<sub>2026-12-30 · yesterday</sub>

> - **混合方向扫描件。** 横放的表格转正后，MinerU 会回到原图核对疑似被转歪的页码，减少将正向页码 `089` 误读为 `680` 的情况。[#6003](https://github.com/opendatalab/MinerU/issues/6003)
> - **PDF 表格。** 利用表格线、行底色和文字位置找回漏检的表格，修复部分表格被拆成两段或末行落在表格外的问题。
> - **正文和标题。** 减少相邻段落或分栏交界处的重复文字。扫描件解析时，利用 OCR 复核容易漏掉的正文和小标题。
> 使用 WebUI 时，请将 `mineru` 和 `mineru-webui` 一起升级到 4.5.8。
> ---
> - **Scans with mixed orientations.** After rotating a sideways table upright, MinerU checks page numbers that may have turned sideways against the original scan. This helps prevent an upright `089` from being read as `680`. [#6003](https://github.com/opendatalab/MinerU/issues/6003)
> …

### [mineru-4.5.7-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.7-released) — MinerU 4.5.7
<sub>2026-12-29 · yesterday</sub>

> 现在可以直接将现代 WPS Office 文档、Apple iWork 单文件和 LaTeX 源码转成 Markdown 和结构化数据，无需先转成 PDF。
> - **新增输入格式。** Flash 支持未加密且与 Microsoft Office 兼容的 WPS 文字、表格和演示文件（`.wps`、`.et`、`.dps`），以及未加密的现代 Pages、Numbers 和 Keynote 单文件。LaTeX 支持不超过 8 MiB 的 UTF-8 单文件（`.tex`、`.latex`），解析时不运行 TeX，也不加载外部文件。[输入要求](https://opendatalab.github.io/MinerU/zh/usage/tiers/#native-document-inputs)
> - **批注和备注。** Word 批注及回复可从正文跳转到页末查看。Keynote 跳过隐藏幻灯片，保留演讲者备注。**分享前请检查导出内容，其中默认包含批注作者、已解决的批注和演讲者备注。** 已入库的 Word 文档可用 `mineru parse report.docx --force` 更新批注和搜索索引。
> - **扫描件和多语言 PDF。** 优化页面矫正和文字、公式的局部裁切，减少矫正后表格边缘多出的单元格。Basic 在文本模式下优先用 PDF 可见文字回填表格，减少西里尔字母等被 OCR 误改的情况。修正从右到左书写的文本片段顺序，避免被裁掉的表单文字混入标题。[#5982](https://github.com/opendatalab/MinerU/issues/5982) [#5990](https://github.com/opendatalab/MinerU/issues/5990)
> - **WebUI。** 支持离线预览 WPS Office、iWork 和 LaTeX 源码。向下滚动 Markdown 表格时，表头保持可见。未标明表头时固定首行，遇到跨行单元格会保留完整的合并区域。
> - **文档库和批处理。** 修复相对路径查找、大批量移除文档和重启后已删除的默认排除规则重新生效的问题。批量解析时，单个文件的页码范围错误不再中断其他文件的处理。
> …

### [mineru-4.5.6-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.6-released) — MinerU 4.5.6
<sub>2026-12-26 · 4d ago</sub>

> 图片、表格、图表和代码现在可以连同题注、脚注一起定位。只需要主体时，文档库截图和结构化导出仍保留原来的裁切范围。
> - **原文定位。** 在 WebUI 中选中整组内容可以看到说明文字覆盖的范围。多张子图共用一段图注时，仍可单独点击各张子图或图注。页眉恢复了显示 GitHub 星标数的 Shields.io 缓存徽章，离线时保留项目链接。
> - **坐标协议。** Middle JSON 升至 2.1，包括算法在内的视觉块用一级 `bbox` 表示主体及同页已绑定且有坐标的说明。PDF 和 OFD 必须提供主体框。自行裁图请读取 `block.body.bbox`。Content List V1/V2、Structured Content 和 Doclib 截图继续使用主体框。[坐标示例](https://github.com/opendatalab/MinerU/blob/mineru-4.5.6-released/docs/zh/reference/output_files.md#定位整组内容或单独裁图)
> - **升级。** 请配套升级 SDK、服务端和 WebUI。本版要求 `docvortex>=0.10.0,<0.11`。Doclib 可直接读取支持的历史缓存。独立保存的旧 Middle JSON 可用原始 Model JSON 2.0 和素材重新生成，或重新解析源文档。[迁移说明](https://github.com/opendatalab/MinerU/blob/mineru-4.5.6-released/docs/zh/reference/migration_4.md)
> ---
> Locate a figure, table, chart or code block together with its captions and footnotes. Doclib screenshots and structured exports keep the original body bounds.
> …

### [mineru-4.5.5-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.5-released) — MinerU 4.5.5
<sub>2026-12-26 · 4d ago</sub>

> - **Apple 芯片 Mac。** 修复了使用 MPS 和 `safetensors 0.8.x` 时，首次加载版面模型可能卡住的问题。使用 Python 3.11 至 3.13 的用户现在也能在并行加载前完成预热，避免文档入库或解析服务启动时失去响应。[#5941](https://github.com/opendatalab/MinerU/issues/5941)
> - **文档库。** 在监听目录内重命名子文件夹，或将整个文件夹移入、移出监听目录时，文档库会同步更新其中的文件记录，无需手动重新扫描。[#5940](https://github.com/opendatalab/MinerU/pull/5940)
> ---
> - **Macs with Apple silicon.** Fixed a deadlock during the first load of the layout model with MPS and `safetensors 0.8.x`. MinerU now warms up the first weight read on Python 3.11 through 3.13 as well as 3.14, preventing document ingestion or parse server startup from hanging. [#5941](https://github.com/opendatalab/MinerU/issues/5941)
> - **Doclib.** When you rename a subfolder or move a folder into or out of a watched directory, Doclib updates the records for the files inside without a manual rescan. [#5940](https://github.com/opendatalab/MinerU/pull/5940)
> ---
> …

### [mineru-4.5.4-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.4-released) — MinerU 4.5.4
<sub>2026-12-26 · 5d ago</sub>

> 带噪点的扫描件现在能更快地生成切图，结果包也更小。本版还修复了文档库并发入库和目录监听恢复时可能遗漏文件的问题。
> - **扫描件切图。** 各档位生成的切图统一使用有损 WebP（`quality=90`、`method=0`）。在用户提供的 36 页合成扫描件上，本地测试中切图处理耗时从 2.56 秒降至 0.28 秒，默认结果包合计从 7.12 MB 降至 1.16 MB。实际收益取决于页面内容。有损压缩可能改变细线和色彩边缘的像素。[#5927](https://github.com/opendatalab/MinerU/issues/5927)
> - **文档库。** 多个刷新任务同时发现同一新文件时，文档库会一并保存文件哈希和首次解析任务。目录监听因错误中断后会自动重连，恢复时补扫一次，找回中断期间的变更。[#5935](https://github.com/opendatalab/MinerU/pull/5935) [#5934](https://github.com/opendatalab/MinerU/pull/5934)
> - **Word 和网页。** 保留 Word 注音对应的正文和 HTML 中直接嵌套的子列表。表格中的空链接或无效链接不再中断 DOCX 导出。本版要求 `docvortex>=0.9.5,<0.10`。[DocVortex 0.9.5](https://github.com/myhloli/DocVortex/releases/tag/v0.9.5)
> ---
> MinerU now encodes crops from noisy scans faster and produces smaller result packages. This release also fixes cases where Doclib could miss files during concurrent refreshes or after a folder watch was interrupted.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/60228aa09f6cddd46949b95759aeeb2cb1ea2473) | github-actions[bot] |
| 2026-12-30 | [Merge pull request #6006 from myhloli/codex/release-4-5-8](https://github.com/opendatalab/MinerU/commit/a6b4a64f3c8d78ea98c915113806b092f0b1dabd) | myhloli |
| 2026-12-30 | [chore(release): prepare MinerU 4.5.8](https://github.com/opendatalab/MinerU/commit/51345b40c0c53c814637c5a333cd68a707f61382) | myhloli |
| 2026-12-30 | [Merge pull request #6005 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/305fa8850c2b6ccbb76ad4600dc071cf69044cf0) | myhloli |
| 2026-12-30 | [Merge pull request #6004 from myhloli/dev](https://github.com/opendatalab/MinerU/commit/dde851742a37908ae5896786316e6d82dfff2ae0) | myhloli |
| 2026-12-30 | [feat(pdf): repair split tables, mask OCR overlap crops, and recover w…](https://github.com/opendatalab/MinerU/commit/5025ccc9075b6e589789b36c9ff0a7e8658e772b) | myhloli |
| 2026-12-30 | [fix(pdf): deduplicate cross-block OCR spans and generalize native tab…](https://github.com/opendatalab/MinerU/commit/9fb30a2bb70f7305d0d4461dc5620347f1140c80) | myhloli |
| 2026-12-30 | [fix(ocr): recover upright page numbers on quarter-turn rectified pages](https://github.com/opendatalab/MinerU/commit/aee27695ad33e2e0ac93820d54b3a207d558fdc8) | myhloli |
| 2026-12-30 | [fix(pdf): merge overlapping text tails and recover missed native tables](https://github.com/opendatalab/MinerU/commit/ba5d23e1922ee6a6e5ccfb08c160a6f1e2ff425e) | myhloli |
| 2026-12-29 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/1408d2bf58c6e41ad8e1d7971602d6ca0f2f3c12) | github-actions[bot] |

[See all commits ↗](https://github.com/opendatalab/MinerU/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opendatalab/MinerU.git
```
