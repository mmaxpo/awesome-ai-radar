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
| ⭐ **Stars** | 150.7k |
| 🍴 **Forks** | 25.3k |
| 🐞 **Open issues + PRs** | [839](https://github.com/langchain-ai/langchain/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `anthropic` `gemini` `langchain` `llm` `openai` `python` `agents` `ai-agents` `chatgpt` `enterprise` `framework` `generative-ai` `multiagent` `open-source` `pydantic` `rag` `deepagents` `langgraph` `typescript` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2022-10-17 |
| 📦 **Latest release** | [langchain-mistralai==1.2.1](https://github.com/langchain-ai/langchain/releases/tag/langchain-mistralai%3D%3D1.2.1) — 2026-12-11 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 633.3 MB |
| 🌐 **Website** | https://docs.langchain.com/langchain/ |

## 📦 Recent releases

### [langchain-mistralai==1.2.1](https://github.com/langchain-ai/langchain/releases/tag/langchain-mistralai%3D%3D1.2.1)
<sub>2026-12-11 · today</sub>

> Changes since langchain-mistralai==1.2.0
> release(mistralai): 1.2.1 (#42402)
> fix(mistralai): merge streamed tool call deltas at index 0 (#42399)
> chore(core): bump LangSmith and LangGraph SDK minimums (#42383)
> chore(deps): bump filelock from 4.2.5 to 4.3.0 in /libs/partners/mistralai (#42308)
> refactor: cleanups after Python 3.10 removal (#41860)
> …

### [langchain==1.6.0](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.6.0)
<sub>2026-12-10 · yesterday</sub>

> Changes since langchain==1.5.3
> release(langchain): 1.6.0 (#42378)
> chore(core): bump LangSmith and LangGraph SDK minimums (#42383)
> feat(langchain): add native tool search mode (#42248)
> feat(langchain): search tools added per user in `ToolSearchMiddleware` (#42213)
> feat(langchain): add search-only loading to tool search (#42208)
> …

### [langchain-core==1.9.4](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.4)
<sub>2026-12-10 · yesterday</sub>

> Changes since langchain-core==1.9.3
> release(core): 1.9.4 (#42386)
> chore(core): bump LangSmith and LangGraph SDK minimums (#42383)

### [langchain-core==1.9.3](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.3)
<sub>2026-12-09 · 2d ago</sub>

> Changes since langchain-core==1.9.2
> release(core): 1.9.3 (#42369)
> docs(core): mark finish-signal APIs as added in `langchain-core` 1.9.3 (#42364)
> feat(core): raise `IncompleteStreamError` when a stream ends without a finish signal (#42321)
> fix(core): keep cancel message when ending cancelled `agenerate` runs (#42312)
> fix(core): forward image `detail` in `convert_to_openai_image_block` (#42290)
> …

### [langchain==1.5.3](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3)
<sub>2026-12-09 · 2d ago</sub>

> Changes since langchain==1.5.2
> release(langchain): 1.5.3 (#42354)
> chore(langchain): allow `langgraph` 1.3 (#42353)
> feat(core): raise `IncompleteStreamError` when a stream ends without a finish signal (#42321)
> feat(langchain): time out stalled MCP calls and return failures to the model (#42249)
> fix(openai): send `strict: false` on Responses tools when `strict` is unset (#42311)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [fix(core): end failed runs with an error event in `astream_events` v2…](https://github.com/langchain-ai/langchain/commit/c35be37f351a778f933d2a00495d42086dcaf559) | eliornl |
| 2026-12-11 | [chore(model-profiles): refresh model profile data (#42395)](https://github.com/langchain-ai/langchain/commit/cf046a36f222385a39630c57ae72d33a38411c5c) | langchain-oss-model-profiles[bot] |
| 2026-12-11 | [fix(langchain): redact `PIIMiddleware` output before it streams or pe…](https://github.com/langchain-ai/langchain/commit/650d2d46dfaf0d0b052a01ac86a55627b330d3cc) | eliornl |
| 2026-12-11 | [release(mistralai): 1.2.1 (#42402)](https://github.com/langchain-ai/langchain/commit/60caa26cc4a791b6803d603cd7427d69d04795de) | ccurme |
| 2026-12-11 | [fix(mistralai): merge streamed tool call deltas at index 0 (#42399)](https://github.com/langchain-ai/langchain/commit/8c6e7d8a274780752b475b15fa50871a1cbd5d5a) | zduric-langchain |
| 2026-12-10 | [chore(model-profiles): refresh model profile data (#42374)](https://github.com/langchain-ai/langchain/commit/8026ff076cee81e111c2deea4ab9e20d5c254fa7) | langchain-oss-model-profiles[bot] |
| 2026-12-10 | [release(langchain): 1.6.0 (#42378)](https://github.com/langchain-ai/langchain/commit/46707462845632924d7f262f80ca8eac9cd3a557) | ccurme |
| 2026-12-10 | [release(core): 1.9.4 (#42386)](https://github.com/langchain-ai/langchain/commit/4ff349f6f030ec4b6aefb0813f65077980d0b283) | ccurme |
| 2026-12-10 | [chore(core): bump LangSmith and LangGraph SDK minimums (#42383)](https://github.com/langchain-ai/langchain/commit/f8ed8217d28ed625f485a6c5a41cf9e347e29cdd) | ccurme |
| 2026-12-10 | [feat(anthropic): require a finish signal by default on Anthropic's ow…](https://github.com/langchain-ai/langchain/commit/eb076e7c576dc14c8efde68e457351cec54e7f4f) | thushanth-bengre-langchain |

[See all commits ↗](https://github.com/langchain-ai/langchain/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langchain.git
```
