# volcengine/OpenViking

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/volcengine/OpenViking)

> Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Context database for agents: memory + RAG + skills |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 43.4k |
| 🍴 **Forks** | 3.6k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 60% · TypeScript 18% · Rust 11% · JavaScript 5% · MDX 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [react@0.4.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.4.0) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 448.6 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [react@0.4.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.4.0) — @openviking/react 0.4.0
<sub>2026-12-04 · 3d ago</sub>

> **en-US**
> **Minor Changes**
> - 8d5ca19: AgentConnect now uses the language set by `initI18n` for both interface text and the catalog. Remove the `locale` prop and initialize the library language at the app entry instead.
> - 8d5ca19: Components and modules use their own i18next instance with the `openviking-ui` namespace and default to Chinese. Import `initI18n` and `getI18n` from `@openviking/react/i18n`. Use `labels` for individual copy overrides. Existing `locale` props affect formatting and layout only. Open views update when new translations arrive.
>   Load an Arco Design stylesheet at the application entry. React 19 hosts must also load the Arco React 19 adapter. See the package README for the migration steps.
> - 8d5ca19: Use Arco Design Tooltip throughout the React package. Install `@arco-design/web-react@2.66.15` in the host and load Arco's default stylesheet or the host's Arco theme once at the application entry.
> …

### [v0.5.8](https://github.com/volcengine/OpenViking/releases/tag/v0.5.8)
<sub>2026-12-07 · yesterday</sub>

> **中文**
> **主要更新**
> - **Gateway 上游管理：顺序、故障转移与成本估算**：Studio 按 Gateway 实际选择顺序列出上游，可拖拽或用键盘调整顺序，并能用已保存的凭证发现模型 ID（[#8680](https://github.com/volcengine/OpenViking/pull/8680)）。上游可选开启 `failover`：在客户端尚未收到任何响应前，遇到连接失败、402、429、5xx 或指定的欠费/订阅类 403 时，改走下一个上游；只有 Messages、Chat Completions 和 Responses 请求会切换，超时和工具续写不重试（[#8681](https://github.com/volcengine/OpenViking/pull/8681)）。上游新增按模型配置的 `prices`，Studio 据此按每次调用的用量估算请求和总览成本，不新增计费表；`request_log_limit` 默认 10000（[#8682](https://github.com/volcengine/OpenViking/pull/8682)）。请求日志展示隐私密钥封存（sealing）的计数、耗时与失败原因（[#8741](https://github.com/volcengine/OpenViking/pull/8741)）。会话开场说明会写明 Gateway 所连的 OpenViking 服务、账户和用户，提醒模型本地 `ov` CLI 可能连到另一个库（[#8808](https://github.com/volcengine/OpenViking/pull/8808)）。
> - **OVPack 全链路流式读写与 v3 多文件分片**：`export` / `backup` / `import` / `restore` 的服务端、`ov` CLI 和 Python / Go / TypeScript SDK 全部改为流式上传下载。`ov export` / `ov backup` 新增 `--max-part-size`，输出 `manifest.json` + `part-0001.ovpack`… 的分片目录；`import` / `restore` 自动识别单文件或分片目录。PR 中的实测显示，300 × 1MB 备份场景 CLI 峰值内存从约 703 MB 降到约 31 MB（[#8816](https://github.com/volcengine/OpenViking/pull/8816)）。
> - **Agent 插件统一到共享流程，新增 GitHub Copilot**：各 Coding Agent 插件的采集、提交、召回、离线队列与会话开场逻辑收敛到 `examples/agent-hook-plugin/lib/flow/`，每个 Harness 只保留一层薄适配。Claude Code、Codex、Cursor、TRAE、Antigravity、ZCode、Kimi Code、CodeBuddy、Qoder 合并为同一个插件目录，OpenCode、DSH、pi 复用同一流程（[#8604](https://github.com/volcengine/OpenViking/pull/8604)）。在此基础上新增 GitHub Copilot CLI 支持，安装器可选 `--harness copilot`（[#8845](https://github.com/volcengine/OpenViking/pull/8845)）。纯 MCP 客户端的文档新增可直接粘贴的模型提示词，`openviking-memory` Skill 同步更新召回与保存规则（[#8864](https://github.com/volcengine/OpenViking/pull/8864)）。
> - **Item Search（预览）**：`find` 和 list 模式的 `search` 支持 `search_as_item=true`（CLI 为 `--search-as-item`），把命中文件按已声明的目录（Item）聚合返回，聚合分数可选 `max` / `sum`。目录通过 `mkdir` 或 `add_resource` 的 `as_item=true` 声明。该能力仅支持商业版 VikingDB，本地索引对 Item 请求返回 HTTP 501（[#7815](https://github.com/volcengine/OpenViking/pull/7815)、[#8872](https://github.com/volcengine/OpenViking/pull/8872)）。
> …

### [python-sdk@0.1.23](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.23)
<sub>2026-12-07 · yesterday</sub>

> _No notes._

### [cli@0.5.5](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.5)
<sub>2026-12-07 · yesterday</sub>

> _No notes._

### [python-sdk@0.1.22](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.22)
<sub>2026-12-02 · 6d ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [feat(ragfs): add opt-in stat metadata refresh (#9097)](https://github.com/volcengine/OpenViking/commit/3dac91954acd1ea3356e994886a2241f14eb7e77) | hezhang-1216 |
| 2026-12-08 | [docs(readme): show DolphinBench results (#9103)](https://github.com/volcengine/OpenViking/commit/77775a18273f35bbe8ff2d750038639bad2db3dc) | ZaynJarvis |
| 2026-12-08 | [feat(memory): consolidate sibling directories during session commits …](https://github.com/volcengine/OpenViking/commit/b30a5da9770ae5134e50d804fc5bd2f27c3d7b82) | heaoxiang-ai |
| 2026-12-08 | [fix(ragfs): keep path lock heartbeats running across stalled owners (…](https://github.com/volcengine/OpenViking/commit/bae75fde936924f3ec97970daf198e7129e1c411) | xixi-box |
| 2026-12-08 | [feat(content): 在 read 接口与 MCP 拦截二进制文件并提示下载接口 (#9017)](https://github.com/volcengine/OpenViking/commit/12a9cf17def779fd0a0636df34de868e69dfbf45) | qin-ctx |
| 2026-12-08 | [fix(ovpack): 补齐快照恢复 L2 content 字段并统一向量写入与记忆向量化规则 (#8996)](https://github.com/volcengine/OpenViking/commit/500383abf5f5d8e8776b2b7995581bab22e0e93e) | qin-ctx |
| 2026-12-08 | [fix(bot): preserve tool call IDs in chat streams (#9092)](https://github.com/volcengine/OpenViking/commit/d96280b1fa5b831505bd330e87ca8388588de2b6) | LaamGinghong |
| 2026-12-08 | [feat(grep): add adapter-based full-text search, strict mode, and noti…](https://github.com/volcengine/OpenViking/commit/ec94e0d9c368df1dbbcd8ceae0e3917634274cd6) | wangtao9 |
| 2026-12-08 | [fix(ovpack): validate replacements and support overwrite retries with…](https://github.com/volcengine/OpenViking/commit/c603ed3a424dd3c8ec19593368b1f3e7d629618b) | zhanglistar |
| 2026-12-08 | [fix(semantic): confirm a missing root without the stat cache before s…](https://github.com/volcengine/OpenViking/commit/ccc28b6fa83c001d6082cbf1acf26e9c3822ec8b) | usingnamespacestc |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
