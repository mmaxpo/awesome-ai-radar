# langchain-ai/langchain

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/langchain-ai/langchain)

> The agent engineering platform.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | The agent engineering platform — still the reference ecosystem |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 150.4k |
| 🍴 **Forks** | 25.2k |
| 🐞 **Open issues + PRs** | [811](https://github.com/langchain-ai/langchain/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `anthropic` `gemini` `langchain` `llm` `openai` `python` `agents` `ai-agents` `chatgpt` `enterprise` `framework` `generative-ai` `multiagent` `open-source` `pydantic` `rag` `deepagents` `langgraph` `typescript` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2022-10-17 |
| 📦 **Latest release** | [langchain==1.5.3.dev1](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3.dev1) — 2026-12-04 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 630.2 MB |
| 🌐 **Website** | https://docs.langchain.com/langchain/ |

## 📦 Recent releases

### [langchain==1.5.3.dev1](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3.dev1)
<sub>2026-12-04 · yesterday</sub>

> Changes since langchain==1.5.2
> release(langchain): 1.5.3.dev1
> release(langchain): 1.6.0a1
> refactor(langchain): drop loading="auto" from tool search
> Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
> Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
> …

### [langchain-anthropic==1.9.0](https://github.com/langchain-ai/langchain/releases/tag/langchain-anthropic%3D%3D1.9.0)
<sub>2026-12-04 · yesterday</sub>

> Changes since langchain-anthropic==1.8.0
> release(anthropic): 1.9.0 (#42276)
> feat(anthropic): add `stream_chunk_timeout` to `ChatAnthropic` (#42254)
> fix(anthropic): respect custom http client timeout and accept `anthropic.Timeout` (#42253)
> feat(anthropic): forward credentials and auth_token to the anthropic client (#40338)

### [langchain-openai==1.8.7](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.7)
<sub>2026-12-04 · yesterday</sub>

> Changes since langchain-openai==1.8.6
> release(openai): 1.8.7 (#42275)
> fix(openai): bound stream open wait with `stream_chunk_timeout` (#42252)
> refactor: cleanups after Python 3.10 removal (#41860)

### [langchain-core==1.9.1](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.1)
<sub>2026-12-04 · yesterday</sub>

> Changes since langchain-core==1.9.0
> release(core): 1.9.1 (#42274)
> fix(core): compare `RemoveMessage` target ids (#42273)
> refactor: cleanups after Python 3.10 removal (#41860)
> feat(core): send explicit cancelled/interrupted run status from tracer (#41785)

### [langchain-anthropic==1.8.0](https://github.com/langchain-ai/langchain/releases/tag/langchain-anthropic%3D%3D1.8.0)
<sub>2026-12-03 · 2d ago</sub>

> Changes since langchain-anthropic==1.7.13
> chore(anthropic): update test cassettes following removal of sonnet 4.5 from model profiles (#42245)
> release(anthropic): 1.8.0 (#42243)
> feat(anthropic): add `AnthropicPauseTurnMiddleware` to finish paused turns (#41639)
> chore(model-profiles): refresh model profile data (#42214)
> feat(core): expose prompt-cache policies in model profiles (#42204)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [docs(infra): clarify observable compatibility checks (#42277)](https://github.com/langchain-ai/langchain/commit/92755211c7b991226b0ff42dfdfffce1b5c7968f) | mdrxy |
| 2026-12-04 | [release(anthropic): 1.9.0 (#42276)](https://github.com/langchain-ai/langchain/commit/c4c42b99f68aeb4ed5926e7c54b950f932f4b079) | mdrxy |
| 2026-12-04 | [release(openai): 1.8.7 (#42275)](https://github.com/langchain-ai/langchain/commit/dd6f9af710482ccc97c68816ad900b64f5761bad) | mdrxy |
| 2026-12-04 | [feat(anthropic): add `stream_chunk_timeout` to `ChatAnthropic` (#42254)](https://github.com/langchain-ai/langchain/commit/9aefe8917189c25acaf7bccefffa3efbd7dbaa19) | mdrxy |
| 2026-12-04 | [fix(openai): bound stream open wait with `stream_chunk_timeout` (#42252)](https://github.com/langchain-ai/langchain/commit/8f4548e5b74ee9fc5c1a40dffa524c2e41dc962e) | mdrxy |
| 2026-12-04 | [fix(anthropic): respect custom http client timeout and accept `anthro…](https://github.com/langchain-ai/langchain/commit/4208f2b95d65c54b87060b4bb442cb7b2fa48f73) | mdrxy |
| 2026-12-04 | [release(core): 1.9.1 (#42274)](https://github.com/langchain-ai/langchain/commit/5069bb328ccc4fbb853ebd8c53556301f1274cf0) | sera-wi |
| 2026-12-04 | [fix(core): compare `RemoveMessage` target ids (#42273)](https://github.com/langchain-ai/langchain/commit/ec760ee0b9f9c5ff1e7283fc9e862a70140b0d59) | sera-wi |
| 2026-12-04 | [refactor: cleanups after Python 3.10 removal (#41860)](https://github.com/langchain-ai/langchain/commit/c896977d32d7e3f81368b2dde0966a9d893e71f8) | cbornet |
| 2026-12-04 | [feat(standard-tests): replace mypy by ty for type checking (#39053)](https://github.com/langchain-ai/langchain/commit/1f68b80326df6055d68b3f27a8b3720ff3058b7b) | cbornet |

[See all commits ↗](https://github.com/langchain-ai/langchain/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langchain.git
```
