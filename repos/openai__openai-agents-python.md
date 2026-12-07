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
| ⭐ **Stars** | 31.1k |
| 🍴 **Forks** | 5.2k |
| 🐞 **Open issues + PRs** | [35](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.26.2](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 150.4 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v1.0.0-alpha.4](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — OpenAI Agents SDK v1.0.0-alpha.4 _(pre-release)_
<sub>2026-12-04 · 3d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.4**
> Custom instructions now replace the Codex base prompt when supplied to `Agent`. When you omit instructions, the default prompt stays in place. Set `instructions_mode="codex"` to append your instructions to the base prompt as in alpha.3.
> **Highlights**
> - Validate final answers against JSON Schema before returning them to callers.
> - Apply tool policies and defer individual function definitions. Let Codex recover from invalid arguments in the same turn for decorated functions without approval or an input transform.
> - Connect MCP servers, including stdio servers running in sandboxes. Call another agent as a tool.
> …

### [v1.0.0-alpha.3](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3) — OpenAI Agents SDK v1.0.0-alpha.3 _(pre-release)_
<sub>2026-12-02 · 5d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.3**
> Build agents in Python with the Codex harness. This release runs the same agent loop as the Codex CLI inside your Python process. Your application supplies tools, access checks, approvals, and storage.
> **What's changed**
> - `from openai_agents import Agent, Runner` now selects Codex. The wheel includes the compiled engine.
> - Existing Python workflows can use `openai_agents.classic`, including Voice and Python model adapters. Use `openai_agents.realtime` for speech-to-speech applications.
> - Codex agents can react to tool results, compact long conversations, and resume saved checkpoints on another worker.
> …

### [v0.26.2](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2)
<sub>2026-12-01 · 5d ago</sub>

> **Special thanks**
> Thanks to **Luca Franco** for disclosing the risk of running a previously rejected tool call after a change to the tool's approval default. [Original report](https://github.com/openai/openai-agents-python/issues/6072) · [Python fix](https://github.com/openai/openai-agents-python/pull/6293)
> **[0.26.2](https://github.com/openai/openai-agents-python/compare/v0.26.1...v0.26.2) (2026-12-01)**
> **Bug Fixes**
> * clean the session window when a compaction wrapper's store applies the limit ([81d25ba](https://github.com/openai/openai-agents-python/commit/81d25ba6af32509ce021caac8f1e73d6444e6ca6))
> * **deps:** bump actions/create-github-app-token from 3.3.0 to 3.4.0 ([#6301](https://github.com/openai/openai-agents-python/issues/6301)) ([229d04d](https://github.com/openai/openai-agents-python/commit/229d04d6cf158dc134690d024a5e2bf7cbd81e29))
> …

### [v0.26.1](https://github.com/openai/openai-agents-python/releases/tag/v0.26.1)
<sub>2026-11-30 · 6d ago</sub>

> **[0.26.1](https://github.com/openai/openai-agents-python/compare/v0.26.0...v0.26.1) (2026-11-30)**
> **Bug Fixes**
> * **deps:** update httpx2 requirement from &gt;=2.16.0 to &gt;=2.16.2 in /examples/realtime/twilio ([#6196](https://github.com/openai/openai-agents-python/issues/6196)) ([cd68216](https://github.com/openai/openai-agents-python/commit/cd68216a09844ba37fc5e0bcaf56a07121ae251c))
> * **deps:** update httpx2 requirement from &gt;=2.16.0 to &gt;=2.16.2 in /examples/realtime/twilio_sip ([#6198](https://github.com/openai/openai-agents-python/issues/6198)) ([0d10b5d](https://github.com/openai/openai-agents-python/commit/0d10b5d5a619103b0c2256c596816b74dbdd1aa4))
> * **deps:** update httpx2 requirement in /examples/realtime/twilio ([cd68216](https://github.com/openai/openai-agents-python/commit/cd68216a09844ba37fc5e0bcaf56a07121ae251c))
> * **deps:** update httpx2 requirement in /examples/realtime/twilio_sip ([0d10b5d](https://github.com/openai/openai-agents-python/commit/0d10b5d5a619103b0c2256c596816b74dbdd1aa4))
> …

### [v0.26.0](https://github.com/openai/openai-agents-python/releases/tag/v0.26.0)
<sub>2026-11-24 · 13d ago</sub>

> **[0.26.0](https://github.com/openai/openai-agents-python/compare/v0.25.0...v0.26.0) (2026-11-24)**
> **Features**
> * Upgrade the GPT-Live demo to 1.1 ([6c4e4a2](https://github.com/openai/openai-agents-python/commit/6c4e4a29cd08eef454db6980d74da6afc8939d24))
> **Bug Fixes**
> * allow SDK 0.25 in the external provider example ([#6068](https://github.com/openai/openai-agents-python/issues/6068)) ([9b17858](https://github.com/openai/openai-agents-python/commit/9b17858afb5b45f48bbf695cc7c8f34778425156))
> * apply the Docker removal CPU limit to path inspection ([14d13f4](https://github.com/openai/openai-agents-python/commit/14d13f468b0da7e6b721379200bd150cea60add1))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [docs: keep complete turns when limiting session history (#6490)](https://github.com/openai/openai-agents-python/commit/7c8a356e462b141acbf0a1e65804a4dc88188d0b) | markstuart-oai |
| 2026-12-07 | [docs: explain how reused call IDs can hide tool results (#6489)](https://github.com/openai/openai-agents-python/commit/3b7e9cafa09f5b9205caf82537ea628dd2889a04) | markstuart-oai |
| 2026-12-07 | [docs: explain event loop errors in repeated agent runs (#6454)](https://github.com/openai/openai-agents-python/commit/371223fb20d28be551dfeb3add3f49ebd1714f91) | markstuart-oai |
| 2026-12-07 | [docs: flag the January shutdown of VoicePipeline's default speech mod…](https://github.com/openai/openai-agents-python/commit/c587e0c6911a2d62dff844a740c1ca32ead82ae2) | markstuart-oai |
| 2026-12-07 | [fix: close sequential MCP connections in reverse order after a retry …](https://github.com/openai/openai-agents-python/commit/28eba92364400c7b58f4b789ee463c047dbdcb42) | markstuart-oai |
| 2026-12-07 | [fix: keep one pending approval per child call after a partial rejecti…](https://github.com/openai/openai-agents-python/commit/8432d392c3053ed91a7472b732a9bd03c25eb357) | markstuart-oai |
| 2026-12-06 | [fix: skip empty AnyLLM reasoning blocks (#6482)](https://github.com/openai/openai-agents-python/commit/892d4ae5a57f785f18c8ada1bfd930bdc0387a29) | markstuart-oai |
| 2026-12-06 | [Avoid quadratic searches when saving function tool batches to session…](https://github.com/openai/openai-agents-python/commit/a63c6112882b1c6d9bee9a74b057208d6dd10d92) | markstuart-oai |
| 2026-12-06 | [docs(mcp): explain when to refresh tools after reconnecting (#6471)](https://github.com/openai/openai-agents-python/commit/b5814b418b6fbd806b68ee9dd1e1c966b949bebf) | markstuart-oai |
| 2026-12-05 | [fix(sessions): skip JSON null rows when popping SQLite history (#6449)](https://github.com/openai/openai-agents-python/commit/f5b9a6e8a1efd5d8fe8f3407ac1bce84775ae158) | markstuart-oai |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
