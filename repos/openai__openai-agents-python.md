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
| ⭐ **Stars** | 31.3k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [24](https://github.com/openai/openai-agents-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `framework` `llm` `python` `openai` `harness` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2025-03-11 |
| 📦 **Latest release** | [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 165.6 MB |
| 🌐 **Website** | https://openai.github.io/openai-agents-python/ |

## 📦 Recent releases

### [v1.0.0-alpha.7](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7) — OpenAI Agents SDK v1.0.0-alpha.7 _(pre-release)_
<sub>2026-12-14 · 2d ago</sub>

> **OpenAI Agents SDK for Python v1.0.0-alpha.7**
> Code Mode now works with stored Responses. You can keep selected functions out of code cells and show progress as tool arguments arrive. The experimental Temporal adapter adds specialists, concurrent children and searchable tool catalogs.
> **Upgrading from [alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6)?** A command retry can ask for approval again. The SDK can reject a successful MCP response before your transform runs. If you run the POSIX gateway, check where you installed the SDK.
> [Upgrading](#user-content-upgrading) · [What's new](#user-content-whats-new) · [Install alpha.7](#user-content-install-alpha7) · [Run the tutor](#user-content-run-the-tutor)
> **<a name="user-content-upgrading"></a>Upgrading**
> The package version is `1.0.0a7`. Codex stays at `0.173.0`. Python dependency requirements and existing public parameter defaults are unchanged.
> …

### [v0.27.0](https://github.com/openai/openai-agents-python/releases/tag/v0.27.0)
<sub>2026-12-09 · 7d ago</sub>

> **[0.27.0](https://github.com/openai/openai-agents-python/compare/v0.26.2...v0.27.0) (2026-12-09)**
> **Features**
> * **realtime:** include the call ID in tool start and end events ([#6450](https://github.com/openai/openai-agents-python/issues/6450)) ([383b222](https://github.com/openai/openai-agents-python/commit/383b222ceacb76ef3f406bb365658337f66c6aa9))
> * **tracing:** let processors opt in to function tool call IDs ([#6526](https://github.com/openai/openai-agents-python/issues/6526)) ([82a5816](https://github.com/openai/openai-agents-python/commit/82a58166a54666fd5c9db9b0667d82bd40371ef2))
> **Bug Fixes**
> * **ci:** disable persisted checkout credentials in test jobs ([#6328](https://github.com/openai/openai-agents-python/issues/6328)) ([b5ee3d5](https://github.com/openai/openai-agents-python/commit/b5ee3d582f31556b5bd92f26fc2b7aeb20901435))
> …

### [v1.0.0-alpha.6](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6) — OpenAI Agents SDK v1.0.0-alpha.6 _(pre-release)_
<sub>2026-12-09 · 8d ago</sub>

> Alpha.6 lets you choose a model provider for each agent and sign in locally with ChatGPT. You can keep history on the Responses API or import a text conversation from Classic SQLite. Handoffs can now pass just the conversation's visible messages and trusted runtime guidance.
> **Upgrading**
> > **Breaking change in v1.** Alpha.5 limited each run to 10 model calls by default. Alpha.6 has no default limit (`max_turns=None`). A tool or handoff loop can keep running and adding to your costs. Classic still defaults to 10 calls. #6541
> To keep the alpha.5 limit, pass `max_turns=10` whenever you call `run()` or `stream()` on an agent or session. For example, change `await agent.run(prompt)` to `await agent.run(prompt, max_turns=10)`. Set a finite limit for untrusted prompts.
> Handoffs share the limit. Each model call counts once, even if it requests several tools. The limit excludes native child agents and resets on the next turn. With `max_turns=10`, the SDK raises `MaxTurnsExceeded` with code `max_turns_exceeded` before the 11th call. Check which tools have already run before retrying.
> **Other behavior changes**
> …

### [v1.0.0-alpha.5](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5) — OpenAI Agents SDK v1.0.0-alpha.5 _(pre-release)_
<sub>2026-12-07 · 9d ago</sub>

> **OpenAI Agents SDK v1.0.0-alpha.5**
> Sandbox commands and command hooks can now read variables such as `DOCKER_HOST` from the executor. Set `inherit_env="all"` on `Sandbox` when you create or restore a session. The default, `"core"`, still limits which variables commands inherit.
> Use `"all"` only if commands the model runs may read the executor's tool credentials. The SDK excludes reserved SDK and runtime variables. Stdio MCP servers use separate environment settings.
> **Highlights**
> - Pass a Pydantic model as `output_type` to validate the answer and read the typed value from `result.final_output`. Use `result.output_text` for the original text.
> - Hand off a conversation to a named agent or register native subagent roles. Use `usage.turn_with_subagents` to include native subagent tokens in the turn total.
> …

### [v1.0.0-alpha.4](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4) — OpenAI Agents SDK v1.0.0-alpha.4 _(pre-release)_
<sub>2026-12-04 · 13d ago</sub>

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
| 2026-12-17 | [fix: run remote sandbox path checks with the SDK-packaged resolver (#…](https://github.com/openai/openai-agents-python/commit/459fa525129d34dbfebe025669888b609bea59de) | seratch |
| 2026-12-17 | [docs(realtime): correct the WebSocket message limit and voice setting…](https://github.com/openai/openai-agents-python/commit/ac60424db5582f0764bdbb97d95343d2e71fab89) | markstuart-oai |
| 2026-12-17 | [ci: run Python 3.14 coverage in parallel (#6796)](https://github.com/openai/openai-agents-python/commit/e6b273106d19758e6671c5c42ebf9989d6218258) | markstuart-oai |
| 2026-12-17 | [ci: run Windows tests in parallel and keep serial tests separate (#6787)](https://github.com/openai/openai-agents-python/commit/b6da6e56b3a04aac80164c3283c62530c6c28937) | markstuart-oai |
| 2026-12-17 | [test(mcp): keep mocked stdio connections in memory (#6793)](https://github.com/openai/openai-agents-python/commit/13c34c107cb91c5fd11b621a48389688e1aaf6cc) | markstuart-oai |
| 2026-12-17 | [test: reuse Git setup and avoid timer delays in tracing tests (#6792)](https://github.com/openai/openai-agents-python/commit/4d06183c3ed1c7149ee7c07385162a95cde6d6d7) | markstuart-oai |
| 2026-12-16 | [docs(usage): explain missing token counts after a stream disconnects …](https://github.com/openai/openai-agents-python/commit/bbf4012e409c813a27366911991d5362cdee1c62) | markstuart-oai |
| 2026-12-16 | [docs(models): show how run settings override agent retry settings (#6…](https://github.com/openai/openai-agents-python/commit/c54651c7b0300ea10f5c8c531799b780055dae0d) | markstuart-oai |
| 2026-12-16 | [docs(sandbox): explain empty Docker command output on Windows (#6788)](https://github.com/openai/openai-agents-python/commit/74b9f12608f80666ef3246694483a509072f2ab0) | markstuart-oai |
| 2026-12-16 | [docs(realtime): clarify when the session formats tool errors (#6786)](https://github.com/openai/openai-agents-python/commit/32ec8f7cefb016e46a75e4cf13064ead2a44e6bf) | markstuart-oai |

[See all commits ↗](https://github.com/openai/openai-agents-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-agents-python.git
```
