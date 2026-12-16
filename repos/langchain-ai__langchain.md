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
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2022-10-17 |
| 📦 **Latest release** | [langchain-core==1.9.5](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.5) — 2026-12-14 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 634.3 MB |
| 🌐 **Website** | https://docs.langchain.com/langchain/ |

## 📦 Recent releases

### [langchain-core==1.9.5](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.5)
<sub>2026-12-14 · yesterday</sub>

> Changes since langchain-core==1.9.4
> release(core): 1.9.5 (#42478)
> revert(core): undo the v3 `stream_events` deprecation on chat models (#42475)
> feat(core): deprecate v3 `stream_events` on chat models (#42404)
> fix(core): end failed runs with an error event in `astream_events` v2 (#41820)

### [langchain==1.7.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.7.0)
<sub>2026-12-15 · yesterday</sub>

> Changes since langchain==1.6.0
> release(langchain): 1.7.0 (#42480)
> perf(langchain): skip scrubbing omitted middleware inputs (#42462)
> feat(langchain): deprecate the agent's v3 event streaming hooks (#42405)
> fix(langchain): redact `PIIMiddleware` output before it streams or persists (#41580)

### [langchain-openai==1.8.10](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.10)
<sub>2026-12-14 · yesterday</sub>

> Changes since langchain-openai==1.8.9
> release(openai): 1.8.10 (#42470)
> feat(openai): add `OpenAIPromptCachingMiddleware` (#42415)
> chore(model-profiles): refresh model profile data (#42440)

### [langchain-openai==1.8.9](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.9)
<sub>2026-12-12 · 4d ago</sub>

> Changes since langchain-openai==1.8.8
> test(openai): pin `test_tool_use` to Chat Completions (#42427)
> test(openai): replace retired gpt-5-nano integration model (#42426)
> release(openai): 1.8.9 (#42424)
> chore(core): bump LangSmith and LangGraph SDK minimums (#42383)
> feat(openai): require a finish signal by default on OpenAI's own API (#42351)

### [langchain-fireworks==1.8.1](https://github.com/langchain-ai/langchain/releases/tag/langchain-fireworks%3D%3D1.8.1)
<sub>2026-12-11 · 4d ago</sub>

> Changes since langchain-fireworks==1.8.0
> release(fireworks): 1.8.1 (#42425)
> chore(model-profiles): refresh model profile data (#42395)
> chore(model-profiles): refresh model profile data (#42374)
> chore(core): bump LangSmith and LangGraph SDK minimums (#42383)
> feat(fireworks): require a finish signal by default (#42352)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [feat(openai): stream Responses API custom tool call input deltas (#42…](https://github.com/langchain-ai/langchain/commit/3ee2575da492966414032360e45f798945f730d2) | byhow |
| 2026-12-15 | [feat(openai): support persistent reasoning output items (#42490)](https://github.com/langchain-ai/langchain/commit/3a2ce5d78fdcad9a241949ec67fd8cf01c6d19f6) | ccurme |
| 2026-12-14 | [release(core): 1.9.5 (#42478)](https://github.com/langchain-ai/langchain/commit/7f785342578c8a3b0353fdf2fa25438c57c8f84c) | hntrl |
| 2026-12-14 | [chore(infra): remove the generated OpenWiki (#42481)](https://github.com/langchain-ai/langchain/commit/fc28258e3b4b17230ea0562011fe7b88a691e56b) | mdrxy |
| 2026-12-14 | [release(langchain): 1.7.0 (#42480)](https://github.com/langchain-ai/langchain/commit/10e49245bf80fac129416d3857e21cc03abd7db8) | eliornl |
| 2026-12-14 | [chore(model-profiles): refresh model profile data (#42479)](https://github.com/langchain-ai/langchain/commit/d250789f597f890efc1b664056589ae413f7842c) | langchain-oss-model-profiles[bot] |
| 2026-12-14 | [fix(model-profiles,openai,anthropic,fireworks): drop profiles for mod…](https://github.com/langchain-ai/langchain/commit/36c8f176cd45bc845e664f0512fd7daa808256e5) | mdrxy |
| 2026-12-14 | [revert(core): undo the v3 `stream_events` deprecation on chat models …](https://github.com/langchain-ai/langchain/commit/5273feafcef3bb996aedbd1ba518778817c3e542) | eliornl |
| 2026-12-14 | [fix(model-profiles): preserve reasoning effort levels from models.dev…](https://github.com/langchain-ai/langchain/commit/9e5abcee644f766bdaf6e89262c0c8d087703635) | darieldatoon |
| 2026-12-14 | [fix(openai): add reasoning effort levels for GPT-6.3 Astra and GPT-6.…](https://github.com/langchain-ai/langchain/commit/3306e5a283eeadb7af9cc69bd958d075788864cb) | darieldatoon |

[See all commits ↗](https://github.com/langchain-ai/langchain/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langchain.git
```
