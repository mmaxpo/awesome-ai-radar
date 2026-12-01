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
| ⭐ **Stars** | 31.0k |
| 🍴 **Forks** | 5.2k |
| 🐞 **Open issues + PRs** | [44](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.26.2](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 136.8 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v0.26.2](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2)
<sub>2026-12-01 · today</sub>

> **Special thanks**
> Thanks to **Luca Franco** for disclosing the risk of running a previously rejected tool call after a change to the tool's approval default. [Original report](https://github.com/openai/openai-agents-python/issues/6072) · [Python fix](https://github.com/openai/openai-agents-python/pull/6293)
> **[0.26.2](https://github.com/openai/openai-agents-python/compare/v0.26.1...v0.26.2) (2026-12-01)**
> **Bug Fixes**
> * clean the session window when a compaction wrapper's store applies the limit ([81d25ba](https://github.com/openai/openai-agents-python/commit/81d25ba6af32509ce021caac8f1e73d6444e6ca6))
> * **deps:** bump actions/create-github-app-token from 3.3.0 to 3.4.0 ([#6301](https://github.com/openai/openai-agents-python/issues/6301)) ([229d04d](https://github.com/openai/openai-agents-python/commit/229d04d6cf158dc134690d024a5e2bf7cbd81e29))
> …

### [v0.26.1](https://github.com/openai/openai-agents-python/releases/tag/v0.26.1)
<sub>2026-11-30 · yesterday</sub>

> **[0.26.1](https://github.com/openai/openai-agents-python/compare/v0.26.0...v0.26.1) (2026-11-30)**
> **Bug Fixes**
> * **deps:** update httpx2 requirement from &gt;=2.16.0 to &gt;=2.16.2 in /examples/realtime/twilio ([#6196](https://github.com/openai/openai-agents-python/issues/6196)) ([cd68216](https://github.com/openai/openai-agents-python/commit/cd68216a09844ba37fc5e0bcaf56a07121ae251c))
> * **deps:** update httpx2 requirement from &gt;=2.16.0 to &gt;=2.16.2 in /examples/realtime/twilio_sip ([#6198](https://github.com/openai/openai-agents-python/issues/6198)) ([0d10b5d](https://github.com/openai/openai-agents-python/commit/0d10b5d5a619103b0c2256c596816b74dbdd1aa4))
> * **deps:** update httpx2 requirement in /examples/realtime/twilio ([cd68216](https://github.com/openai/openai-agents-python/commit/cd68216a09844ba37fc5e0bcaf56a07121ae251c))
> * **deps:** update httpx2 requirement in /examples/realtime/twilio_sip ([0d10b5d](https://github.com/openai/openai-agents-python/commit/0d10b5d5a619103b0c2256c596816b74dbdd1aa4))
> …

### [v0.26.0](https://github.com/openai/openai-agents-python/releases/tag/v0.26.0)
<sub>2026-11-24 · 7d ago</sub>

> **[0.26.0](https://github.com/openai/openai-agents-python/compare/v0.25.0...v0.26.0) (2026-11-24)**
> **Features**
> * Upgrade the GPT-Live demo to 1.1 ([6c4e4a2](https://github.com/openai/openai-agents-python/commit/6c4e4a29cd08eef454db6980d74da6afc8939d24))
> **Bug Fixes**
> * allow SDK 0.25 in the external provider example ([#6068](https://github.com/openai/openai-agents-python/issues/6068)) ([9b17858](https://github.com/openai/openai-agents-python/commit/9b17858afb5b45f48bbf695cc7c8f34778425156))
> * apply the Docker removal CPU limit to path inspection ([14d13f4](https://github.com/openai/openai-agents-python/commit/14d13f468b0da7e6b721379200bd150cea60add1))
> …

### [v1.0.0-alpha.2](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.2) — Agents SDK v1.0.0-alpha.2 _(pre-release)_
<sub>2026-11-23 · 8d ago</sub>

> **Agents SDK v1.0.0-alpha.2**
> **Highlights**
> - Resume conversations and pending approvals across workers with Responses or Codex.
> - Recover supported native Codex command and edit approvals.
> - Configure tool execution hooks and filter available function tools.
> - Opt into Runner text redaction and detailed operation tracing with either provider.
> …

### [v1.0.0-alpha.1](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.1) — Agents SDK v1.0.0-alpha.1 _(pre-release)_
<sub>2026-11-20 · 11d ago</sub>

> **Agents SDK v1.0.0-alpha.1**
> This first preview from `feat/simple-codex` adds Codex as an opt-in model provider for the Python Agents SDK. The prebuilt `openai-agents` wheels (version `1.0.0a1`) are available exclusively through GitHub Releases.
> **Highlights**
> - **Choose Codex per run.** Import `CodexProvider` from `agents.models.codex` and create `provider = CodexProvider()`. Pass `RunConfig(model_provider=provider)` to the Runner. Codex uses your saved login. For API key authentication, use `CodexProvider(api_key=...)`. The provider selects the model for agents that use a model name or the default model. [Run the same agent with either provider](https://github.com/openai/openai-agents-python/blob/87e8f533c3b457fe632a5eb38ac42590d7f4d9fc/docs/models/codex.md#run-one-agent-with-either-provider)
> - **Reuse Codex Core inside Python.** The wheel embeds unmodified Codex Core `rust-v0.166.0` through PyO3. Direct calls to Core eliminate `codex app-server` startup and JSON-RPC. Reuse the provider to share one `ThreadManager` across calls. Each call gets a fresh thread. Use an SDK session for history and close the provider with `await provider.aclose()` when you finish. [Thread lifetime and history](https://github.com/openai/openai-agents-python/blob/87e8f533c3b457fe632a5eb38ac42590d7f4d9fc/docs/models/codex.md#streaming-history-and-cancellation) · [Codex source](https://github.com/openai/codex/commit/6ff1e1ca3b30fc8b914720681fcf5fe62e95f856)
> - **Use SDK tools and approvals.** Stream text, hand off to a specialist, pause for approval before a Python tool runs, and validate typed output. Native commands follow Codex's sandbox and approval settings. A native approval prompt ends the model call. [Execution and approvals](https://github.com/openai/openai-agents-python/blob/87e8f533c3b457fe632a5eb38ac42590d7f4d9fc/docs/models/codex.md#configure-execution) · [Supported tools and model settings](https://github.com/openai/openai-agents-python/blob/87e8f533c3b457fe632a5eb38ac42590d7f4d9fc/docs/models/codex.md#supported-features-and-limits)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Document what session history can miss after cancellation (#6313)](https://github.com/openai/openai-agents-python/commit/e173ca1bf6793494c795f57141e130967ec0d568) | markstuart-oai |
| 2026-12-01 | [release: 0.26.2 (#6289)](https://github.com/openai/openai-agents-python/commit/24c238d28c9910d78d6166a91ddb3cc3c3b2efd0) | openai-sdks[bot] |
| 2026-12-01 | [docs: use GPT-6.2 Sol in SDK examples (#6294)](https://github.com/openai/openai-agents-python/commit/42bd91101b15b22548bd8bd892f8d96850fff524) | kwhinnery-openai |
| 2026-12-01 | [fix(deps): bump pypa/gh-action-pypi-publish from 1.14.2 to 1.14.3 (#6…](https://github.com/openai/openai-agents-python/commit/923d35eca0b9a52f3c9dc824070d0e608e4167cc) | dependabot[bot] |
| 2026-12-01 | [fix(deps): update openai requirement from <4,>=3.52.0 to >=3.58.0,<4 …](https://github.com/openai/openai-agents-python/commit/47d03529ca0a1a37cece47022e50b73029c0ca26) | dependabot[bot] |
| 2026-12-01 | [fix(deps): bump actions/upload-artifact from 7.0.1 to 7.0.2 (#6302)](https://github.com/openai/openai-agents-python/commit/1d230d1518ed5b1bd71ca676dcc7faf99f79e8d5) | dependabot[bot] |
| 2026-12-01 | [Show how to save repeated messages in a session input callback (#6307)](https://github.com/openai/openai-agents-python/commit/8f69da84ec37b7777a445468fe8da8bd2c0df5d7) | markstuart-oai |
| 2026-12-01 | [fix(deps): bump actions/create-github-app-token from 3.3.0 to 3.4.0 (…](https://github.com/openai/openai-agents-python/commit/229d04d6cf158dc134690d024a5e2bf7cbd81e29) | dependabot[bot] |
| 2026-12-01 | [fix(deps): bump astral-sh/setup-uv from 10.3.2 to 10.4.0 (#6300)](https://github.com/openai/openai-agents-python/commit/65c19e721a5732146366c1d78a9ccc4b192438ed) | dependabot[bot] |
| 2026-12-01 | [fix(deps): bump the codeql group with 2 updates (#6299)](https://github.com/openai/openai-agents-python/commit/f93ce987adf8c09495d0bc8a47cd4454a8715f1a) | dependabot[bot] |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
