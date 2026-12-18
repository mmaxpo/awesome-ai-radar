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
| ⭐ **Stars** | 150.9k |
| 🍴 **Forks** | 25.3k |
| 🐞 **Open issues + PRs** | [846](https://github.com/langchain-ai/langchain/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `anthropic` `gemini` `langchain` `llm` `openai` `python` `agents` `ai-agents` `chatgpt` `enterprise` `framework` `generative-ai` `multiagent` `open-source` `pydantic` `rag` `deepagents` `langgraph` `typescript` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2022-10-17 |
| 📦 **Latest release** | [langchain-openai==1.8.11](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.11) — 2026-12-17 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 634.7 MB |
| 🌐 **Website** | https://docs.langchain.com/langchain/ |

## 📦 Recent releases

### [langchain-openai==1.8.11](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.11)
<sub>2026-12-17 · today</sub>

> Changes since langchain-openai==1.8.10
> release(openai): 1.8.11 (#42522)
> feat(openai): stream Responses API custom tool call input deltas (#42388)
> feat(openai): support persistent reasoning output items (#42490)
> chore(model-profiles): refresh model profile data (#42479)
> fix(model-profiles,openai,anthropic,fireworks): drop profiles for models removed from models.dev (#42467)
> …

### [langchain-core==1.9.5](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.5)
<sub>2026-12-14 · 3d ago</sub>

> Changes since langchain-core==1.9.4
> release(core): 1.9.5 (#42478)
> revert(core): undo the v3 `stream_events` deprecation on chat models (#42475)
> feat(core): deprecate v3 `stream_events` on chat models (#42404)
> fix(core): end failed runs with an error event in `astream_events` v2 (#41820)

### [langchain==1.7.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.0)
<sub>2026-12-15 · 3d ago</sub>

> Changes since langchain==1.6.0
> release(langchain): 1.7.0 (#42480)
> perf(langchain): skip scrubbing omitted middleware inputs (#42462)
> feat(langchain): deprecate the agent's v3 event streaming hooks (#42405)
> fix(langchain): redact `PIIMiddleware` output before it streams or persists (#41580)

### [langchain-openai==1.8.10](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.10)
<sub>2026-12-14 · 3d ago</sub>

> Changes since langchain-openai==1.8.9
> release(openai): 1.8.10 (#42470)
> feat(openai): add `OpenAIPromptCachingMiddleware` (#42415)
> chore(model-profiles): refresh model profile data (#42440)

### [langchain-openai==1.8.9](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.9)
<sub>2026-12-12 · 6d ago</sub>

> Changes since langchain-openai==1.8.8
> test(openai): pin `test_tool_use` to Chat Completions (#42427)
> test(openai): replace retired gpt-5-nano integration model (#42426)
> release(openai): 1.8.9 (#42424)
> chore(core): bump LangSmith and LangGraph SDK minimums (#42383)
> feat(openai): require a finish signal by default on OpenAI's own API (#42351)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [feat(langchain-classic): support Python 3.15 (#42518)](https://github.com/langchain-ai/langchain/commit/b2b14f505549c08bef5f5ea5bf08cdf15acbec5b) | cbornet |
| 2026-12-18 | [chore(ollama): remove the `ty` upper bound (#42515)](https://github.com/langchain-ai/langchain/commit/92abb77cc1a8d9fb8537d45fe648497fde9d8d41) | mdrxy |
| 2026-12-17 | [release(openai): 1.8.11 (#42522)](https://github.com/langchain-ai/langchain/commit/b445d57f8171af0d5206035bc8ed8033009c39ae) | byhow |
| 2026-12-17 | [fix(langchain): detect IPv6 in `PIIMiddleware` (#42521)](https://github.com/langchain-ai/langchain/commit/faf6a99f8c328418f6c75b42a8e3f7c61fe779a7) | ccurme |
| 2026-12-17 | [fix(langchain): check new and edited user messages in `PIIMiddleware`…](https://github.com/langchain-ai/langchain/commit/f0bb6682065a7239ee86ccbf7920ef2772d5fead) | ccurme |
| 2026-12-17 | [feat(model-profiles): replace mypy by ty (#42343)](https://github.com/langchain-ai/langchain/commit/aec2da59d76f20c20f295cbef4340d095f370dd2) | cbornet |
| 2026-12-17 | [feat(core): support Python 3.15 (#42344)](https://github.com/langchain-ai/langchain/commit/df5f9079a31753759d0062a95cb500baf031dd56) | cbornet |
| 2026-12-17 | [feat: support Python 3.15 in model-profiles standard-tests, text-spli…](https://github.com/langchain-ai/langchain/commit/afecf311e1e99b8b778e5f91c298a436f5060d68) | cbornet |
| 2026-12-17 | [perf(core): find `merge_lists` targets by index instead of scanning (…](https://github.com/langchain-ai/langchain/commit/ce5bd46a4fd2ffbcd5add22440901f2a3531734f) | thushanth-bengre-langchain |
| 2026-12-17 | [chore(model-profiles): refresh model profile data (#42484)](https://github.com/langchain-ai/langchain/commit/1898130943c3a5882c45878631fa8fd592cd7579) | langchain-oss-model-profiles[bot] |

[See all commits ↗](https://github.com/langchain-ai/langchain/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langchain.git
```
