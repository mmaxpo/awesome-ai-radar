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
| ⭐ **Stars** | 43.1k |
| 🍴 **Forks** | 3.6k |
| 🐞 **Open issues + PRs** | [1.7k](https://github.com/volcengine/OpenViking/issues) |
| 💻 **Languages** | Python 60% · TypeScript 18% · Rust 11% · JavaScript 5% · MDX 3% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `context-database` `agentic-rag` `agent-memory` `self-evolving` `agent-plugins` `dsh-plugin` `agent-context` `memory-management` `knowledge-base` `memory` `vector-database` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [react@0.3.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.3.0) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 438.5 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [react@0.3.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.3.0) — @openviking/react 0.3.0
<sub>2026-11-30 · yesterday</sub>

> **en-US**
> **Minor Changes**
> - 8769c9e: Add `slots.activationIntro` to replace or hide the activation introduction while preserving Console's Enable, Retry and status controls. Add `labels.activationTitle` and `labels.activationDescription` for custom text, with empty strings hiding the respective text. Existing media and default presentation remain compatible, and presentation changes do not restart activation checks or reset the draft.
> - a5b2007: Add a responsive Console skeleton for hosts that need to resolve available modes before rendering the Console.
> - fc16795: Add `getOpenVikingDirectoryTourSteps(locale)` with complete English and Chinese directory explanations, and align the built-in memories, sessions and experiences illustrations. Remove copied step text from the demo. The default card no longer shows a close button; set `showCloseButton` and provide `onClose` to restore it. Escape and custom-content close actions still use `onClose`. Consumers should remove old text and illustration overrides to use the updated preset.
> - c2cb080: Expose `FilePreviewLoading` so host content areas can reuse the file preview loading style with their own label.
> …

### [openviking-superagent@0.5.7-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.7-preview) — OpenViking SuperAgent 0.5.7-preview _(pre-release)_
<sub>2026-11-30 · yesterday</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.7-preview/install.sh | sh -s -- --version 0.5.7-preview
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [v0.5.7](https://github.com/volcengine/OpenViking/releases/tag/v0.5.7)
<sub>2026-12-01 · today</sub>

> **中文**
> **主要更新**
> - **PostgreSQL 持久化扩展至 Compile、QueueFS 与可观测性**：`storage.compile_store` 新增 `sqlite` / `mysql` / `postgres` 后端并将 Compile 运行历史统一至 Task 视图（[#8541](https://github.com/volcengine/OpenViking/pull/8541)）；QueueFS 新增持久化 PostgreSQL 后端（[#8233](https://github.com/volcengine/OpenViking/pull/8233)）；Usage 与 Audit 日志新增 PostgreSQL 存储支持（[#8231](https://github.com/volcengine/OpenViking/pull/8231)）。
> - **记忆与隐私能力升级**：支持基于多轨迹结构化证据提炼经验记忆（[#7957](https://github.com/volcengine/OpenViking/pull/7957)）；新增全局用户快照与团队 Compile 状态（[#8292](https://github.com/volcengine/OpenViking/pull/8292)）；隐私检测内置规则扩展 Betterleaks 与 OpenViking Key 检测（[#8585](https://github.com/volcengine/OpenViking/pull/8585)、[#8602](https://github.com/volcengine/OpenViking/pull/8602)）。
> - **核心性能与稳定性修复**：
>   - 递归删除改为 URI 范围清理并跳过不必要的记忆引用扫描，大幅降低大目录删除开销（[#8190](https://github.com/volcengine/OpenViking/pull/8190)、[#8274](https://github.com/volcengine/OpenViking/pull/8274)）；
> …

### [openviking-superagent@0.5.6-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.6-preview) — OpenViking SuperAgent 0.5.6-preview _(pre-release)_
<sub>2026-11-25 · 6d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.6-preview/install.sh | sh -s -- --version 0.5.6-preview
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [python-sdk@0.1.21](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.21)
<sub>2026-11-24 · 7d ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [fix(studio): align group membership with batch API and allow deleting…](https://github.com/volcengine/OpenViking/commit/351cfa8480a74b00d52dbf9323d96594a4012869) | ZaynJarvis |
| 2026-12-01 | [perf(pathlock): parallelize filesystem holder operations (#8428)](https://github.com/volcengine/OpenViking/commit/9373af06a91d5e120a2425a148745127c97b9281) | baojun-zhang |
| 2026-12-01 | [fix(admin): scope frozen files to user data policies (#8662)](https://github.com/volcengine/OpenViking/commit/1339bcc2c09c72e3e8d5dd7280a72b88e4651e43) | MaojiaSheng |
| 2026-12-01 | [fix: accept public RFC6052 DNS64 targets (#8703)](https://github.com/volcengine/OpenViking/commit/e3df3f6ab79fb7ab8eb5b5eeb3b0bba466a45af4) | zhoujh01 |
| 2026-11-30 | [feat(frontend): sync December 3 shared UI and prepare React 0.3.0 (#8…](https://github.com/volcengine/OpenViking/commit/af5978f136f4ab789cd59dea19c7bea635a33561) | yufeng201 |
| 2026-11-30 | [fix(parse): resolve encoded Markdown document destinations (#8312)](https://github.com/volcengine/OpenViking/commit/18dcfaab5884d49de6d2b4edc326b2f32d68a0c6) | ktz03 |
| 2026-11-30 | [feat(snapshot): support deleting historical snapshots (#8429)](https://github.com/volcengine/OpenViking/commit/fedf611b34b72a001051bc9341015525150890ef) | Hao-Yu-la |
| 2026-11-30 | [fix(docs): validate encoded curl query parameters (#8328)](https://github.com/volcengine/OpenViking/commit/a19cc4e6996c5b7d4ff485f6e1b32426e952c9f7) | ktz03 |
| 2026-11-30 | [fix(openclaw-plugin): preserve the end of long recall queries (#8325)](https://github.com/volcengine/OpenViking/commit/2ddcfc340fda0c83149eecbcaeec722063bacd63) | jianyx1 |
| 2026-11-30 | [fix(openclaw-plugin): preserve formatting in captured messages (#8324)](https://github.com/volcengine/OpenViking/commit/44b37a9004d4b0624096004633d251a625f45269) | jianyx1 |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
