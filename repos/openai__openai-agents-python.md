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
| 🐞 **Open issues + PRs** | [29](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.28.0](https://github.com/openai/openai-agents-python/releases/tag/v0.28.0) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 179.9 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v0.28.0](https://github.com/openai/openai-agents-python/releases/tag/v0.28.0)
<sub>2026-12-18 · 2d ago</sub>

> **[0.28.0](https://github.com/openai/openai-agents-python/compare/v0.27.0...v0.28.0) (2026-12-18)**
> **Features**
> * add an optional typed A2A client for Python agents ([#6725](https://github.com/openai/openai-agents-python/issues/6725)) ([80deee4](https://github.com/openai/openai-agents-python/commit/80deee41e4bd6c40b640707853f8197756b584bb))
> * add optional speech synthesis limits to VoicePipeline ([#6730](https://github.com/openai/openai-agents-python/issues/6730)) ([68164e6](https://github.com/openai/openai-agents-python/commit/68164e6bad52285508164e369646f37484fdf9ec))
> * identify model and guardrail failures in streamed runs ([#6727](https://github.com/openai/openai-agents-python/issues/6727)) ([28d9e74](https://github.com/openai/openai-agents-python/commit/28d9e749cb4e515aa566e3a273af2805318ab6e6))
> * let integrations inspect and remove trace processors ([#6688](https://github.com/openai/openai-agents-python/issues/6688)) ([f997fdc](https://github.com/openai/openai-agents-python/commit/f997fdc44f9a99b6c41d5b75ea59620100144c58))
> …

### [v1.0.0-alpha.7](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7) — OpenAI Agents SDK v1.0.0-alpha.7 _(pre-release)_
<sub>2026-12-14 · 6d ago</sub>

> **OpenAI Agents SDK for Python v1.0.0-alpha.7**
> Code Mode now works with stored Responses. You can keep selected functions out of code cells and show progress as tool arguments arrive. The experimental Temporal adapter adds specialists, concurrent children and searchable tool catalogs.
> **Upgrading from [alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6)?** A command retry can ask for approval again. The SDK can reject a successful MCP response before your transform runs. If you run the POSIX gateway, check where you installed the SDK.
> [Upgrading](#user-content-upgrading) · [What's new](#user-content-whats-new) · [Install alpha.7](#user-content-install-alpha7) · [Run the tutor](#user-content-run-the-tutor)
> **<a name="user-content-upgrading"></a>Upgrading**
> The package version is `1.0.0a7`. Codex stays at `0.173.0`. Python dependency requirements and existing public parameter defaults are unchanged.
> …

### [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0)
<sub>2026-12-09 · 11d ago</sub>

> **[0.27.0](https://github.com/openai/openai-agents-python/compare/v0.26.2...v0.27.0) (2026-12-09)**
> **Features**
> * **realtime:** include the call ID in tool start and end events ([#6450](https://github.com/openai/openai-agents-python/issues/6450)) ([383b222](https://github.com/openai/openai-agents-python/commit/383b222ceacb76ef3f406bb365658337f66c6aa9))
> * **tracing:** let processors opt in to function tool call IDs ([#6526](https://github.com/openai/openai-agents-python/issues/6526)) ([82a5816](https://github.com/openai/openai-agents-python/commit/82a58166a54666fd5c9db9b0667d82bd40371ef2))
> **Bug Fixes**
> * **ci:** disable persisted checkout credentials in test jobs ([#6328](https://github.com/openai/openai-agents-python/issues/6328)) ([b5ee3d5](https://github.com/openai/openai-agents-python/commit/b5ee3d582f31556b5bd92f26fc2b7aeb20901435))
> …

### [v1.0.0-alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6) — OpenAI Agents SDK v1.0.0-alpha.6 _(pre-release)_
<sub>2026-12-09 · 12d ago</sub>

> Alpha.6 lets you choose a model provider for each agent and sign in locally with ChatGPT. You can keep history on the Responses API or import a text conversation from Classic SQLite. Handoffs can now pass just the conversation's visible messages and trusted runtime guidance.
> **Upgrading**
> > **Breaking change in v1.** Alpha.5 limited each run to 10 model calls by default. Alpha.6 has no default limit (`max_turns=None`). A tool or handoff loop can keep running and adding to your costs. Classic still defaults to 10 calls. #6541
> To keep the alpha.5 limit, pass `max_turns=10` whenever you call `run()` or `stream()` on an agent or session. For example, change `await agent.run(prompt)` to `await agent.run(prompt, max_turns=10)`. Set a finite limit for untrusted prompts.
> Handoffs share the limit. Each model call counts once, even if it requests several tools. The limit excludes native child agents and resets on the next turn. With `max_turns=10`, the SDK raises `MaxTurnsExceeded` with code `max_turns_exceeded` before the 11th call. Check which tools have already run before retrying.
> **Other behavior changes**
> …

### [v1.0.0-alpha.5](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5) — OpenAI Agents SDK v1.0.0-alpha.5 _(pre-release)_
<sub>2026-12-07 · 13d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.5**
> Sandbox commands and command hooks can now read variables such as `DOCKER_HOST` from the executor. Set `inherit_env="all"` on `Sandbox` when you create or restore a session. The default, `"core"`, still limits which variables commands inherit.
> Use `"all"` only if commands the model runs may read the executor's tool credentials. The SDK excludes reserved SDK and runtime variables. Stdio MCP servers use separate environment settings.
> **Highlights**
> - Pass a Pydantic model as `output_type` to validate the answer and read the typed value from `result.final_output`. Use `result.output_text` for the original text.
> - Hand off a conversation to a named agent or register native subagent roles. Use `usage.turn_with_subagents` to include native subagent tokens in the turn total.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [fix(memory): keep AdvancedSQLiteSession compaction on the selected br…](https://github.com/openai/openai-agents-python/commit/dd5cb12d6ed466555b23a5ea15ae32c82649e9ec) | seratch |
| 2026-12-21 | [fix(realtime): keep tool dispatch aligned with successful agent updat…](https://github.com/openai/openai-agents-python/commit/94ccefd60d0ee215bee038a73184260cd43b6fdc) | seratch |
| 2026-12-21 | [fix(tracing): record function tool guardrail decisions (#6880)](https://github.com/openai/openai-agents-python/commit/548610a9ca3a7481fb145719759818eea0b8b70b) | seratch |
| 2026-12-21 | [fix(schema): preserve annotated root references in strict tool schema…](https://github.com/openai/openai-agents-python/commit/1bfadc3ba9ec11a5c2830dedf6e563b76b4ada3e) | markstuart-oai |
| 2026-12-21 | [test(mcp): check the worker's emergency cleanup timeout (#6849)](https://github.com/openai/openai-agents-python/commit/795f694c422ed2528a0202e93f501b1780b3ac7e) | markstuart-oai |
| 2026-12-21 | [docs: show how to list remote MCP tools and preview file edits (#6855)](https://github.com/openai/openai-agents-python/commit/ee144ba6976dec42a6c39f80a2c76095891f194b) | markstuart-oai |
| 2026-12-21 | [docs(usage): explain zero token counts after successful retries (#6877)](https://github.com/openai/openai-agents-python/commit/98d70162ef86a3a8bdfdb07fc3286ac0a537b052) | seratch |
| 2026-12-21 | [fix(examples): Reject mixed previews in the LangChain citations examp…](https://github.com/openai/openai-agents-python/commit/fa8f0e0c1aac4dd8b14cecaa2cac22b3cfe26b95) | seratch |
| 2026-12-21 | [fix(a2a): reject oversized continuations before remote reads (#6879)](https://github.com/openai/openai-agents-python/commit/29bbde2b9e2a60a94a78c06d48bca80796f6bfa8) | seratch |
| 2026-12-21 | [fix(realtime): prevent approved tool calls from starting after stream…](https://github.com/openai/openai-agents-python/commit/85b6b38b8a535a5b4239bad428e851d3eff81279) | seratch |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
