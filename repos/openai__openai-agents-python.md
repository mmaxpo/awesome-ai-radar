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
| ⭐ **Stars** | 31.2k |
| 🍴 **Forks** | 5.2k |
| 🐞 **Open issues + PRs** | [19](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 157.6 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v1.0.0-alpha.7](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7) — OpenAI Agents SDK v1.0.0-alpha.7 _(pre-release)_
<sub>2026-12-14 · today</sub>

> **OpenAI Agents SDK for Python v1.0.0-alpha.7**
> Code Mode now works with stored Responses. You can keep selected functions out of code cells and show progress as tool arguments arrive. The experimental Temporal adapter adds specialists, concurrent children and searchable tool catalogs.
> **Upgrading from [alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6)?** A command retry can ask for approval again. The SDK can reject a successful MCP response before your transform runs. If you run the POSIX gateway, check where you installed the SDK.
> [Upgrading](#user-content-upgrading) · [What's new](#user-content-whats-new) · [Install alpha.7](#user-content-install-alpha7) · [Run the tutor](#user-content-run-the-tutor)
> **<a name="user-content-upgrading"></a>Upgrading**
> The package version is `1.0.0a7`. Codex stays at `0.173.0`. Python dependency requirements and existing public parameter defaults are unchanged.
> …

### [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0)
<sub>2026-12-09 · 5d ago</sub>

> **[0.27.0](https://github.com/openai/openai-agents-python/compare/v0.26.2...v0.27.0) (2026-12-09)**
> **Features**
> * **realtime:** include the call ID in tool start and end events ([#6450](https://github.com/openai/openai-agents-python/issues/6450)) ([383b222](https://github.com/openai/openai-agents-python/commit/383b222ceacb76ef3f406bb365658337f66c6aa9))
> * **tracing:** let processors opt in to function tool call IDs ([#6526](https://github.com/openai/openai-agents-python/issues/6526)) ([82a5816](https://github.com/openai/openai-agents-python/commit/82a58166a54666fd5c9db9b0667d82bd40371ef2))
> **Bug Fixes**
> * **ci:** disable persisted checkout credentials in test jobs ([#6328](https://github.com/openai/openai-agents-python/issues/6328)) ([b5ee3d5](https://github.com/openai/openai-agents-python/commit/b5ee3d582f31556b5bd92f26fc2b7aeb20901435))
> …

### [v1.0.0-alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6) — OpenAI Agents SDK v1.0.0-alpha.6 _(pre-release)_
<sub>2026-12-09 · 5d ago</sub>

> Alpha.6 lets you choose a model provider for each agent and sign in locally with ChatGPT. You can keep history on the Responses API or import a text conversation from Classic SQLite. Handoffs can now pass just the conversation's visible messages and trusted runtime guidance.
> **Upgrading**
> > **Breaking change in v1.** Alpha.5 limited each run to 10 model calls by default. Alpha.6 has no default limit (`max_turns=None`). A tool or handoff loop can keep running and adding to your costs. Classic still defaults to 10 calls. #6541
> To keep the alpha.5 limit, pass `max_turns=10` whenever you call `run()` or `stream()` on an agent or session. For example, change `await agent.run(prompt)` to `await agent.run(prompt, max_turns=10)`. Set a finite limit for untrusted prompts.
> Handoffs share the limit. Each model call counts once, even if it requests several tools. The limit excludes native child agents and resets on the next turn. With `max_turns=10`, the SDK raises `MaxTurnsExceeded` with code `max_turns_exceeded` before the 11th call. Check which tools have already run before retrying.
> **Other behavior changes**
> …

### [v1.0.0-alpha.5](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5) — OpenAI Agents SDK v1.0.0-alpha.5 _(pre-release)_
<sub>2026-12-07 · 7d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.5**
> Sandbox commands and command hooks can now read variables such as `DOCKER_HOST` from the executor. Set `inherit_env="all"` on `Sandbox` when you create or restore a session. The default, `"core"`, still limits which variables commands inherit.
> Use `"all"` only if commands the model runs may read the executor's tool credentials. The SDK excludes reserved SDK and runtime variables. Stdio MCP servers use separate environment settings.
> **Highlights**
> - Pass a Pydantic model as `output_type` to validate the answer and read the typed value from `result.final_output`. Use `result.output_text` for the original text.
> - Hand off a conversation to a named agent or register native subagent roles. Use `usage.turn_with_subagents` to include native subagent tokens in the turn total.
> …

### [v1.0.0-alpha.4](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — OpenAI Agents SDK v1.0.0-alpha.4 _(pre-release)_
<sub>2026-12-04 · 10d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.4**
> Custom instructions now replace the Codex base prompt when supplied to `Agent`. When you omit instructions, the default prompt stays in place. Set `instructions_mode="codex"` to append your instructions to the base prompt as in alpha.3.
> **Highlights**
> - Validate final answers against JSON Schema before returning them to callers.
> - Apply tool policies and defer individual function definitions. Let Codex recover from invalid arguments in the same turn for decorated functions without approval or an input transform.
> - Connect MCP servers, including stdio servers running in sandboxes. Call another agent as a tool.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [fix(examples): Require weather lookups and limit grading rounds (#6732)](https://github.com/openai/openai-agents-python/commit/aa992a84f54779175718c05a38482b37997103d2) | markstuart-oai |
| 2026-12-14 | [fix(sandbox): clear setuid and setgid on Cloudflare workspace files (…](https://github.com/openai/openai-agents-python/commit/e9277dad1e2f845189ebb98ac16b43e2b1c5ea04) | markstuart-oai |
| 2026-12-14 | [feat: add optional speech synthesis limits to VoicePipeline (#6730)](https://github.com/openai/openai-agents-python/commit/68164e6bad52285508164e369646f37484fdf9ec) | markstuart-oai |
| 2026-12-14 | [docs: Handle structured tool outputs and clarify return handoffs (#6729)](https://github.com/openai/openai-agents-python/commit/ec20b18556f6d02df91f24ba6441f263181905bb) | markstuart-oai |
| 2026-12-14 | [feat: identify model and guardrail failures in streamed runs (#6727)](https://github.com/openai/openai-agents-python/commit/28d9e749cb4e515aa566e3a273af2805318ab6e6) | markstuart-oai |
| 2026-12-14 | [docs: clarify which agent runs the handoff hook (#6726)](https://github.com/openai/openai-agents-python/commit/d48c80e7cc8fab370ec3dba8d47010d6462be760) | markstuart-oai |
| 2026-12-14 | [docs: Show how to retry booking saves and preserve LangChain citation…](https://github.com/openai/openai-agents-python/commit/4262ec4871ae26f746b9223f4b6626bec07bb163) | markstuart-oai |
| 2026-12-14 | [docs: show how to return a local image on demand (#6723)](https://github.com/openai/openai-agents-python/commit/b02eb7ba3dc42bb628a4bc13a52910ff9f62d706) | markstuart-oai |
| 2026-12-14 | [docs: preserve tool histories in the input filter example (#6721)](https://github.com/openai/openai-agents-python/commit/bad1b666776cb63989639ea02151fdad612818fb) | markstuart-oai |
| 2026-12-14 | [docs(tracing): show how to record a custom span around a run (#6717)](https://github.com/openai/openai-agents-python/commit/5f5599bb5422fe180b2214bcd0b8cde61a5fd6fd) | markstuart-oai |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
