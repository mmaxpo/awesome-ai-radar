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
| 🐞 **Open issues + PRs** | [39](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.26.2](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 152.3 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v1.0.0-alpha.5](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5) — OpenAI Agents SDK v1.0.0-alpha.5 _(pre-release)_
<sub>2026-12-07 · today</sub>

> **OpenAI Agents SDK v1.0.0-alpha.5**
> Sandbox commands and command hooks can now read variables such as `DOCKER_HOST` from the executor. Set `inherit_env="all"` on `Sandbox` when you create or restore a session. The default, `"core"`, still limits which variables commands inherit.
> Use `"all"` only if commands the model runs may read the executor's tool credentials. The SDK excludes reserved SDK and runtime variables. Stdio MCP servers use separate environment settings.
> **Highlights**
> - Pass a Pydantic model as `output_type` to validate the answer and read the typed value from `result.final_output`. Use `result.output_text` for the original text.
> - Hand off a conversation to a named agent or register native subagent roles. Use `usage.turn_with_subagents` to include native subagent tokens in the turn total.
> …

### [v1.0.0-alpha.4](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — OpenAI Agents SDK v1.0.0-alpha.4 _(pre-release)_
<sub>2026-12-04 · 4d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.4**
> Custom instructions now replace the Codex base prompt when supplied to `Agent`. When you omit instructions, the default prompt stays in place. Set `instructions_mode="codex"` to append your instructions to the base prompt as in alpha.3.
> **Highlights**
> - Validate final answers against JSON Schema before returning them to callers.
> - Apply tool policies and defer individual function definitions. Let Codex recover from invalid arguments in the same turn for decorated functions without approval or an input transform.
> - Connect MCP servers, including stdio servers running in sandboxes. Call another agent as a tool.
> …

### [v1.0.0-alpha.3](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3) — OpenAI Agents SDK v1.0.0-alpha.3 _(pre-release)_
<sub>2026-12-02 · 6d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.3**
> Build agents in Python with the Codex harness. This release runs the same agent loop as the Codex CLI inside your Python process. Your application supplies tools, access checks, approvals, and storage.
> **What's changed**
> - `from openai_agents import Agent, Runner` now selects Codex. The wheel includes the compiled engine.
> - Existing Python workflows can use `openai_agents.classic`, including Voice and Python model adapters. Use `openai_agents.realtime` for speech-to-speech applications.
> - Codex agents can react to tool results, compact long conversations, and resume saved checkpoints on another worker.
> …

### [v0.26.2](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2)
<sub>2026-12-01 · 6d ago</sub>

> **Special thanks**
> Thanks to **Luca Franco** for disclosing the risk of running a previously rejected tool call after a change to the tool's approval default. [Original report](https://github.com/openai/openai-agents-python/issues/6072) · [Python fix](https://github.com/openai/openai-agents-python/pull/6293)
> **[0.26.2](https://github.com/openai/openai-agents-python/compare/v0.26.1...v0.26.2) (2026-12-01)**
> **Bug Fixes**
> * clean the session window when a compaction wrapper's store applies the limit ([81d25ba](https://github.com/openai/openai-agents-python/commit/81d25ba6af32509ce021caac8f1e73d6444e6ca6))
> * **deps:** bump actions/create-github-app-token from 3.3.0 to 3.4.0 ([#6301](https://github.com/openai/openai-agents-python/issues/6301)) ([229d04d](https://github.com/openai/openai-agents-python/commit/229d04d6cf158dc134690d024a5e2bf7cbd81e29))
> …

### [v0.26.1](https://github.com/openai/openai-agents-python/releases/tag/v0.26.1)
<sub>2026-11-30 · 7d ago</sub>

> **[0.26.1](https://github.com/openai/openai-agents-python/compare/v0.26.0...v0.26.1) (2026-11-30)**
> **Bug Fixes**
> * **deps:** update httpx2 requirement from &gt;=2.16.0 to &gt;=2.16.2 in /examples/realtime/twilio ([#6196](https://github.com/openai/openai-agents-python/issues/6196)) ([cd68216](https://github.com/openai/openai-agents-python/commit/cd68216a09844ba37fc5e0bcaf56a07121ae251c))
> * **deps:** update httpx2 requirement from &gt;=2.16.0 to &gt;=2.16.2 in /examples/realtime/twilio_sip ([#6198](https://github.com/openai/openai-agents-python/issues/6198)) ([0d10b5d](https://github.com/openai/openai-agents-python/commit/0d10b5d5a619103b0c2256c596816b74dbdd1aa4))
> * **deps:** update httpx2 requirement in /examples/realtime/twilio ([cd68216](https://github.com/openai/openai-agents-python/commit/cd68216a09844ba37fc5e0bcaf56a07121ae251c))
> * **deps:** update httpx2 requirement in /examples/realtime/twilio_sip ([0d10b5d](https://github.com/openai/openai-agents-python/commit/0d10b5d5a619103b0c2256c596816b74dbdd1aa4))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [Explain why buffering can fail when streamed tool calls lack an index…](https://github.com/openai/openai-agents-python/commit/231061fb48c22331e435432f25b2b63a3feb4ec5) | markstuart-oai |
| 2026-12-08 | [Explain how a handoff filter can prevent a saved run from resuming (#…](https://github.com/openai/openai-agents-python/commit/2a7678af466b8e67f84b108fa6637e4423795a97) | markstuart-oai |
| 2026-12-08 | [fix(deps-dev): bump mkdocs-static-i18n from 1.3.0 to 1.3.1 (#6553)](https://github.com/openai/openai-agents-python/commit/aebf9960d21ec4097b8f45d540c2d73fb744904f) | dependabot[bot] |
| 2026-12-08 | [fix(deps-dev): bump fastapi from 0.162.2 to 0.162.5 (#6552)](https://github.com/openai/openai-agents-python/commit/38e4012f5a0ae5539d1b5357eacc3bf0e8d92f01) | dependabot[bot] |
| 2026-12-08 | [fix(deps-dev): bump aiosqlite from 0.21.0 to 0.22.1 (#6551)](https://github.com/openai/openai-agents-python/commit/5c0bcd39da9d1c19d92a24896fd93444b247818f) | dependabot[bot] |
| 2026-12-08 | [fix(deps): update httpx2 requirement from >=2.16.2 to >=2.17.0 in /ex…](https://github.com/openai/openai-agents-python/commit/44b1a400e71a7ad380f6f167d7eef99624aa097b) | dependabot[bot] |
| 2026-12-08 | [fix(deps): update openai requirement from <4,>=3.58.0 to >=3.61.0,<4 …](https://github.com/openai/openai-agents-python/commit/97a70970fb781a9df1ecb4795b29fcecdc787c8c) | dependabot[bot] |
| 2026-12-08 | [fix(deps): update fastapi requirement from >=0.163.1 to >=0.165.0 in …](https://github.com/openai/openai-agents-python/commit/41e76b13b96c62101dab381d9590df2941747afe) | dependabot[bot] |
| 2026-12-08 | [fix(deps): update httpx2 requirement from >=2.16.2 to >=2.17.0 in /ex…](https://github.com/openai/openai-agents-python/commit/64c4e96f0acba7e6e6b1166f95bbfbfadfce863b) | dependabot[bot] |
| 2026-12-08 | [Clarify why session compaction can skip a restored approval (#6534)](https://github.com/openai/openai-agents-python/commit/7b4b05ebfe98350ddcca5cc4d095d12eefea28d2) | markstuart-oai |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
