# openai/openai-agents-python

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/openai/openai-agents-python)

> A lightweight, powerful framework for multi-agent workflows

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | OpenAI's official lightweight multi-agent SDK |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 31.8k |
| 🍴 **Forks** | 5.4k |
| 🐞 **Open issues + PRs** | [8](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.30.0](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 224.5 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v0.30.0](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0)
<sub>2026-12-24 · 9d ago</sub>

> **[0.30.0](https://github.com/openai/openai-agents-python/compare/v0.29.0...v0.30.0) (2026-12-24)**
> **Features**
> * configure the input format for initial guardrails ([#6951](https://github.com/openai/openai-agents-python/issues/6951)) ([f16f532](https://github.com/openai/openai-agents-python/commit/f16f5328aadb459f1fd03df1be0de27b519a5277))
> **Bug Fixes**
> * allow input before a pending handoff on resume ([#6957](https://github.com/openai/openai-agents-python/issues/6957)) ([c5b16f3](https://github.com/openai/openai-agents-python/commit/c5b16f32671d30d17570e6c6e5c1578ed41dbb77))
> * allow RunState.add_input before a pending handoff ([#6962](https://github.com/openai/openai-agents-python/issues/6962)) ([f8bbbe9](https://github.com/openai/openai-agents-python/commit/f8bbbe995099c9ec0f2238d48a6053f3758345f2))
> …

### [v0.29.0](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0)
<sub>2026-12-21 · 11d ago</sub>

> **[0.29.0](https://github.com/openai/openai-agents-python/compare/v0.28.0...v0.29.0) (2026-12-21)**
> **Features**
> * add an optional A2A Agent executor ([#6670](https://github.com/openai/openai-agents-python/issues/6670)) ([838fd6d](https://github.com/openai/openai-agents-python/commit/838fd6d3b7f1c8b0b27c40284f9a816235376d15))
> * add camera-assisted clothing stock checks to the GPT-Live example ([c671013](https://github.com/openai/openai-agents-python/commit/c671013a51ed61c3ac7610aa0680d46f45ab6ff8))
> * add cooperative cancellation for non-streaming Runner tasks ([#6778](https://github.com/openai/openai-agents-python/issues/6778)) ([efd5a2d](https://github.com/openai/openai-agents-python/commit/efd5a2db80cca05c4f45d4bc4cc2ec17f5d2e536))
> * expose Agents SDK runs through an optional A2A executor ([838fd6d](https://github.com/openai/openai-agents-python/commit/838fd6d3b7f1c8b0b27c40284f9a816235376d15))
> …

### [v0.28.0](https://github.com/openai/openai-agents-python/releases/tag/v0.28.0)
<sub>2026-12-18 · 14d ago</sub>

> **[0.28.0](https://github.com/openai/openai-agents-python/compare/v0.27.0...v0.28.0) (2026-12-18)**
> **Features**
> * add an optional typed A2A client for Python agents ([#6725](https://github.com/openai/openai-agents-python/issues/6725)) ([80deee4](https://github.com/openai/openai-agents-python/commit/80deee41e4bd6c40b640707853f8197756b584bb))
> * add optional speech synthesis limits to VoicePipeline ([#6730](https://github.com/openai/openai-agents-python/issues/6730)) ([68164e6](https://github.com/openai/openai-agents-python/commit/68164e6bad52285508164e369646f37484fdf9ec))
> * identify model and guardrail failures in streamed runs ([#6727](https://github.com/openai/openai-agents-python/issues/6727)) ([28d9e74](https://github.com/openai/openai-agents-python/commit/28d9e749cb4e515aa566e3a273af2805318ab6e6))
> * let integrations inspect and remove trace processors ([#6688](https://github.com/openai/openai-agents-python/issues/6688)) ([f997fdc](https://github.com/openai/openai-agents-python/commit/f997fdc44f9a99b6c41d5b75ea59620100144c58))
> …

### [v1.0.0-alpha.7](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7) — OpenAI Agents SDK v1.0.0-alpha.7 _(pre-release)_
<sub>2026-12-14 · 18d ago</sub>

> **OpenAI Agents SDK for Python v1.0.0-alpha.7**
> Code Mode now works with stored Responses. You can keep selected functions out of code cells and show progress as tool arguments arrive. The experimental Temporal adapter adds specialists, concurrent children and searchable tool catalogs.
> **Upgrading from [alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6)?** A command retry can ask for approval again. The SDK can reject a successful MCP response before your transform runs. If you run the POSIX gateway, check where you installed the SDK.
> [Upgrading](#user-content-upgrading) · [What's new](#user-content-whats-new) · [Install alpha.7](#user-content-install-alpha7) · [Run the tutor](#user-content-run-the-tutor)
> **<a name="user-content-upgrading"></a>Upgrading**
> The package version is `1.0.0a7`. Codex stays at `0.173.0`. Python dependency requirements and existing public parameter defaults are unchanged.
> …

### [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0)
<sub>2026-12-09 · 23d ago</sub>

> **[0.27.0](https://github.com/openai/openai-agents-python/compare/v0.26.2...v0.27.0) (2026-12-09)**
> **Features**
> * **realtime:** include the call ID in tool start and end events ([#6450](https://github.com/openai/openai-agents-python/issues/6450)) ([383b222](https://github.com/openai/openai-agents-python/commit/383b222ceacb76ef3f406bb365658337f66c6aa9))
> * **tracing:** let processors opt in to function tool call IDs ([#6526](https://github.com/openai/openai-agents-python/issues/6526)) ([82a5816](https://github.com/openai/openai-agents-python/commit/82a58166a54666fd5c9db9b0667d82bd40371ef2))
> **Bug Fixes**
> * **ci:** disable persisted checkout credentials in test jobs ([#6328](https://github.com/openai/openai-agents-python/issues/6328)) ([b5ee3d5](https://github.com/openai/openai-agents-python/commit/b5ee3d582f31556b5bd92f26fc2b7aeb20901435))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [fix: preserve RunState ownership after completed handoffs (#7198)](https://github.com/openai/openai-agents-python/commit/285540d7289fc8fdd9efac3f56cf9e562709961e) | seratch |
| 2027-01-02 | [fix: reject ambiguous handoff owners when saving interrupted runs (#7…](https://github.com/openai/openai-agents-python/commit/0e8c9b1396da6e8f6293bdc008b88e8be88a88ff) | seratch |
| 2027-01-02 | [fix: preserve sibling sandbox checkpoints across approvals (#7189)](https://github.com/openai/openai-agents-python/commit/cd98e59050ebf9246cde99608f13d781055a3ad2) | seratch |
| 2027-01-02 | [fix: reject ambiguous sibling sandbox snapshot restores (#7195)](https://github.com/openai/openai-agents-python/commit/05f933eaef5de523f66816905d2ab75375079dfe) | seratch |
| 2027-01-02 | [fix: preserve new files in nested UnixLocal handoffs (#7191)](https://github.com/openai/openai-agents-python/commit/8000c57548e3e5a7951e900ac9741ffcf75cde66) | seratch |
| 2027-01-02 | [chore: limit host access during verification and snapshot tests (#7196)](https://github.com/openai/openai-agents-python/commit/987a32faa608432ebdbbe17528b560cb73f07d70) | seratch |
| 2027-01-02 | [docs: document when to edit shared session history (#7192)](https://github.com/openai/openai-agents-python/commit/cbf7cc473b4f2f1658c192555addb39ddee5e1d8) | seratch |
| 2027-01-02 | [fix: preserve named sandbox checkpoints on failed retries (#7187)](https://github.com/openai/openai-agents-python/commit/1d256e00d61b1937c17ee762d6fe02bb9b0adaaa) | seratch |
| 2027-01-02 | [fix: isolate nested sandbox snapshots on approval resume (#7186)](https://github.com/openai/openai-agents-python/commit/3a29ec04b41a053c4c0a17a1069f77d7128a3112) | seratch |
| 2027-01-02 | [fix: preserve existing snapshots when fresh sandbox runs fail (#7184)](https://github.com/openai/openai-agents-python/commit/2f528e51155b440faded31ef9b6739e13d2396cc) | seratch |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
