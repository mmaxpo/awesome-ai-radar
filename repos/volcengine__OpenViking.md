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
| 🐞 **Open issues + PRs** | [1.7k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 60% · TypeScript 18% · Rust 11% · JavaScript 5% · MDX 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [python-sdk@0.1.22](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.22) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 440.5 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [python-sdk@0.1.22](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.22)
<sub>2026-12-02 · today</sub>

> _No notes._

### [react@0.3.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.3.0) — @openviking/react 0.3.0
<sub>2026-11-30 · 2d ago</sub>

> **en-US**
> **Minor Changes**
> - 8769c9e: Add `slots.activationIntro` to replace or hide the activation introduction while preserving Console's Enable, Retry and status controls. Add `labels.activationTitle` and `labels.activationDescription` for custom text, with empty strings hiding the respective text. Existing media and default presentation remain compatible, and presentation changes do not restart activation checks or reset the draft.
> - a5b2007: Add a responsive Console skeleton for hosts that need to resolve available modes before rendering the Console.
> - fc16795: Add `getOpenVikingDirectoryTourSteps(locale)` with complete English and Chinese directory explanations, and align the built-in memories, sessions and experiences illustrations. Remove copied step text from the demo. The default card no longer shows a close button; set `showCloseButton` and provide `onClose` to restore it. Escape and custom-content close actions still use `onClose`. Consumers should remove old text and illustration overrides to use the updated preset.
> - c2cb080: Expose `FilePreviewLoading` so host content areas can reuse the file preview loading style with their own label.
> …

### [openviking-superagent@0.5.7-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.7-preview) — OpenViking SuperAgent 0.5.7-preview _(pre-release)_
<sub>2026-11-30 · 2d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.7-preview/install.sh | sh -s -- --version 0.5.7-preview
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [v0.5.7](https://github.com/volcengine/OpenViking/releases/tag/v0.5.7)
<sub>2026-12-01 · yesterday</sub>

> **中文**
> **主要更新**
> - **PostgreSQL 持久化扩展至 Compile、QueueFS 与可观测性**：`storage.compile_store` 新增 `sqlite` / `mysql` / `postgres` 后端并将 Compile 运行历史统一至 Task 视图（[#8541](https://github.com/volcengine/OpenViking/pull/8541)）；QueueFS 新增持久化 PostgreSQL 后端（[#8233](https://github.com/volcengine/OpenViking/pull/8233)）；Usage 与 Audit 日志新增 PostgreSQL 存储支持（[#8231](https://github.com/volcengine/OpenViking/pull/8231)）。
> - **记忆与隐私能力升级**：支持基于多轨迹结构化证据提炼经验记忆（[#7957](https://github.com/volcengine/OpenViking/pull/7957)）；新增全局用户快照与团队 Compile 状态（[#8292](https://github.com/volcengine/OpenViking/pull/8292)）；隐私检测内置规则扩展 Betterleaks 与 OpenViking Key 检测（[#8585](https://github.com/volcengine/OpenViking/pull/8585)、[#8602](https://github.com/volcengine/OpenViking/pull/8602)）。
> - **核心性能与稳定性修复**：
>   - 递归删除改为 URI 范围清理并跳过不必要的记忆引用扫描，大幅降低大目录删除开销（[#8190](https://github.com/volcengine/OpenViking/pull/8190)、[#8274](https://github.com/volcengine/OpenViking/pull/8274)）；
> …

### [openviking-superagent@0.5.6-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.6-preview) — OpenViking SuperAgent 0.5.6-preview _(pre-release)_
<sub>2026-11-25 · 7d ago</sub>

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
| 2026-12-02 | [fix(compile): allow owner_user_id task ownership for one-off runs (#8…](https://github.com/volcengine/OpenViking/commit/5ae5f36322a95e7902e241df3fb755b2a1b7e08c) | FuJiaJie123 |
| 2026-12-02 | [fix(redis)!: require finite positive command timeouts (#8806)](https://github.com/volcengine/OpenViking/commit/2ced8d6ae5ab95b57ef7df9d8a8eff6be12d6b18) | zhanglistar |
| 2026-12-02 | [fix(content): bypass queued tasks for synchronous and deferred writes…](https://github.com/volcengine/OpenViking/commit/78581e04754824fa31341d04c02f1286c63d6dc4) | CaucherWang |
| 2026-12-02 | [fix(storage): preserve S3 cache configuration in native plugins (#8815)](https://github.com/volcengine/OpenViking/commit/9d0e42bde3cd777b7029bd494103cb7e983d739d) | chuanbao666 |
| 2026-12-02 | [fix(pi): align extension with SDK 1.7 strict types (#8811)](https://github.com/volcengine/OpenViking/commit/9f6429e604a488237a84bf41c5cf274936fe6b66) | zhanglistar |
| 2026-12-02 | [fix(privacy): enumerate complete version histories (#8814)](https://github.com/volcengine/OpenViking/commit/e1b497eeffd879d09b208d0dc74cf6490e637725) | chuanbao666 |
| 2026-12-02 | [feat(expiry): 支持 SQLite 到期调度存储 (#8671)](https://github.com/volcengine/OpenViking/commit/f4bd1c1f699476d74d654825b6fb1f7a5bf29bb1) | hezhang-1216 |
| 2026-12-02 | [feat(gateway): name the gateway's OpenViking server, account and user…](https://github.com/volcengine/OpenViking/commit/56e19e566dab01bb44501d8203392abd96f2d1ff) | t0saki |
| 2026-12-02 | [refactor(plugins): one flow in the shared lib, every harness a thin h…](https://github.com/volcengine/OpenViking/commit/eef17428376abbc6345835f06df163a697f901bc) | t0saki |
| 2026-12-02 | [feat(sdk): add request-scoped request IDs (#8797)](https://github.com/volcengine/OpenViking/commit/2e0b05898bb92f5b8cd37d3568fb1a7955aab513) | hezhang-1216 |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
