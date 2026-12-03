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
| 🐞 **Open issues + PRs** | [47](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.26.2](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 145.7 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v1.0.0-alpha.3](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3) — OpenAI Agents SDK v1.0.0-alpha.3 _(pre-release)_
<sub>2026-12-02 · today</sub>

> **OpenAI Agents SDK v1.0.0-alpha.3**
> Build agents in Python with the Codex harness. This release runs the same agent loop as the Codex CLI inside your Python process. Your application supplies tools, access checks, approvals, and storage.
> **What's changed**
> - `from openai_agents import Agent, Runner` now selects Codex. The wheel includes the compiled engine.
> - Existing Python workflows can use `openai_agents.classic`, including Voice and Python model adapters. Use `openai_agents.realtime` for speech-to-speech applications.
> - Codex agents can react to tool results, compact long conversations, and resume saved checkpoints on another worker.
> …

### [v0.26.2](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2)
<sub>2026-12-01 · yesterday</sub>

> **Special thanks**
> Thanks to **Luca Franco** for disclosing the risk of running a previously rejected tool call after a change to the tool's approval default. [Original report](https://github.com/openai/openai-agents-python/issues/6072) · [Python fix](https://github.com/openai/openai-agents-python/pull/6293)
> **[0.26.2](https://github.com/openai/openai-agents-python/compare/v0.26.1...v0.26.2) (2026-12-01)**
> **Bug Fixes**
> * clean the session window when a compaction wrapper's store applies the limit ([81d25ba](https://github.com/openai/openai-agents-python/commit/81d25ba6af32509ce021caac8f1e73d6444e6ca6))
> * **deps:** bump actions/create-github-app-token from 3.3.0 to 3.4.0 ([#6301](https://github.com/openai/openai-agents-python/issues/6301)) ([229d04d](https://github.com/openai/openai-agents-python/commit/229d04d6cf158dc134690d024a5e2bf7cbd81e29))
> …

### [v0.26.1](https://github.com/openai/openai-agents-python/releases/tag/v0.26.1)
<sub>2026-11-30 · 2d ago</sub>

> **[0.26.1](https://github.com/openai/openai-agents-python/compare/v0.26.0...v0.26.1) (2026-11-30)**
> **Bug Fixes**
> * **deps:** update httpx2 requirement from &gt;=2.16.0 to &gt;=2.16.2 in /examples/realtime/twilio ([#6196](https://github.com/openai/openai-agents-python/issues/6196)) ([cd68216](https://github.com/openai/openai-agents-python/commit/cd68216a09844ba37fc5e0bcaf56a07121ae251c))
> * **deps:** update httpx2 requirement from &gt;=2.16.0 to &gt;=2.16.2 in /examples/realtime/twilio_sip ([#6198](https://github.com/openai/openai-agents-python/issues/6198)) ([0d10b5d](https://github.com/openai/openai-agents-python/commit/0d10b5d5a619103b0c2256c596816b74dbdd1aa4))
> * **deps:** update httpx2 requirement in /examples/realtime/twilio ([cd68216](https://github.com/openai/openai-agents-python/commit/cd68216a09844ba37fc5e0bcaf56a07121ae251c))
> * **deps:** update httpx2 requirement in /examples/realtime/twilio_sip ([0d10b5d](https://github.com/openai/openai-agents-python/commit/0d10b5d5a619103b0c2256c596816b74dbdd1aa4))
> …

### [v0.26.0](https://github.com/openai/openai-agents-python/releases/tag/v0.26.0)
<sub>2026-11-24 · 9d ago</sub>

> **[0.26.0](https://github.com/openai/openai-agents-python/compare/v0.25.0...v0.26.0) (2026-11-24)**
> **Features**
> * Upgrade the GPT-Live demo to 1.1 ([6c4e4a2](https://github.com/openai/openai-agents-python/commit/6c4e4a29cd08eef454db6980d74da6afc8939d24))
> **Bug Fixes**
> * allow SDK 0.25 in the external provider example ([#6068](https://github.com/openai/openai-agents-python/issues/6068)) ([9b17858](https://github.com/openai/openai-agents-python/commit/9b17858afb5b45f48bbf695cc7c8f34778425156))
> * apply the Docker removal CPU limit to path inspection ([14d13f4](https://github.com/openai/openai-agents-python/commit/14d13f468b0da7e6b721379200bd150cea60add1))
> …

### [v1.0.0-alpha.2](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.2) — Agents SDK v1.0.0-alpha.2 _(pre-release)_
<sub>2026-11-23 · 9d ago</sub>

> **Agents SDK v1.0.0-alpha.2**
> **Highlights**
> - Resume conversations and pending approvals across workers with Responses or Codex.
> - Recover supported native Codex command and edit approvals.
> - Configure tool execution hooks and filter available function tools.
> - Opt into Runner text redaction and detailed operation tracing with either provider.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [fix(sandbox): enforce ZIP member limits while reading the directory i…](https://github.com/openai/openai-agents-python/commit/e272023f0953a9adb63085f1dde6c3d62eb966de) | markstuart-oai |
| 2026-12-02 | [fix(sandbox): clean up the original Docker container and volumes (#6338)](https://github.com/openai/openai-agents-python/commit/b99ff4e6e9170fbfe838c99c8b2ab9e84ee69f1d) | markstuart-oai |
| 2026-12-02 | [fix(sandbox): keep workspace symlinks working during snapshot restore…](https://github.com/openai/openai-agents-python/commit/83e8a87550be52649b5b024e29ae83c4687cb846) | markstuart-oai |
| 2026-12-02 | [fix(sandbox): limit skill availability reads on E2B and Vercel (#6378)](https://github.com/openai/openai-agents-python/commit/9519a3d732502c55d09ae1fc4ae6b20ea7061826) | markstuart-oai |
| 2026-12-02 | [fix(sandbox): wait for Docker named-pipe uploads to finish (#6377)](https://github.com/openai/openai-agents-python/commit/f7603124ff4e4d4f1628265082131293946df7ec) | markstuart-oai |
| 2026-12-02 | [fix(mcp): omit transport exception details from initialization warnin…](https://github.com/openai/openai-agents-python/commit/6ee61f9afa66b4e2f40ad0bbd7e0022ebb74ff71) | markstuart-oai |
| 2026-12-02 | [docs(realtime): explain what happens to running tools after an interr…](https://github.com/openai/openai-agents-python/commit/8260cac4ae57f3be3813f94a6000471f89054b88) | markstuart-oai |
| 2026-12-02 | [fix(sandbox): restore checksum-verified GCSFuse setup (#6345)](https://github.com/openai/openai-agents-python/commit/7d4a0445f8141bca867299f5857d14a62e5e7db6) | markstuart-oai |
| 2026-12-02 | [revert(sandbox): restore the 0.26.2 skill file check (#6349)](https://github.com/openai/openai-agents-python/commit/8e162e29e1ff2fb08c3079aff5ef5f08e4003e80) | markstuart-oai |
| 2026-12-02 | [fix(memory): preserve readable encrypted history on SQLite pop (#6350)](https://github.com/openai/openai-agents-python/commit/d5a7db6e8aa9d8850c646633fcfaba17a102e5f8) | markstuart-oai |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
