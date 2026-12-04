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
| 🐞 **Open issues + PRs** | [46](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.26.2](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 144.4 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v1.0.0-alpha.4](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — OpenAI Agents SDK v1.0.0-alpha.4 _(pre-release)_
<sub>2026-12-04 · today</sub>

> **OpenAI Agents SDK v1.0.0-alpha.4**
> Custom instructions now replace the Codex base prompt when supplied to `Agent`. When you omit instructions, the default prompt stays in place. Set `instructions_mode="codex"` to append your instructions to the base prompt as in alpha.3.
> **Highlights**
> - Validate final answers against JSON Schema before returning them to callers.
> - Apply tool policies and defer individual function definitions. Let Codex recover from invalid arguments in the same turn for decorated functions without approval or an input transform.
> - Connect MCP servers, including stdio servers running in sandboxes. Call another agent as a tool.
> …

### [v1.0.0-alpha.3](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3) — OpenAI Agents SDK v1.0.0-alpha.3 _(pre-release)_
<sub>2026-12-02 · yesterday</sub>

> **OpenAI Agents SDK v1.0.0-alpha.3**
> Build agents in Python with the Codex harness. This release runs the same agent loop as the Codex CLI inside your Python process. Your application supplies tools, access checks, approvals, and storage.
> **What's changed**
> - `from openai_agents import Agent, Runner` now selects Codex. The wheel includes the compiled engine.
> - Existing Python workflows can use `openai_agents.classic`, including Voice and Python model adapters. Use `openai_agents.realtime` for speech-to-speech applications.
> - Codex agents can react to tool results, compact long conversations, and resume saved checkpoints on another worker.
> …

### [v0.26.2](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2)
<sub>2026-12-01 · 2d ago</sub>

> **Special thanks**
> Thanks to **Luca Franco** for disclosing the risk of running a previously rejected tool call after a change to the tool's approval default. [Original report](https://github.com/openai/openai-agents-python/issues/6072) · [Python fix](https://github.com/openai/openai-agents-python/pull/6293)
> **[0.26.2](https://github.com/openai/openai-agents-python/compare/v0.26.1...v0.26.2) (2026-12-01)**
> **Bug Fixes**
> * clean the session window when a compaction wrapper's store applies the limit ([81d25ba](https://github.com/openai/openai-agents-python/commit/81d25ba6af32509ce021caac8f1e73d6444e6ca6))
> * **deps:** bump actions/create-github-app-token from 3.3.0 to 3.4.0 ([#6301](https://github.com/openai/openai-agents-python/issues/6301)) ([229d04d](https://github.com/openai/openai-agents-python/commit/229d04d6cf158dc134690d024a5e2bf7cbd81e29))
> …

### [v0.26.1](https://github.com/openai/openai-agents-python/releases/tag/v0.26.1)
<sub>2026-11-30 · 3d ago</sub>

> **[0.26.1](https://github.com/openai/openai-agents-python/compare/v0.26.0...v0.26.1) (2026-11-30)**
> **Bug Fixes**
> * **deps:** update httpx2 requirement from &gt;=2.16.0 to &gt;=2.16.2 in /examples/realtime/twilio ([#6196](https://github.com/openai/openai-agents-python/issues/6196)) ([cd68216](https://github.com/openai/openai-agents-python/commit/cd68216a09844ba37fc5e0bcaf56a07121ae251c))
> * **deps:** update httpx2 requirement from &gt;=2.16.0 to &gt;=2.16.2 in /examples/realtime/twilio_sip ([#6198](https://github.com/openai/openai-agents-python/issues/6198)) ([0d10b5d](https://github.com/openai/openai-agents-python/commit/0d10b5d5a619103b0c2256c596816b74dbdd1aa4))
> * **deps:** update httpx2 requirement in /examples/realtime/twilio ([cd68216](https://github.com/openai/openai-agents-python/commit/cd68216a09844ba37fc5e0bcaf56a07121ae251c))
> * **deps:** update httpx2 requirement in /examples/realtime/twilio_sip ([0d10b5d](https://github.com/openai/openai-agents-python/commit/0d10b5d5a619103b0c2256c596816b74dbdd1aa4))
> …

### [v0.26.0](https://github.com/openai/openai-agents-python/releases/tag/v0.26.0)
<sub>2026-11-24 · 10d ago</sub>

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
| 2026-12-04 | [docs: restore the Apache Airflow section in three translations (#6405)](https://github.com/openai/openai-agents-python/commit/050b5b2a93da8cd3f320cc9c9fc6fc2eceae42a0) | markstuart-oai |
| 2026-12-04 | [docs(mcp): explain credentials across agent handoffs (#6403)](https://github.com/openai/openai-agents-python/commit/ed34a51e2e57b80efa90161a9b7446a7de4919ac) | markstuart-oai |
| 2026-12-04 | [docs(mcp): explain when a retry can repeat a tool action (#6404)](https://github.com/openai/openai-agents-python/commit/64a782fc1a22f5426959a085c0ed48d650208e42) | markstuart-oai |
| 2026-12-03 | [fix(mcp): skip reconnecting a server when its cleanup fails (#6397)](https://github.com/openai/openai-agents-python/commit/2c98a7a756b555cda601c986c1f00905b140f053) | markstuart-oai |
| 2026-12-03 | [fix: escape terminal control characters in run error details (#6395)](https://github.com/openai/openai-agents-python/commit/fb6c641974f5bc9090ba71b99a794a17012a1163) | markstuart-oai |
| 2026-12-03 | [fix(mcp): keep HTTP sessions usable after same-origin redirects (#6396)](https://github.com/openai/openai-agents-python/commit/be61950b1fab7b153d396f78f117904de9bcfe90) | markstuart-oai |
| 2026-12-02 | [fix(sandbox): enforce ZIP member limits while reading the directory i…](https://github.com/openai/openai-agents-python/commit/e272023f0953a9adb63085f1dde6c3d62eb966de) | markstuart-oai |
| 2026-12-02 | [fix(sandbox): clean up the original Docker container and volumes (#6338)](https://github.com/openai/openai-agents-python/commit/b99ff4e6e9170fbfe838c99c8b2ab9e84ee69f1d) | markstuart-oai |
| 2026-12-02 | [fix(sandbox): keep workspace symlinks working during snapshot restore…](https://github.com/openai/openai-agents-python/commit/83e8a87550be52649b5b024e29ae83c4687cb846) | markstuart-oai |
| 2026-12-02 | [fix(sandbox): limit skill availability reads on E2B and Vercel (#6378)](https://github.com/openai/openai-agents-python/commit/9519a3d732502c55d09ae1fc4ae6b20ea7061826) | markstuart-oai |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
