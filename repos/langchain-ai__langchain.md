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
| 🐞 **Open issues + PRs** | [826](https://github.com/langchain-ai/langchain/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `anthropic` `gemini` `langchain` `llm` `openai` `python` `agents` `ai-agents` `chatgpt` `enterprise` `framework` `generative-ai` `multiagent` `open-source` `pydantic` `rag` `deepagents` `langgraph` `typescript` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2022-10-17 |
| 📦 **Latest release** | [langchain==1.5.3](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3) — 2026-12-09 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 631.9 MB |
| 🌐 **Website** | https://docs.langchain.com/langchain/ |

## 📦 Recent releases

### [langchain==1.5.3](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3)
<sub>2026-12-09 · today</sub>

> Changes since langchain==1.5.2
> release(langchain): 1.5.3 (#42354)
> chore(langchain): allow `langgraph` 1.3 (#42353)
> feat(core): raise `IncompleteStreamError` when a stream ends without a finish signal (#42321)
> feat(langchain): time out stalled MCP calls and return failures to the model (#42249)
> fix(openai): send `strict: false` on Responses tools when `strict` is unset (#42311)
> …

### [langchain==1.5.3.dev2](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3.dev2)
<sub>2026-12-08 · yesterday</sub>

> Changes since langchain==1.5.2
> release(langchain): 1.5.3.dev2
> Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
> Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
> Merge byhow/langchain/tool-search-3-dispatch into byhow/langchain/tool-search-4-search-only
> Merge byhow/langchain/tool-search-2-embeddings into byhow/langchain/tool-search-3-dispatch
> …

### [langchain-openai==1.8.8](https://github.com/langchain-ai/langchain/releases/tag/langchain-openai%3D%3D1.8.8)
<sub>2026-12-07 · 2d ago</sub>

> Changes since langchain-openai==1.8.7
> release(openai): 1.8.8 (#42313)
> fix(openai): send `strict: false` on Responses tools when `strict` is unset (#42311)

### [langchain-core==1.9.2](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.2)
<sub>2026-12-07 · 2d ago</sub>

> Changes since langchain-core==1.9.1
> release(core): 1.9.2 (#42297)
> test(core): wait for every batch run to end in the abatch cancellation test (#42298)
> fix(core): end chat model runs when `ainvoke` is cancelled (#42294)

### [langchain==1.5.3.dev1](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3.dev1)
<sub>2026-12-04 · 4d ago</sub>

> Changes since langchain==1.5.2
> release(langchain): 1.5.3.dev1
> release(langchain): 1.6.0a1
> refactor(langchain): drop loading="auto" from tool search
> Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
> Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [chore(model-profiles): refresh model profile data (#42356)](https://github.com/langchain-ai/langchain/commit/8d1d674a5e102bc5fb2b63bf499b1676985b9c82) | langchain-oss-model-profiles[bot] |
| 2026-12-09 | [docs(core): mark finish-signal APIs as added in `langchain-core` 1.9.…](https://github.com/langchain-ai/langchain/commit/1fd8f5fd75e253067ae21e3cbb82fd19cfa11722) | thushanth-bengre-langchain |
| 2026-12-09 | [feat(langchain): add `fallback_on` to `ModelFallbackMiddleware` (#42349)](https://github.com/langchain-ai/langchain/commit/7b68a4af15371b05f68575068ad1ce51b1f50028) | ccurme |
| 2026-12-09 | [docs(docs): remove retired Corridor instructions (#42355)](https://github.com/langchain-ai/langchain/commit/68cf43fd7ff7d6068aa0169f9906e24f43c50edf) | mdrxy |
| 2026-12-09 | [chore(model-profiles): refresh model profile data (#42333)](https://github.com/langchain-ai/langchain/commit/df21a9f76cb5ff774ad2bc417ec07cee23671d8d) | langchain-oss-model-profiles[bot] |
| 2026-12-09 | [release(langchain): 1.5.3 (#42354)](https://github.com/langchain-ai/langchain/commit/8e4aab1e6fb2017a801324e97f1ec2fd50be29d2) | mdrxy |
| 2026-12-09 | [chore(langchain): allow `langgraph` 1.3 (#42353)](https://github.com/langchain-ai/langchain/commit/d0865bdbca1fc53b54d01da488405ff62eb3a319) | mdrxy |
| 2026-12-09 | [feat(core): raise `IncompleteStreamError` when a stream ends without …](https://github.com/langchain-ai/langchain/commit/30012feed27a7295c67af16ad00dd91d23546dfd) | thushanth-bengre-langchain |
| 2026-12-08 | [feat(langchain): time out stalled MCP calls and return failures to th…](https://github.com/langchain-ai/langchain/commit/3b8ca01e9309c272801c704413be3430842a7fff) | byhow |
| 2026-12-08 | [chore(text-splitters): bump filelock from 4.2.1 to 4.3.0 in /libs/tex…](https://github.com/langchain-ai/langchain/commit/7df1c492807897957a76410f82da7062afea782e) | robin-agent[bot] |

[See all commits ↗](https://github.com/langchain-ai/langchain/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langchain.git
```
