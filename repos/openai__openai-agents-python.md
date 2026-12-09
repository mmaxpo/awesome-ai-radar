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
| 🐞 **Open issues + PRs** | [16](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 158.1 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0)
<sub>2026-12-09 · today</sub>

> **[0.27.0](https://github.com/openai/openai-agents-python/compare/v0.26.2...v0.27.0) (2026-12-09)**
> **Features**
> * **realtime:** include the call ID in tool start and end events ([#6450](https://github.com/openai/openai-agents-python/issues/6450)) ([383b222](https://github.com/openai/openai-agents-python/commit/383b222ceacb76ef3f406bb365658337f66c6aa9))
> * **tracing:** let processors opt in to function tool call IDs ([#6526](https://github.com/openai/openai-agents-python/issues/6526)) ([82a5816](https://github.com/openai/openai-agents-python/commit/82a58166a54666fd5c9db9b0667d82bd40371ef2))
> **Bug Fixes**
> * **ci:** disable persisted checkout credentials in test jobs ([#6328](https://github.com/openai/openai-agents-python/issues/6328)) ([b5ee3d5](https://github.com/openai/openai-agents-python/commit/b5ee3d582f31556b5bd92f26fc2b7aeb20901435))
> …

### [v1.0.0-alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6) — OpenAI Agents SDK v1.0.0-alpha.6 _(pre-release)_
<sub>2026-12-09 · today</sub>

> Alpha.6 lets you choose a model provider for each agent and sign in locally with ChatGPT. You can keep history on the Responses API or import a text conversation from Classic SQLite. Handoffs can now pass just the conversation's visible messages and trusted runtime guidance.
> **Upgrading**
> > **Breaking change in v1.** Alpha.5 limited each run to 10 model calls by default. Alpha.6 has no default limit (`max_turns=None`). A tool or handoff loop can keep running and adding to your costs. Classic still defaults to 10 calls. #6541
> To keep the alpha.5 limit, pass `max_turns=10` whenever you call `run()` or `stream()` on an agent or session. For example, change `await agent.run(prompt)` to `await agent.run(prompt, max_turns=10)`. Set a finite limit for untrusted prompts.
> Handoffs share the limit. Each model call counts once, even if it requests several tools. The limit excludes native child agents and resets on the next turn. With `max_turns=10`, the SDK raises `MaxTurnsExceeded` with code `max_turns_exceeded` before the 11th call. Check which tools have already run before retrying.
> **Other behavior changes**
> …

### [v1.0.0-alpha.5](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5) — OpenAI Agents SDK v1.0.0-alpha.5 _(pre-release)_
<sub>2026-12-07 · yesterday</sub>

> **OpenAI Agents SDK v1.0.0-alpha.5**
> Sandbox commands and command hooks can now read variables such as `DOCKER_HOST` from the executor. Set `inherit_env="all"` on `Sandbox` when you create or restore a session. The default, `"core"`, still limits which variables commands inherit.
> Use `"all"` only if commands the model runs may read the executor's tool credentials. The SDK excludes reserved SDK and runtime variables. Stdio MCP servers use separate environment settings.
> **Highlights**
> - Pass a Pydantic model as `output_type` to validate the answer and read the typed value from `result.final_output`. Use `result.output_text` for the original text.
> - Hand off a conversation to a named agent or register native subagent roles. Use `usage.turn_with_subagents` to include native subagent tokens in the turn total.
> …

### [v1.0.0-alpha.4](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — OpenAI Agents SDK v1.0.0-alpha.4 _(pre-release)_
<sub>2026-12-04 · 5d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.4**
> Custom instructions now replace the Codex base prompt when supplied to `Agent`. When you omit instructions, the default prompt stays in place. Set `instructions_mode="codex"` to append your instructions to the base prompt as in alpha.3.
> **Highlights**
> - Validate final answers against JSON Schema before returning them to callers.
> - Apply tool policies and defer individual function definitions. Let Codex recover from invalid arguments in the same turn for decorated functions without approval or an input transform.
> - Connect MCP servers, including stdio servers running in sandboxes. Call another agent as a tool.
> …

### [v1.0.0-alpha.3](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3) — OpenAI Agents SDK v1.0.0-alpha.3 _(pre-release)_
<sub>2026-12-02 · 7d ago</sub>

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
| 2026-12-09 | [release: 0.27.0 (#6332)](https://github.com/openai/openai-agents-python/commit/3da5edaaaf56f0725f5f7f9eb8a87ccd9b99766f) | openai-sdks[bot] |
| 2026-12-09 | [docs: fix optional reasoning summaries and MCP file reads in examples…](https://github.com/openai/openai-agents-python/commit/d26483a82ca86d470f46c90f2a2631f1543c12dc) | seratch |
| 2026-12-09 | [docs: explain handoff guardrails and other SDK 0.26.2 behavior (#6606)](https://github.com/openai/openai-agents-python/commit/7b6a442b70ae06e1b4a815a40e7a3566dd5c8e20) | seratch |
| 2026-12-09 | [fix: redact mixed provider payloads and handled tool failures in SDK …](https://github.com/openai/openai-agents-python/commit/d45cc9f678d883a9b8989b2e333de7834ffeb480) | seratch |
| 2026-12-09 | [docs: update translated pages (#6604)](https://github.com/openai/openai-agents-python/commit/a22e9d2d6f3fff77031e7ebef3f0a5d9a00eb7d2) | seratch |
| 2026-12-09 | [test: eliminate dependency warnings and close SQLite engines in tests…](https://github.com/openai/openai-agents-python/commit/4432ca49aa14690f3ac3a0f396c10b9267d5ad08) | seratch |
| 2026-12-09 | [docs: run local MCP v2 examples in isolated environments (#6595)](https://github.com/openai/openai-agents-python/commit/4838ae3edd2530d3e622fd155ee8a1ced9dbd3d7) | seratch |
| 2026-12-09 | [docs: run the previous response ID example on one event loop (#6601)](https://github.com/openai/openai-agents-python/commit/2945660cf40507b45aadd2a8c5e07d6071f04ed8) | seratch |
| 2026-12-09 | [docs: remove the saved prompt example and document migration (#6602)](https://github.com/openai/openai-agents-python/commit/212f9ffc8e3bab8ccfa27f7a9383b9a554a4089b) | seratch |
| 2026-12-09 | [docs: skip workspace snapshots in the external Docker provider demo (…](https://github.com/openai/openai-agents-python/commit/37553a30af15180645991ab9f2c915d6df973f5e) | seratch |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
