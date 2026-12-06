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
| ⭐ **Stars** | 43.3k |
| 🍴 **Forks** | 3.6k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 60% · TypeScript 18% · Rust 11% · JavaScript 5% · MDX 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [react@0.4.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.4.0) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 443.7 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [react@0.4.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.4.0) — @openviking/react 0.4.0
<sub>2026-12-04 · yesterday</sub>

> **en-US**
> **Minor Changes**
> - 8d5ca19: AgentConnect now uses the language set by `initI18n` for both interface text and the catalog. Remove the `locale` prop and initialize the library language at the app entry instead.
> - 8d5ca19: Components and modules use their own i18next instance with the `openviking-ui` namespace and default to Chinese. Import `initI18n` and `getI18n` from `@openviking/react/i18n`. Use `labels` for individual copy overrides. Existing `locale` props affect formatting and layout only. Open views update when new translations arrive.
>   Load an Arco Design stylesheet at the application entry. React 19 hosts must also load the Arco React 19 adapter. See the package README for the migration steps.
> - 8d5ca19: Use Arco Design Tooltip throughout the React package. Install `@arco-design/web-react@2.66.15` in the host and load Arco's default stylesheet or the host's Arco theme once at the application entry.
> …

### [python-sdk@0.1.22](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.22)
<sub>2026-12-02 · 4d ago</sub>

> _No notes._

### [react@0.3.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.3.0) — @openviking/react 0.3.0
<sub>2026-11-30 · 5d ago</sub>

> **en-US**
> **Minor Changes**
> - 8769c9e: Add `slots.activationIntro` to replace or hide the activation introduction while preserving Console's Enable, Retry and status controls. Add `labels.activationTitle` and `labels.activationDescription` for custom text, with empty strings hiding the respective text. Existing media and default presentation remain compatible, and presentation changes do not restart activation checks or reset the draft.
> - a5b2007: Add a responsive Console skeleton for hosts that need to resolve available modes before rendering the Console.
> - fc16795: Add `getOpenVikingDirectoryTourSteps(locale)` with complete English and Chinese directory explanations, and align the built-in memories, sessions and experiences illustrations. Remove copied step text from the demo. The default card no longer shows a close button; set `showCloseButton` and provide `onClose` to restore it. Escape and custom-content close actions still use `onClose`. Consumers should remove old text and illustration overrides to use the updated preset.
> - c2cb080: Expose `FilePreviewLoading` so host content areas can reuse the file preview loading style with their own label.
> …

### [openviking-superagent@0.5.7-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.7-preview) — OpenViking SuperAgent 0.5.7-preview _(pre-release)_
<sub>2026-11-30 · 6d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.7-preview/install.sh | sh -s -- --version 0.5.7-preview
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [v0.5.7](https://github.com/volcengine/OpenViking/releases/tag/v0.5.7)
<sub>2026-12-01 · 5d ago</sub>

> **中文**
> **主要更新**
> - **PostgreSQL 持久化扩展至 Compile、QueueFS 与可观测性**：`storage.compile_store` 新增 `sqlite` / `mysql` / `postgres` 后端并将 Compile 运行历史统一至 Task 视图（[#8541](https://github.com/volcengine/OpenViking/pull/8541)）；QueueFS 新增持久化 PostgreSQL 后端（[#8233](https://github.com/volcengine/OpenViking/pull/8233)）；Usage 与 Audit 日志新增 PostgreSQL 存储支持（[#8231](https://github.com/volcengine/OpenViking/pull/8231)）。
> - **记忆与隐私能力升级**：支持基于多轨迹结构化证据提炼经验记忆（[#7957](https://github.com/volcengine/OpenViking/pull/7957)）；新增全局用户快照与团队 Compile 状态（[#8292](https://github.com/volcengine/OpenViking/pull/8292)）；隐私检测内置规则扩展 Betterleaks 与 OpenViking Key 检测（[#8585](https://github.com/volcengine/OpenViking/pull/8585)、[#8602](https://github.com/volcengine/OpenViking/pull/8602)）。
> - **核心性能与稳定性修复**：
>   - 递归删除改为 URI 范围清理并跳过不必要的记忆引用扫描，大幅降低大目录删除开销（[#8190](https://github.com/volcengine/OpenViking/pull/8190)、[#8274](https://github.com/volcengine/OpenViking/pull/8274)）；
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [docs(onboarding): simplify team onboarding to three turns and two dec…](https://github.com/volcengine/OpenViking/commit/1ba89eaff71753cd426191c6e81bc3c2e20fd0b2) | t0saki |
| 2026-12-04 | [feat(frontend): sync December 3 follow-ups and prepare React 0.4.0 (#…](https://github.com/volcengine/OpenViking/commit/2b68740280312dd372c7a4ca1708aca20a8ab658) | yufeng201 |
| 2026-12-04 | [docs(agent-integrations): state the shared flow once and generate hos…](https://github.com/volcengine/OpenViking/commit/3769841e4f9d8688159ea4de90a939ae50f53a84) | t0saki |
| 2026-12-04 | [fix(storage): serialize directory index commits with ACL updates (#8919)](https://github.com/volcengine/OpenViking/commit/f3c0d54902086a38d07e45b0aec04404026c65e4) | CaucherWang |
| 2026-12-04 | [fix(gateway): keep a compaction summary from ending in a tool call an…](https://github.com/volcengine/OpenViking/commit/104af1ba9ab72870bc58839d2f60210192a7276c) | t0saki |
| 2026-12-04 | [fix(gateway): read the whole model list in the upstream connection te…](https://github.com/volcengine/OpenViking/commit/be1b525dd2bc01af59f838c175d88c6bf880b8a0) | t0saki |
| 2026-12-04 | [fix(gateway): make token counting independent of session tool state (…](https://github.com/volcengine/OpenViking/commit/941ad238077654c351669400d3e4ed7189951c04) | xixi-box |
| 2026-12-04 | [fix(gateway): answer OpenViking tools called from Codex exec scripts …](https://github.com/volcengine/OpenViking/commit/c807b8792f1e48807abc49cefb5b623dffcd9e30) | t0saki |
| 2026-12-04 | [fix(live-context): live context moutns store support read and write s…](https://github.com/volcengine/OpenViking/commit/10a6a5bb4dc27601bd34603effb32f3660e3aaf4) | vikinglbx |
| 2026-12-04 | [fix(ci): make Magpie npm releases opt-in (#8901)](https://github.com/volcengine/OpenViking/commit/2b3cde1efde62934057518c4bfbf3559281ed5a3) | yufeng201 |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
