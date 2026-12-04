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
| ⭐ **Stars** | 43.2k |
| 🍴 **Forks** | 3.6k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 60% · TypeScript 18% · Rust 11% · JavaScript 5% · MDX 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [python-sdk@0.1.22](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.22) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 441.0 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [python-sdk@0.1.22](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.22)
<sub>2026-12-02 · yesterday</sub>

> _No notes._

### [react@0.3.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.3.0) — @openviking/react 0.3.0
<sub>2026-11-30 · 3d ago</sub>

> **en-US**
> **Minor Changes**
> - 8769c9e: Add `slots.activationIntro` to replace or hide the activation introduction while preserving Console's Enable, Retry and status controls. Add `labels.activationTitle` and `labels.activationDescription` for custom text, with empty strings hiding the respective text. Existing media and default presentation remain compatible, and presentation changes do not restart activation checks or reset the draft.
> - a5b2007: Add a responsive Console skeleton for hosts that need to resolve available modes before rendering the Console.
> - fc16795: Add `getOpenVikingDirectoryTourSteps(locale)` with complete English and Chinese directory explanations, and align the built-in memories, sessions and experiences illustrations. Remove copied step text from the demo. The default card no longer shows a close button; set `showCloseButton` and provide `onClose` to restore it. Escape and custom-content close actions still use `onClose`. Consumers should remove old text and illustration overrides to use the updated preset.
> - c2cb080: Expose `FilePreviewLoading` so host content areas can reuse the file preview loading style with their own label.
> …

### [openviking-superagent@0.5.7-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.7-preview) — OpenViking SuperAgent 0.5.7-preview _(pre-release)_
<sub>2026-11-30 · 3d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.7-preview/install.sh | sh -s -- --version 0.5.7-preview
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [v0.5.7](https://github.com/volcengine/OpenViking/releases/tag/v0.5.7)
<sub>2026-12-01 · 2d ago</sub>

> **中文**
> **主要更新**
> - **PostgreSQL 持久化扩展至 Compile、QueueFS 与可观测性**：`storage.compile_store` 新增 `sqlite` / `mysql` / `postgres` 后端并将 Compile 运行历史统一至 Task 视图（[#8541](https://github.com/volcengine/OpenViking/pull/8541)）；QueueFS 新增持久化 PostgreSQL 后端（[#8233](https://github.com/volcengine/OpenViking/pull/8233)）；Usage 与 Audit 日志新增 PostgreSQL 存储支持（[#8231](https://github.com/volcengine/OpenViking/pull/8231)）。
> - **记忆与隐私能力升级**：支持基于多轨迹结构化证据提炼经验记忆（[#7957](https://github.com/volcengine/OpenViking/pull/7957)）；新增全局用户快照与团队 Compile 状态（[#8292](https://github.com/volcengine/OpenViking/pull/8292)）；隐私检测内置规则扩展 Betterleaks 与 OpenViking Key 检测（[#8585](https://github.com/volcengine/OpenViking/pull/8585)、[#8602](https://github.com/volcengine/OpenViking/pull/8602)）。
> - **核心性能与稳定性修复**：
>   - 递归删除改为 URI 范围清理并跳过不必要的记忆引用扫描，大幅降低大目录删除开销（[#8190](https://github.com/volcengine/OpenViking/pull/8190)、[#8274](https://github.com/volcengine/OpenViking/pull/8274)）；
> …

### [openviking-superagent@0.5.6-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.6-preview) — OpenViking SuperAgent 0.5.6-preview _(pre-release)_
<sub>2026-11-25 · 9d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.6-preview/install.sh | sh -s -- --version 0.5.6-preview
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [fix(session): schedule auto-commit when installing a policy after cap…](https://github.com/volcengine/OpenViking/commit/a2f7d3f0f48ae897fcbb2beaca6097cdb2c5703a) | xixi-box |
| 2026-12-04 | [fix(compile): harden configuration updates and empty-source runs (#8871)](https://github.com/volcengine/OpenViking/commit/c4795017993a4e4f98802d796972a9d612f61bf2) | fujiajie666 |
| 2026-12-03 | [fix(search): limit Item Search to VikingDB (#8872)](https://github.com/volcengine/OpenViking/commit/ed367d762ddb2fed535f58291487a25cf6d68004) | cocolord |
| 2026-12-03 | [[codex] Fix Jev rerank endpoint configuration (#8857)](https://github.com/volcengine/OpenViking/commit/f94a0bc74dcf0f6ae411bcd91b1132fe8d3d2425) | CaucherWang |
| 2026-12-03 | [feat(search): add Item Search (#7815)](https://github.com/volcengine/OpenViking/commit/468f9282e58cd82be01f06036feef6c88dd42205) | cocolord |
| 2026-12-03 | [fix(connector): relax TOS object key validation (#8869)](https://github.com/volcengine/OpenViking/commit/cd727980e14bee9c6bafe8032bdcee7b2d15504c) | duyuxuan0518 |
| 2026-12-03 | [fix(retrieve): use read_visible when prefetching recalled context bod…](https://github.com/volcengine/OpenViking/commit/1cefa312d3e0e4932418d3df81d51fe84b9999f8) | wycocoyu |
| 2026-12-03 | [docs(mcp,skills): add a model prompt for MCP-only clients and align t…](https://github.com/volcengine/OpenViking/commit/daf1ecc633e40c94645b328e3440954eec59e0c5) | t0saki |
| 2026-12-03 | [Feature/upgrade live context (#8817)](https://github.com/volcengine/OpenViking/commit/1c6953648ab33a9011742fe0aa89b99f2918af2b) | vikinglbx |
| 2026-12-03 | [feat(studio): show secret sealing in the gateway request log (#8741)](https://github.com/volcengine/OpenViking/commit/7783a7603ca4db583f1cbfd516aa847ab6491844) | t0saki |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
