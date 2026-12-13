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
| 🐞 **Open issues + PRs** | [25](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 157.2 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0)
<sub>2026-12-09 · 4d ago</sub>

> **[0.27.0](https://github.com/openai/openai-agents-python/compare/v0.26.2...v0.27.0) (2026-12-09)**
> **Features**
> * **realtime:** include the call ID in tool start and end events ([#6450](https://github.com/openai/openai-agents-python/issues/6450)) ([383b222](https://github.com/openai/openai-agents-python/commit/383b222ceacb76ef3f406bb365658337f66c6aa9))
> * **tracing:** let processors opt in to function tool call IDs ([#6526](https://github.com/openai/openai-agents-python/issues/6526)) ([82a5816](https://github.com/openai/openai-agents-python/commit/82a58166a54666fd5c9db9b0667d82bd40371ef2))
> **Bug Fixes**
> * **ci:** disable persisted checkout credentials in test jobs ([#6328](https://github.com/openai/openai-agents-python/issues/6328)) ([b5ee3d5](https://github.com/openai/openai-agents-python/commit/b5ee3d582f31556b5bd92f26fc2b7aeb20901435))
> …

### [v1.0.0-alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6) — OpenAI Agents SDK v1.0.0-alpha.6 _(pre-release)_
<sub>2026-12-09 · 4d ago</sub>

> Alpha.6 lets you choose a model provider for each agent and sign in locally with ChatGPT. You can keep history on the Responses API or import a text conversation from Classic SQLite. Handoffs can now pass just the conversation's visible messages and trusted runtime guidance.
> **Upgrading**
> > **Breaking change in v1.** Alpha.5 limited each run to 10 model calls by default. Alpha.6 has no default limit (`max_turns=None`). A tool or handoff loop can keep running and adding to your costs. Classic still defaults to 10 calls. #6541
> To keep the alpha.5 limit, pass `max_turns=10` whenever you call `run()` or `stream()` on an agent or session. For example, change `await agent.run(prompt)` to `await agent.run(prompt, max_turns=10)`. Set a finite limit for untrusted prompts.
> Handoffs share the limit. Each model call counts once, even if it requests several tools. The limit excludes native child agents and resets on the next turn. With `max_turns=10`, the SDK raises `MaxTurnsExceeded` with code `max_turns_exceeded` before the 11th call. Check which tools have already run before retrying.
> **Other behavior changes**
> …

### [v1.0.0-alpha.5](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5) — OpenAI Agents SDK v1.0.0-alpha.5 _(pre-release)_
<sub>2026-12-07 · 6d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.5**
> Sandbox commands and command hooks can now read variables such as `DOCKER_HOST` from the executor. Set `inherit_env="all"` on `Sandbox` when you create or restore a session. The default, `"core"`, still limits which variables commands inherit.
> Use `"all"` only if commands the model runs may read the executor's tool credentials. The SDK excludes reserved SDK and runtime variables. Stdio MCP servers use separate environment settings.
> **Highlights**
> - Pass a Pydantic model as `output_type` to validate the answer and read the typed value from `result.final_output`. Use `result.output_text` for the original text.
> - Hand off a conversation to a named agent or register native subagent roles. Use `usage.turn_with_subagents` to include native subagent tokens in the turn total.
> …

### [v1.0.0-alpha.4](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — OpenAI Agents SDK v1.0.0-alpha.4 _(pre-release)_
<sub>2026-12-04 · 9d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.4**
> Custom instructions now replace the Codex base prompt when supplied to `Agent`. When you omit instructions, the default prompt stays in place. Set `instructions_mode="codex"` to append your instructions to the base prompt as in alpha.3.
> **Highlights**
> - Validate final answers against JSON Schema before returning them to callers.
> - Apply tool policies and defer individual function definitions. Let Codex recover from invalid arguments in the same turn for decorated functions without approval or an input transform.
> - Connect MCP servers, including stdio servers running in sandboxes. Call another agent as a tool.
> …

### [v1.0.0-alpha.3](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3) — OpenAI Agents SDK v1.0.0-alpha.3 _(pre-release)_
<sub>2026-12-02 · 11d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.3**
> Build agents in Python with the Codex harness. This release runs the same agent loop as the Codex CLI inside your Python process. Your application supplies tools, access checks, approvals, and storage.
> **What's changed**
> - `from openai_agents import Agent, Runner` now selects Codex. The wheel includes the compiled engine.
> - Existing Python workflows can use `openai_agents.classic`, including Voice and Python model adapters. Use `openai_agents.realtime` for speech-to-speech applications.
> - Codex agents can react to tool results, compact long conversations, and resume saved checkpoints on another worker.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [docs: explain how to check a background response after an empty run r…](https://github.com/openai/openai-agents-python/commit/5ad8e26b8b7a7b234a4107e04dd0a480f3847c95) | markstuart-oai |
| 2026-12-13 | [docs: show how to speak a tool result without a second model call (#6…](https://github.com/openai/openai-agents-python/commit/28f39ef8ed29572321534437250b4d742a18d458) | markstuart-oai |
| 2026-12-13 | [docs: explain how MCP callbacks can read the selected tool output (#6…](https://github.com/openai/openai-agents-python/commit/afd5cb25d6076f5750d9dbd03f87fb124fa13ffa) | markstuart-oai |
| 2026-12-13 | [feat: let integrations inspect and remove trace processors (#6688)](https://github.com/openai/openai-agents-python/commit/f997fdc44f9a99b6c41d5b75ea59620100144c58) | markstuart-oai |
| 2026-12-13 | [docs: explain how encrypted session expiry affects tool results (#6687)](https://github.com/openai/openai-agents-python/commit/4b648bce4797ecc9204b02a5bcdd3fa66fe5639f) | markstuart-oai |
| 2026-12-13 | [docs: clarify direct tool final output validation (#6707)](https://github.com/openai/openai-agents-python/commit/c07a4ae8d6c66115bb50e7fef1e1075b2944a437) | markstuart-oai |
| 2026-12-13 | [docs: clarify what the sandbox memory consolidation limit controls (#…](https://github.com/openai/openai-agents-python/commit/8a844ee25488fec3dc09b1b640e30fbc3dc42025) | markstuart-oai |
| 2026-12-12 | [fix(deps): bump bracex from 2.6 to 3.0 (#6706)](https://github.com/openai/openai-agents-python/commit/ce441595dcb4cc814d4e35b9dcb9013870b13246) | dependabot[bot] |
| 2026-12-12 | [Explain how input guardrail errors can interrupt a stream (#6703)](https://github.com/openai/openai-agents-python/commit/497e4a911ae9732c8155f00c44bafeafd6e90700) | markstuart-oai |
| 2026-12-12 | [Show how to pass updated form values without rewriting tool history (…](https://github.com/openai/openai-agents-python/commit/e45850ef18cb232bf5cf3fc50418cf281ef6fc83) | markstuart-oai |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
