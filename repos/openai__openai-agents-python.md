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
| ⭐ **Stars** | 31.7k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [9](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.30.0](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 220.9 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v0.30.0](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0)
<sub>2026-12-24 · 8d ago</sub>

> **[0.30.0](https://github.com/openai/openai-agents-python/compare/v0.29.0...v0.30.0) (2026-12-24)**
> **Features**
> * configure the input format for initial guardrails ([#6951](https://github.com/openai/openai-agents-python/issues/6951)) ([f16f532](https://github.com/openai/openai-agents-python/commit/f16f5328aadb459f1fd03df1be0de27b519a5277))
> **Bug Fixes**
> * allow input before a pending handoff on resume ([#6957](https://github.com/openai/openai-agents-python/issues/6957)) ([c5b16f3](https://github.com/openai/openai-agents-python/commit/c5b16f32671d30d17570e6c6e5c1578ed41dbb77))
> * allow RunState.add_input before a pending handoff ([#6962](https://github.com/openai/openai-agents-python/issues/6962)) ([f8bbbe9](https://github.com/openai/openai-agents-python/commit/f8bbbe995099c9ec0f2238d48a6053f3758345f2))
> …

### [v0.29.0](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0)
<sub>2026-12-21 · 10d ago</sub>

> **[0.29.0](https://github.com/openai/openai-agents-python/compare/v0.28.0...v0.29.0) (2026-12-21)**
> **Features**
> * add an optional A2A Agent executor ([#6670](https://github.com/openai/openai-agents-python/issues/6670)) ([838fd6d](https://github.com/openai/openai-agents-python/commit/838fd6d3b7f1c8b0b27c40284f9a816235376d15))
> * add camera-assisted clothing stock checks to the GPT-Live example ([c671013](https://github.com/openai/openai-agents-python/commit/c671013a51ed61c3ac7610aa0680d46f45ab6ff8))
> * add cooperative cancellation for non-streaming Runner tasks ([#6778](https://github.com/openai/openai-agents-python/issues/6778)) ([efd5a2d](https://github.com/openai/openai-agents-python/commit/efd5a2db80cca05c4f45d4bc4cc2ec17f5d2e536))
> * expose Agents SDK runs through an optional A2A executor ([838fd6d](https://github.com/openai/openai-agents-python/commit/838fd6d3b7f1c8b0b27c40284f9a816235376d15))
> …

### [v0.28.0](https://github.com/openai/openai-agents-python/releases/tag/v0.28.0)
<sub>2026-12-18 · 13d ago</sub>

> **[0.28.0](https://github.com/openai/openai-agents-python/compare/v0.27.0...v0.28.0) (2026-12-18)**
> **Features**
> * add an optional typed A2A client for Python agents ([#6725](https://github.com/openai/openai-agents-python/issues/6725)) ([80deee4](https://github.com/openai/openai-agents-python/commit/80deee41e4bd6c40b640707853f8197756b584bb))
> * add optional speech synthesis limits to VoicePipeline ([#6730](https://github.com/openai/openai-agents-python/issues/6730)) ([68164e6](https://github.com/openai/openai-agents-python/commit/68164e6bad52285508164e369646f37484fdf9ec))
> * identify model and guardrail failures in streamed runs ([#6727](https://github.com/openai/openai-agents-python/issues/6727)) ([28d9e74](https://github.com/openai/openai-agents-python/commit/28d9e749cb4e515aa566e3a273af2805318ab6e6))
> * let integrations inspect and remove trace processors ([#6688](https://github.com/openai/openai-agents-python/issues/6688)) ([f997fdc](https://github.com/openai/openai-agents-python/commit/f997fdc44f9a99b6c41d5b75ea59620100144c58))
> …

### [v1.0.0-alpha.7](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7) — OpenAI Agents SDK v1.0.0-alpha.7 _(pre-release)_
<sub>2026-12-14 · 17d ago</sub>

> **OpenAI Agents SDK for Python v1.0.0-alpha.7**
> Code Mode now works with stored Responses. You can keep selected functions out of code cells and show progress as tool arguments arrive. The experimental Temporal adapter adds specialists, concurrent children and searchable tool catalogs.
> **Upgrading from [alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6)?** A command retry can ask for approval again. The SDK can reject a successful MCP response before your transform runs. If you run the POSIX gateway, check where you installed the SDK.
> [Upgrading](#user-content-upgrading) · [What's new](#user-content-whats-new) · [Install alpha.7](#user-content-install-alpha7) · [Run the tutor](#user-content-run-the-tutor)
> **<a name="user-content-upgrading"></a>Upgrading**
> The package version is `1.0.0a7`. Codex stays at `0.173.0`. Python dependency requirements and existing public parameter defaults are unchanged.
> …

### [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0)
<sub>2026-12-09 · 22d ago</sub>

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
| 2027-01-01 | [fix(deps): bump googleapis/release-please-action from 5.0.0 to 5.0.4 …](https://github.com/openai/openai-agents-python/commit/1f447a8bb80038fcd9e7db494eb5b86b84a4d34b) | dependabot[bot] |
| 2027-01-01 | [fix(deps): bump the codeql group with 2 updates (#7169)](https://github.com/openai/openai-agents-python/commit/b1a448196450e030f3c6563ae7c8fba517c1971b) | dependabot[bot] |
| 2027-01-01 | [fix(deps): bump astral-sh/setup-uv from 10.4.0 to 10.4.2 (#7172)](https://github.com/openai/openai-agents-python/commit/ecf0439a7e1eac135f79602dc237b77cbb64c51b) | dependabot[bot] |
| 2027-01-01 | [fix(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0 (…](https://github.com/openai/openai-agents-python/commit/4ab262d37c332d46cf1cda7a632eeb2a580fdbcd) | dependabot[bot] |
| 2027-01-01 | [docs: preserve reference link spacing and explain Markdown translatio…](https://github.com/openai/openai-agents-python/commit/15df15ea3d3958eee09cf4a2ab16494335f2cde5) | seratch |
| 2027-01-01 | [fix: preserve RunState approval ownership with default model settings…](https://github.com/openai/openai-agents-python/commit/e1cacc183baa0b1204099218d8115c78f8b6ac97) | seratch |
| 2027-01-01 | [fix: preserve literal trailing carriage returns in V4A patches (#7164)](https://github.com/openai/openai-agents-python/commit/d82f5cd98e57201d9fe740558a336faaf12b7a0e) | seratch |
| 2026-12-31 | [fix: prevent sandbox handoffs from overwriting workspace snapshots (#…](https://github.com/openai/openai-agents-python/commit/cbd64444f9a92c7b757eb0dd238295ffb19d6044) | seratch |
| 2026-12-31 | [fix: preserve SQLAlchemy session history when custom decoding fails (…](https://github.com/openai/openai-agents-python/commit/01052a9cb24562db8c5511ffa83262ccf1a963f1) | seratch |
| 2026-12-31 | [fix: check the click target in the computer use example (#7159)](https://github.com/openai/openai-agents-python/commit/3263a0551df33371fcbcd04e69c3c1ef3dedd488) | seratch |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
