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
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2026-01-05 |
| 📦 **Latest release** | [react@0.3.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.3.0) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 437.7 MB |
| 🌐 **Website** | https://openviking.ai |

## 📦 Recent releases

### [react@0.3.0](https://github.com/volcengine/OpenViking/releases/tag/react%400.3.0) — @openviking/react 0.3.0
<sub>2026-11-30 · today</sub>

> **en-US**
> **Minor Changes**
> - 8769c9e: Add `slots.activationIntro` to replace or hide the activation introduction while preserving Console's Enable, Retry and status controls. Add `labels.activationTitle` and `labels.activationDescription` for custom text, with empty strings hiding the respective text. Existing media and default presentation remain compatible, and presentation changes do not restart activation checks or reset the draft.
> - a5b2007: Add a responsive Console skeleton for hosts that need to resolve available modes before rendering the Console.
> - fc16795: Add `getOpenVikingDirectoryTourSteps(locale)` with complete English and Chinese directory explanations, and align the built-in memories, sessions and experiences illustrations. Remove copied step text from the demo. The default card no longer shows a close button; set `showCloseButton` and provide `onClose` to restore it. Escape and custom-content close actions still use `onClose`. Consumers should remove old text and illustration overrides to use the updated preset.
> - c2cb080: Expose `FilePreviewLoading` so host content areas can reuse the file preview loading style with their own label.
> …

### [openviking-superagent@0.5.7-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.7-preview) — OpenViking SuperAgent 0.5.7-preview _(pre-release)_
<sub>2026-11-30 · today</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.7-preview/install.sh | sh -s -- --version 0.5.7-preview
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [openviking-superagent@0.5.6-preview](https://github.com/volcengine/OpenViking/releases/tag/openviking-superagent%400.5.6-preview) — OpenViking SuperAgent 0.5.6-preview _(pre-release)_
<sub>2026-11-25 · 5d ago</sub>

> **Install**
> macOS / Linux / WSL2 (this version):
> ```sh
> curl -fsSL https://ovrelease.tos-cn-beijing.volces.com/superagent/releases/0.5.6-preview/install.sh | sh -s -- --version 0.5.6-preview
> ```
> Windows users: use the PowerShell one-line installer in the shared guide below. Windows previews are published separately; this command and these release assets are for macOS / Linux.
> …

### [python-sdk@0.1.21](https://github.com/volcengine/OpenViking/releases/tag/python-sdk%400.1.21)
<sub>2026-11-24 · 6d ago</sub>

> _No notes._

### [cli@0.5.4](https://github.com/volcengine/OpenViking/releases/tag/cli%400.5.4)
<sub>2026-11-24 · 6d ago</sub>

> _No notes._

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [feat(frontend): sync December 3 shared UI and prepare React 0.3.0 (#8…](https://github.com/volcengine/OpenViking/commit/af5978f136f4ab789cd59dea19c7bea635a33561) | yufeng201 |
| 2026-11-30 | [fix(parse): resolve encoded Markdown document destinations (#8312)](https://github.com/volcengine/OpenViking/commit/18dcfaab5884d49de6d2b4edc326b2f32d68a0c6) | ktz03 |
| 2026-11-30 | [feat(snapshot): support deleting historical snapshots (#8429)](https://github.com/volcengine/OpenViking/commit/fedf611b34b72a001051bc9341015525150890ef) | Hao-Yu-la |
| 2026-11-30 | [fix(docs): validate encoded curl query parameters (#8328)](https://github.com/volcengine/OpenViking/commit/a19cc4e6996c5b7d4ff485f6e1b32426e952c9f7) | ktz03 |
| 2026-11-30 | [fix(openclaw-plugin): preserve the end of long recall queries (#8325)](https://github.com/volcengine/OpenViking/commit/2ddcfc340fda0c83149eecbcaeec722063bacd63) | jianyx1 |
| 2026-11-30 | [fix(openclaw-plugin): preserve formatting in captured messages (#8324)](https://github.com/volcengine/OpenViking/commit/44b37a9004d4b0624096004633d251a625f45269) | jianyx1 |
| 2026-11-30 | [feat(observability): 完善 Dashboard 埋点与安全文件上报 (#8459)](https://github.com/volcengine/OpenViking/commit/688c4a0cce42d85ad84812be331410b51bce2c62) | dingerchen |
| 2026-11-30 | [fix(parse): preserve plain-text Atom content in mirrored HTML (#8308)](https://github.com/volcengine/OpenViking/commit/585e854831b689f44afa8510bfc671617912838f) | ktz03 |
| 2026-11-30 | [feat(ovpack): 支持按需后台执行与流式下载 (#8273)](https://github.com/volcengine/OpenViking/commit/71d11906c94106700406d4c8369e5eda7251d841) | qin-ctx |
| 2026-11-30 | [docs(agents): add localized agent connect configs and icons (#8589)](https://github.com/volcengine/OpenViking/commit/85a672443de2f9ddc1e8419fb47740341a8c1bba) | zhouliangyi-dance |

[See all commits ↗](https://github.com/volcengine/OpenViking/commits)

## ⬇️ Get it

```bash
git clone https://github.com/volcengine/OpenViking.git
```
