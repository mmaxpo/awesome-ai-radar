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
| ⭐ **Stars** | 31.5k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [20](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.29.0](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 200.9 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v0.29.0](https://github.com/openai/openai-agents-python/releases/tag/v0.29.0)
<sub>2026-12-21 · yesterday</sub>

> **[0.29.0](https://github.com/openai/openai-agents-python/compare/v0.28.0...v0.29.0) (2026-12-21)**
> **Features**
> * add an optional A2A Agent executor ([#6670](https://github.com/openai/openai-agents-python/issues/6670)) ([838fd6d](https://github.com/openai/openai-agents-python/commit/838fd6d3b7f1c8b0b27c40284f9a816235376d15))
> * add camera-assisted clothing stock checks to the GPT-Live example ([c671013](https://github.com/openai/openai-agents-python/commit/c671013a51ed61c3ac7610aa0680d46f45ab6ff8))
> * add cooperative cancellation for non-streaming Runner tasks ([#6778](https://github.com/openai/openai-agents-python/issues/6778)) ([efd5a2d](https://github.com/openai/openai-agents-python/commit/efd5a2db80cca05c4f45d4bc4cc2ec17f5d2e536))
> * expose Agents SDK runs through an optional A2A executor ([838fd6d](https://github.com/openai/openai-agents-python/commit/838fd6d3b7f1c8b0b27c40284f9a816235376d15))
> …

### [v0.28.0](https://github.com/openai/openai-agents-python/releases/tag/v0.28.0)
<sub>2026-12-18 · 4d ago</sub>

> **[0.28.0](https://github.com/openai/openai-agents-python/compare/v0.27.0...v0.28.0) (2026-12-18)**
> **Features**
> * add an optional typed A2A client for Python agents ([#6725](https://github.com/openai/openai-agents-python/issues/6725)) ([80deee4](https://github.com/openai/openai-agents-python/commit/80deee41e4bd6c40b640707853f8197756b584bb))
> * add optional speech synthesis limits to VoicePipeline ([#6730](https://github.com/openai/openai-agents-python/issues/6730)) ([68164e6](https://github.com/openai/openai-agents-python/commit/68164e6bad52285508164e369646f37484fdf9ec))
> * identify model and guardrail failures in streamed runs ([#6727](https://github.com/openai/openai-agents-python/issues/6727)) ([28d9e74](https://github.com/openai/openai-agents-python/commit/28d9e749cb4e515aa566e3a273af2805318ab6e6))
> * let integrations inspect and remove trace processors ([#6688](https://github.com/openai/openai-agents-python/issues/6688)) ([f997fdc](https://github.com/openai/openai-agents-python/commit/f997fdc44f9a99b6c41d5b75ea59620100144c58))
> …

### [v1.0.0-alpha.7](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7) — OpenAI Agents SDK v1.0.0-alpha.7 _(pre-release)_
<sub>2026-12-14 · 8d ago</sub>

> **OpenAI Agents SDK for Python v1.0.0-alpha.7**
> Code Mode now works with stored Responses. You can keep selected functions out of code cells and show progress as tool arguments arrive. The experimental Temporal adapter adds specialists, concurrent children and searchable tool catalogs.
> **Upgrading from [alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6)?** A command retry can ask for approval again. The SDK can reject a successful MCP response before your transform runs. If you run the POSIX gateway, check where you installed the SDK.
> [Upgrading](#user-content-upgrading) · [What's new](#user-content-whats-new) · [Install alpha.7](#user-content-install-alpha7) · [Run the tutor](#user-content-run-the-tutor)
> **<a name="user-content-upgrading"></a>Upgrading**
> The package version is `1.0.0a7`. Codex stays at `0.173.0`. Python dependency requirements and existing public parameter defaults are unchanged.
> …

### [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0)
<sub>2026-12-09 · 13d ago</sub>

> **[0.27.0](https://github.com/openai/openai-agents-python/compare/v0.26.2...v0.27.0) (2026-12-09)**
> **Features**
> * **realtime:** include the call ID in tool start and end events ([#6450](https://github.com/openai/openai-agents-python/issues/6450)) ([383b222](https://github.com/openai/openai-agents-python/commit/383b222ceacb76ef3f406bb365658337f66c6aa9))
> * **tracing:** let processors opt in to function tool call IDs ([#6526](https://github.com/openai/openai-agents-python/issues/6526)) ([82a5816](https://github.com/openai/openai-agents-python/commit/82a58166a54666fd5c9db9b0667d82bd40371ef2))
> **Bug Fixes**
> * **ci:** disable persisted checkout credentials in test jobs ([#6328](https://github.com/openai/openai-agents-python/issues/6328)) ([b5ee3d5](https://github.com/openai/openai-agents-python/commit/b5ee3d582f31556b5bd92f26fc2b7aeb20901435))
> …

### [v1.0.0-alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6) — OpenAI Agents SDK v1.0.0-alpha.6 _(pre-release)_
<sub>2026-12-09 · 14d ago</sub>

> Alpha.6 lets you choose a model provider for each agent and sign in locally with ChatGPT. You can keep history on the Responses API or import a text conversation from Classic SQLite. Handoffs can now pass just the conversation's visible messages and trusted runtime guidance.
> **Upgrading**
> > **Breaking change in v1.** Alpha.5 limited each run to 10 model calls by default. Alpha.6 has no default limit (`max_turns=None`). A tool or handoff loop can keep running and adding to your costs. Classic still defaults to 10 calls. #6541
> To keep the alpha.5 limit, pass `max_turns=10` whenever you call `run()` or `stream()` on an agent or session. For example, change `await agent.run(prompt)` to `await agent.run(prompt, max_turns=10)`. Set a finite limit for untrusted prompts.
> Handoffs share the limit. Each model call counts once, even if it requests several tools. The limit excludes native child agents and resets on the next turn. With `max_turns=10`, the SDK raises `MaxTurnsExceeded` with code `max_turns_exceeded` before the 11th call. Check which tools have already run before retrying.
> **Other behavior changes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [fix(deps): update locked Daytona clients to 0.240.0 (#6941)](https://github.com/openai/openai-agents-python/commit/14970b205abd4c1871aa3cee77fc1fe2c87293a9) | dependabot[bot] |
| 2026-12-23 | [fix(deps): bump mcp from 1.30.0 to 2.3.0 (#6940)](https://github.com/openai/openai-agents-python/commit/1cd0500a2e50b9d667f54024d2a600fcfa83d651) | dependabot[bot] |
| 2026-12-23 | [fix: invalidate stale compaction response IDs after session appends (…](https://github.com/openai/openai-agents-python/commit/153909fce7cdf59db564a0480a775adad0daac61) | seratch |
| 2026-12-23 | [fix: recover pending approvals after a resumed Session write fails (#…](https://github.com/openai/openai-agents-python/commit/31c54b0dc8afef5a6a90bcfec355db5f551adbff) | seratch |
| 2026-12-23 | [fix: preserve sandbox snapshots when workspace startup fails (#6969)](https://github.com/openai/openai-agents-python/commit/7a9ba33ad30c11ba9998943144c4f44e22a18c22) | seratch |
| 2026-12-23 | [fix: mark hosted MCP WebSocket send and receive timeouts as replay-un…](https://github.com/openai/openai-agents-python/commit/7d83914c93415ae23097e6e7dcdb582e3055dcff) | seratch |
| 2026-12-23 | [Queue follow-ups and steer an active agent run [2b] (#6777)](https://github.com/openai/openai-agents-python/commit/e74a6f7b38a534690ebb48394ef95dff280f4f73) | markstuart-oai |
| 2026-12-23 | [Show how to resume a scheduled wait on another worker [2c] (#6772)](https://github.com/openai/openai-agents-python/commit/d351ab7810d889a164f8165c4ed264301426651b) | markstuart-oai |
| 2026-12-23 | [Show how to renew reasoning deadlines within a turn limit [2a] (#6773)](https://github.com/openai/openai-agents-python/commit/bbfb9d1693e468cac8b85ee40952a10f972fbef5) | markstuart-oai |
| 2026-12-23 | [Support native persistent reasoning and resumable deadline checkpoint…](https://github.com/openai/openai-agents-python/commit/327449695e32d2f53447cd8795a6614aa58fba89) | markstuart-oai |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
