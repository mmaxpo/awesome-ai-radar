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
| 🍴 **Forks** | 3.7k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 56% · TypeScript 21% · Rust 10% · JavaScript 5% · CSS 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [react@0.5.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.5.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 455.2 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [react@0.5.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.5.0) — @openviking/react 0.5.0
<sub>2026-12-09 · today</sub>

> **en-US**
> **Minor Changes**
> - Bundle built-in Agentic UI components for FilePreview and VikingBot and remove the optional `@ark-design/ui` peer dependency. Replace Arco Design Notification usage with the shared stacked notification component, defer VikingBot citation popover portals until the trigger mounts for SSR safety, keep session ID copying available in read-only session history, and scope command suggestion Escape handling to the console trigger and panel.
> - Include PDFium and Noto font licenses in the npm package and restore missing viewer assets during incremental builds. Host errors now appear in the default task stack, and updating the request error callback preserves the SDK client.
> - Use single braces for translation variables, such as `{name}`, including in translations supplied through `initI18n` or `addResourceBundle`. The collapsed notification now shows the actual count.
> **Patch Changes**
> …

### [openviking-superagent@0.5.8-final-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.8-final-preview) — OpenViking SuperAgent 0.5.8-final-preview _(pre-release)_
<sub>2026-12-09 · today</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.8-final-preview/install.sh | sh -s -- --version 0.5.8-final-preview
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [react@0.4.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.4.0) — @openviking/react 0.4.0
<sub>2026-12-04 · 4d ago</sub>

> **en-US**
> **Minor Changes**
> - 8d5ca19: AgentConnect now uses the language set by `initI18n` for both interface text and the catalog. Remove the `locale` prop and initialize the library language at the app entry instead.
> - 8d5ca19: Components and modules use their own i18next instance with the `openviking-ui` namespace and default to Chinese. Import `initI18n` and `getI18n` from `@openviking/react/i18n`. Use `labels` for individual copy overrides. Existing `locale` props affect formatting and layout only. Open views update when new translations arrive.
>   Load an Arco Design stylesheet at the application entry. React 19 hosts must also load the Arco React 19 adapter. See the package README for the migration steps.
> - 8d5ca19: Use Arco Design Tooltip throughout the React package. Install `@arco-design/web-react@2.66.15` in the host and load Arco's default stylesheet or the host's Arco theme once at the application entry.
> …

### [v0.5.8](https://github.com/volcengine/OpenViking/releases/tag/v0.5.8)
<sub>2026-12-07 · 2d ago</sub>

> **中文**
> **主要更新**
> - **Gateway 上游管理：顺序、故障转移与成本估算**：Studio 按 Gateway 实际选择顺序列出上游，可拖拽或用键盘调整顺序，并能用已保存的凭证发现模型 ID（[#8680](https://github.com/volcengine/OpenViking/pull/8680)）。上游可选开启 `failover`：在客户端尚未收到任何响应前，遇到连接失败、402、429、5xx 或指定的欠费/订阅类 403 时，改走下一个上游；只有 Messages、Chat Completions 和 Responses 请求会切换，超时和工具续写不重试（[#8681](https://github.com/volcengine/OpenViking/pull/8681)）。上游新增按模型配置的 `prices`，Studio 据此按每次调用的用量估算请求和总览成本，不新增计费表；`request_log_limit` 默认 10000（[#8682](https://github.com/volcengine/OpenViking/pull/8682)）。请求日志展示隐私密钥封存（sealing）的计数、耗时与失败原因（[#8741](https://github.com/volcengine/OpenViking/pull/8741)）。会话开场说明会写明 Gateway 所连的 OpenViking 服务、账户和用户，提醒模型本地 `ov` CLI 可能连到另一个库（[#8808](https://github.com/volcengine/OpenViking/pull/8808)）。
> - **OVPack 全链路流式读写与 v3 多文件分片**：`export` / `backup` / `import` / `restore` 的服务端、`ov` CLI 和 Python / Go / TypeScript SDK 全部改为流式上传下载。`ov export` / `ov backup` 新增 `--max-part-size`，输出 `manifest.json` + `part-0001.ovpack`… 的分片目录；`import` / `restore` 自动识别单文件或分片目录。PR 中的实测显示，300 × 1MB 备份场景 CLI 峰值内存从约 703 MB 降到约 31 MB（[#8816](https://github.com/volcengine/OpenViking/pull/8816)）。
> - **Agent 插件统一到共享流程，新增 GitHub Copilot**：各 Coding Agent 插件的采集、提交、召回、离线队列与会话开场逻辑收敛到 `examples/agent-hook-plugin/lib/flow/`，每个 Harness 只保留一层薄适配。Claude Code、Codex、Cursor、TRAE、Antigravity、ZCode、Kimi Code、CodeBuddy、Qoder 合并为同一个插件目录，OpenCode、DSH、pi 复用同一流程（[#8604](https://github.com/volcengine/OpenViking/pull/8604)）。在此基础上新增 GitHub Copilot CLI 支持，安装器可选 `--harness copilot`（[#8845](https://github.com/volcengine/OpenViking/pull/8845)）。纯 MCP 客户端的文档新增可直接粘贴的模型提示词，`openviking-memory` Skill 同步更新召回与保存规则（[#8864](https://github.com/volcengine/OpenViking/pull/8864)）。
> - **Item Search（预览）**：`find` 和 list 模式的 `search` 支持 `search_as_item=true`（CLI 为 `--search-as-item`），把命中文件按已声明的目录（Item）聚合返回，聚合分数可选 `max` / `sum`。目录通过 `mkdir` 或 `add_resource` 的 `as_item=true` 声明。该能力仅支持商业版 VikingDB，本地索引对 Item 请求返回 HTTP 501（[#7815](https://github.com/volcengine/OpenViking/pull/7815)、[#8872](https://github.com/volcengine/OpenViking/pull/8872)）。
> …

### [python-sdk@0.1.23](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.23)
<sub>2026-12-07 · 2d ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [feat(accounts): export authoritative account state (#9164)](https://github.com/volcengine/OpenViking/commit/fa4ce96ec61b3b4529751a24f288f8c269d5913e) | zhanglistar |
| 2026-12-09 | [feat(frontend): bundle agentic-ui and prepare @openviking/react@0.5.0…](https://github.com/volcengine/OpenViking/commit/51d2de4bce976be1b72ce8d5bfc95f5159b73181) | yufeng201 |
| 2026-12-09 | [feat(sdk/go): support request-scoped User and ActorPeerID in WithOpti…](https://github.com/volcengine/OpenViking/commit/3d0f92db81008d9929dd9e03b7b8f9940132c5b0) | JerryOMG1 |
| 2026-12-09 | [fix(skill,storage): add_skill 默认关闭 as_item 并移除无用 partition_by (#9160)](https://github.com/volcengine/OpenViking/commit/d1798b917a4eef7a5f2d048ddc6cfea41572e93e) | qin-ctx |
| 2026-12-09 | [fix(resource): 修复导入章节摘要的来源链接 (#9154)](https://github.com/volcengine/OpenViking/commit/6a1202fbb1b7c2441e99e0f293437d9859707478) | yangxinxin-7 |
| 2026-12-09 | [feat(compile): normalize compile names containing spaces (#9152)](https://github.com/volcengine/OpenViking/commit/fe35a33e0cd43b16c95302db8ca9f2467ccb2e15) | fujiajie666 |
| 2026-12-09 | [perf(fs): 拆分 VikingFS.stat_raw 并收敛 stat 参数 (#9148)](https://github.com/volcengine/OpenViking/commit/b275c7f566989dda37c5e382e3c47f504caed6d9) | qin-ctx |
| 2026-12-09 | [fix(gateway): store no OpenViking key in key records under openviking…](https://github.com/volcengine/OpenViking/commit/4c55f9f66d6909d7f2fc8a071261db0c558411f4) | t0saki |
| 2026-12-09 | [fix(resource): preserve document source URLs in chapter .abstract.md …](https://github.com/volcengine/OpenViking/commit/7ab3828a33e382386958ac6481e1b0b5f3b55922) | yangxinxin-7 |
| 2026-12-09 | [fix(memory): split text parts in mixed image messages (#9019)](https://github.com/volcengine/OpenViking/commit/24e61e67530585c0bc467b1cd0205316b7cc73ca) | heaoxiang-ai |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
