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
| ⭐ **Stars** | 84.9k |
| 🍴 **Forks** | 7.0k |
| 🐞 **Open issues + PRs** | [13](https://github.com/opendatalab/MinerU/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `extract-data` `layout-analysis` `ocr` `parser` `pdf` `pdf-converter` `python` `document-analysis` `pdf-parser` `pdf-extractor-llm` `pdf-extractor-pretrain` `pdf-extractor-rag` `ai4science` `docx` `pptx` `xlsx` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2024-02-29 |
| 📦 **Latest release** | [mineru-4.4.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.0-released) — 2026-12-08 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 195.7 MB |
| 🌐 **Website** | https://opendatalab.github.io/MinerU/ |

## 📦 Recent releases

### [mineru-4.4.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.0-released) — MinerU 4.4.0
<sub>2026-12-08 · today</sub>

> **4.4.0**
> - **新增长图与长页面 PDF 自适应分页**：自动将网页长截图等纵向长图和超长 PDF 页面切分为接近常规页面比例的多页后再解析。原生 PDF 优先矢量切分，保留文字层与图形；超高表格在完整行边界处分割。命令行、WebUI、API 与 Doclib 统一使用分页结果，WebUI 的预览与双向溯源自动切换到实际解析的 PDF。
> - **改善布局检测**：PP-DocLayoutV2 的 Torch 与 ONNX 后端统一使用 Pillow Lanczos 缩放，提高跨后端结果一致性；多个独立子表已覆盖整体表格框时过滤外层总框，减少表格重复输出。
> - **修复公式定界符配对**：修复公式识别结果中 `\left`/`\right` 跨花括号分组的配对和数量失衡问题，保留可见分隔符及其上下标，减少公式渲染失败。
> - **提升 Router 长时间运行稳定性**：修复任务租约续期导致的 HTTP 连接池耗尽，为续期请求设置读取期限，并将 worker 健康探测隔离到独立连接池，避免高负载下服务失去响应。API 客户端未指定页范围时不再提交空的 `page_range`。
> - **兼容 Transformers 5.26+**：加载布局模型时关闭默认启用的 Hub kernels，避免离线或受限网络环境下在线校验失败。
> …

### [mineru-4.3.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.3.0-released) — MinerU 4.3.0
<sub>2026-12-01 · 7d ago</sub>

> **4.3.0**
> - **增强 Flash 原生 PDF 解析**：基于逐页伪置信度自动回落，样本中约 7% 的页面使用布局模型，以较小的额外性能开销显著提升困难页面的解析精度。
> - **PDF 小页面自适应渲染**：根据页面尺寸自动提高渲染分辨率，改善小幅面文档的识别效果。
> - **改善表格解析**：优化表格结构与单元格文本恢复，自动处理换行文本拼接，支持保留原生粗体、斜体样式。
> - **优化 WebUI**：新增原文与解析结果的双向滚动联动，支持启动时配置转换并发数。
> - **新增命令行更新提示**：后台检查并提示新稳定版，不阻塞命令执行，支持按需关闭。
> …

### [mineru-4.2.3-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.2.3-released) — MinerU 4.2.3
<sub>2026-11-16 · 21d ago</sub>

> **4.2.3**
> - **新增单文件执行超时与托管恢复**。WebUI、Router 和 API Server 支持 `--task-timeout`，默认 `3600` 秒，从取得解析名额开始计时，覆盖解析和服务端产物打包。超时任务返回 `task_timeout`，独立 API 停止接收新任务，由部署方重建服务。Router 通过父进程监督回收超时 worker 及模型子进程，并重新启动服务，即使执行线程、事件循环或取消清理挂起也能触发恢复。
> - **改善 WebUI 恢复体验与进程清理**。本地 WebUI 由 Router 托管唯一 worker，恢复期间显示状态，尚未提交的排队请求在服务就绪后继续。旧 worker 上其他未完成请求返回 `worker_restarted`，问题文件可手动重试。完善 Windows 进程树、临时目录与控制通道回收，明确报告模型预加载失败，并在连续三次启动恢复失败后停止自动重试。
> - **修复 Doclib 全文检索被图片载荷挤占**。构造检索文本时提取正文、公式和图表说明，再应用字符预算，避免内嵌图片的 base64 内容占满索引而遗漏正文。升级后从解析缓存重建已有索引，并保留跨页内容续接。缓存不完整的文档会记录迁移原因，补齐缓存或重新解析后重启 Doclib 可继续迁移。
> - **提前检查 vLLM 与 Transformers 兼容性**。启动引擎前识别 `vllm<0.29.0` 与 `transformers>=5.23.0` 的不兼容组合，并给出升级 vLLM 或调整 Transformers 版本范围的明确提示，减少模型加载阶段难以定位的失败。
> - **更新 DocVortex 依赖**。最低版本提升至 `0.6.24`，同步原生文档解析与共享渲染能力的改进。
> …

### [mineru-4.2.2-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.2.2-released) — MinerU 4.2.2
<sub>2026-11-13 · 25d ago</sub>

> **4.2.2**
> - **完善本地 VLM 引擎的故障传播与生命周期管理**。统一消费 LMDeploy、vLLM、llama.cpp 和 MLX 的公共健康与失效契约；确认引擎失效后停止复用缓存实例，并通知关联宿主，避免把全局故障当作普通识别失败而静默降级。普通单片识别失败仍保留既有回退。
> - **增强解析服务的健康检查与任务清理**。周期探测已加载且支持健康检查的运行时；暂时不可用时拒绝新推理，恢复健康后重新开放。确认引擎死亡时，健康与能力接口返回明确错误，运行及排队任务按既有边界清理，恢复由宿主管理。完善关闭期间的在途探测、取消和资源释放顺序。
> - **修复批量解析的输入与错误处理**。使用内容签名和容器识别验证文件，避免 Office 锁文件阻断后续文档，同时保留名称以 `~$` 开头的合法文档。明确的损坏、加密、资源限制、输入缺失及权限错误记录为单项失败并继续；引擎、服务或输出故障停止后续处理。摘要分别报告成功、跳过、失败和未处理数量，部分失败返回非零退出码。
> - **修复批量输出路径判断**。目录和多文件输入始终采用目录输出，只有一个文档时也保持相同语义。支持已有或新建的 `results.v1`、`results.md` 等带点目录，拒绝将批量结果写入已有普通文件；显式单文件输出继续支持覆盖目标文件。
> - **明确阅读与导出的职责**。`mineru read` 的 Markdown 输出用于渐进阅读，保留 stdout、JSON 和续读提示；`--output PATH` 仅用于图片。保存当前文本片段可使用重定向或 SDK，完整导出指定页范围使用 `mineru parse ... -o ...`，避免把受阅读预算限制的片段误当成完整产物。
> …

### [mineru-4.2.1-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.2.1-released) — MinerU 4.2.1
<sub>2026-11-11 · 27d ago</sub>

> **4.2.1**
> - **修复 Doclib 截断续读遗漏内容**。Markdown 文档或单页读取在 `context=0` 时，达到长度限制后通过 `next_request.locator` 与 `next_request.after` 继续读取当前页的剩余内容，读完后再建议下一页。CLI 续读标记和 SDK 文档同步更新。
> - **完善托管解析服务的故障恢复**。连续启动或重启失败达到上限后停止自动重试，并清理残留进程。重新设置托管模式或档位、重启文档库服务后可再次尝试恢复。切换模式、档位及关闭服务时，完善旧进程和控制通道的回收。
> - **修复 Windows 托管服务端口探测**。按照服务实际绑定行为检查端口，在非严格端口模式下跳过已占用或被系统保留的端口，减少探测成功后仍无法启动的问题。
> - **改善文档库服务的优雅退出**。通过宿主停机回调执行生命周期清理，使 Windows 关闭流程也能回收后台任务、托管解析进程和数据库资源。
> - **修复 Windows GPU 显存信息缺失**。完善 DXGI 与硬件库存的 PCI 地址匹配，在同型号设备条目存在歧义时保留一致的显存和设备属性，提高硬件诊断信息的完整性。
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [Merge pull request #5857 from myhloli/dev](https://github.com/opendatalab/MinerU/commit/b43b76e09c1b8693fbad199e88f416e61324cfa0) | myhloli |
| 2026-12-08 | [fix(docker): use vLLM 0.29.0 for the CUDA 12.9 base image](https://github.com/opendatalab/MinerU/commit/fded90768d51a709d0f7bf57c6297429b4a9bccd) | myhloli |
| 2026-12-08 | [chore: sync recent releases in issue templates](https://github.com/opendatalab/MinerU/commit/11a7d5d1b8579815f6d42fcfbbfa199cdb522d19) | github-actions[bot] |
| 2026-12-08 | [Merge pull request #5856 from myhloli/codex/release-4-4-0](https://github.com/opendatalab/MinerU/commit/364d82da29bd667b0f6020d13357bf868c7f68fb) | myhloli |
| 2026-12-08 | [chore: prepare MinerU 4.4.0 release](https://github.com/opendatalab/MinerU/commit/1bfd31653d01f7e84c8127fd2728cacc412f8b7c) | myhloli |
| 2026-12-08 | [Merge pull request #5855 from opendatalab/dev](https://github.com/opendatalab/MinerU/commit/db50c054faf50c7534c8eb49748a5eacc0a8b7e9) | myhloli |
| 2026-12-08 | [Merge pull request #5854 from myhloli/dev](https://github.com/opendatalab/MinerU/commit/1352bb89fc6049c24425380c5ee802ea631d3167) | myhloli |
| 2026-12-08 | [refactor(mfr): simplify left/right repair by degrading scripted cross…](https://github.com/opendatalab/MinerU/commit/cebf4101d8954f1dff2285a314457daf9c2a5bfe) | myhloli |
| 2026-12-08 | [fix(mfr): reject unknown-arity script commands and handle comments be…](https://github.com/opendatalab/MinerU/commit/710d9023fb6823e5a7783f24f984d66a1fd27c06) | myhloli |
| 2026-12-08 | [fix(mfr): respect control-word arity when relocating attached right-d…](https://github.com/opendatalab/MinerU/commit/0951897116df118738001cc87010e30dc905153f) | myhloli |

[See all commits ↗](https://github.com/opendatalab/MinerU/commits)

## ⬇️ Get it

```bash
git clone https://github.com/opendatalab/MinerU.git
```
