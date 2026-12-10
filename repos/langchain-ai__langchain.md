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
| ⭐ **Stars** | 150.6k |
| 🍴 **Forks** | 25.3k |
| 🐞 **Open issues + PRs** | [821](https://github.com/langchain-ai/langchain/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `anthropic` `gemini` `langchain` `llm` `openai` `python` `agents` `ai-agents` `chatgpt` `enterprise` `framework` `generative-ai` `multiagent` `open-source` `pydantic` `rag` `deepagents` `langgraph` `typescript` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2022-10-17 |
| 📦 **Latest release** | [langchain-core==1.9.3](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.3) — 2026-12-09 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 632.5 MB |
| 🌐 **Website** | https://docs.langchain.com/langchain/ |

## 📦 Recent releases

### [langchain-core==1.9.3](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.3)
<sub>2026-12-09 · yesterday</sub>

> Changes since langchain-core==1.9.2
> release(core): 1.9.3 (#42369)
> docs(core): mark finish-signal APIs as added in `langchain-core` 1.9.3 (#42364)
> feat(core): raise `IncompleteStreamError` when a stream ends without a finish signal (#42321)
> fix(core): keep cancel message when ending cancelled `agenerate` runs (#42312)
> fix(core): forward image `detail` in `convert_to_openai_image_block` (#42290)
> …

### [langchain==1.5.3](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3)
<sub>2026-12-09 · yesterday</sub>

> Changes since langchain==1.5.2
> release(langchain): 1.5.3 (#42354)
> chore(langchain): allow `langgraph` 1.3 (#42353)
> feat(core): raise `IncompleteStreamError` when a stream ends without a finish signal (#42321)
> feat(langchain): time out stalled MCP calls and return failures to the model (#42249)
> fix(openai): send `strict: false` on Responses tools when `strict` is unset (#42311)
> …

### [langchain==1.5.3.dev2](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3.dev2)
<sub>2026-12-08 · 2d ago</sub>

> Changes since langchain==1.5.2
> release(langchain): 1.5.3.dev2
> Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
> Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
> Merge byhow/langchain/tool-search-3-dispatch into byhow/langchain/tool-search-4-search-only
> Merge byhow/langchain/tool-search-2-embeddings into byhow/langchain/tool-search-3-dispatch
> …

### [langchain-openai==1.8.8](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.8)
<sub>2026-12-07 · 3d ago</sub>

> Changes since langchain-openai==1.8.7
> release(openai): 1.8.8 (#42313)
> fix(openai): send `strict: false` on Responses tools when `strict` is unset (#42311)

### [langchain-core==1.9.2](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.2)
<sub>2026-12-07 · 3d ago</sub>

> Changes since langchain-core==1.9.1
> release(core): 1.9.2 (#42297)
> test(core): wait for every batch run to end in the abatch cancellation test (#42298)
> fix(core): end chat model runs when `ainvoke` is cancelled (#42294)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [release(core): 1.9.4 (#42386)](https://github.com/langchain-ai/langchain/commit/4ff349f6f030ec4b6aefb0813f65077980d0b283) | ccurme |
| 2026-12-10 | [chore(core): bump LangSmith and LangGraph SDK minimums (#42383)](https://github.com/langchain-ai/langchain/commit/f8ed8217d28ed625f485a6c5a41cf9e347e29cdd) | ccurme |
| 2026-12-10 | [feat(anthropic): require a finish signal by default on Anthropic's ow…](https://github.com/langchain-ai/langchain/commit/eb076e7c576dc14c8efde68e457351cec54e7f4f) | thushanth-bengre-langchain |
| 2026-12-10 | [chore(xai): remove unused DocArray test dependency (#42384)](https://github.com/langchain-ai/langchain/commit/6f79297752fe2c746d8c9b5828cd9da0e17f9f77) | ccurme |
| 2026-12-10 | [feat(langchain): add native tool search mode (#42248)](https://github.com/langchain-ai/langchain/commit/2e307070b3fffbae0f36434475d88493d57fb564) | ccurme |
| 2026-12-10 | [feat(langchain): search tools added per user in `ToolSearchMiddleware…](https://github.com/langchain-ai/langchain/commit/ebe817b1302d0505334f5d647c9b31c422ee0d7c) | byhow |
| 2026-12-10 | [feat(langchain): add search-only loading to tool search (#42208)](https://github.com/langchain-ai/langchain/commit/4c48fbb4debf8e3d8c3c34d25cb9a626ffc0e469) | byhow |
| 2026-12-10 | [feat(langchain): add dispatch loading to tool search (#42057)](https://github.com/langchain-ai/langchain/commit/2aac49c07c4a05fb2ecd33d764f3c545866ba1ac) | byhow |
| 2026-12-10 | [feat(langchain): add embedding retriever for tool search (#42056)](https://github.com/langchain-ai/langchain/commit/c695c39a706c52480a5daa8e78af746be0206b8e) | byhow |
| 2026-12-10 | [feat(langchain): add client-side tool search middleware (#42055)](https://github.com/langchain-ai/langchain/commit/fc45db0aac9769f4d691b2a78402949c4b99b61c) | byhow |

[See all commits ↗](https://github.com/langchain-ai/langchain/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langchain.git
```
