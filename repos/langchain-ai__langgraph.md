# langchain-ai/langgraph

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/langchain-ai/langgraph)

> Build resilient agents.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | TCOS |
| **Why it's worth a look** | Build resilient, stateful agents as graphs |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 45.7k |
| 🍴 **Forks** | 7.9k |
| 🐞 **Open issues + PRs** | [540](https://github.com/langchain-ai/langgraph/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `chatgpt` `deepagents` `enterprise` `framework` `gemini` `generative-ai` `langchain` `langgraph` `llm` `multiagent` `open-source` `openai` `pydantic` `python` `rag` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2023-08-09 |
| 📦 **Latest release** | [cli==0.4.45](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.45) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 522.7 MB |
| 🌐 **Website** | https://docs.langchain.com/oss/python/langgraph/ |

## 📦 Recent releases

### [cli==0.4.45](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.45) — langgraph-cli==0.4.45
<sub>2026-12-01 · today</sub>

> Changes since cli==0.4.44
> * release(cli): 0.4.45 (#9974)
> * feat(cli): accept unchanged create-only flags when updating an Agent Server (#9943)

### [1.2.25](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25) — langgraph==1.2.25
<sub>2026-12-01 · today</sub>

> Changes since 1.2.24
> * release(langgraph): 1.2.25 (#9968)
> * fix(langgraph): give add_messages writes and StateGraph input message ids before they are saved (#9772)
> * fix(langgraph): stream tool events live with stream_mode="tools" alone (#9779)
> * fix(langgraph): add "tools" to the public `StreamMode` type (#9778)
> * refactor(langgraph): name the `__root__` channel with a `ROOT` constant (#9775)
> …

### [cli==0.4.44](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.44) — langgraph-cli==0.4.44
<sub>2026-11-25 · 6d ago</sub>

> Changes since cli==0.4.43
> * feat(cli): add url to deploy list --json (#9793)
> * release(cli): 0.4.44 (#9794)
> * fix(cli): omit an empty secrets list when updating a deployment (#9737)
> * chore(deps): bump opentelemetry-api from 1.45.1 to 1.45.2 in /libs/cli (#9695)
> * feat(cli): deploy to BYOC data planes with only an API key (#9692)

### [1.2.24](https://github.com/langchain-ai/langgraph/releases/tag/1.2.24) — langgraph==1.2.24
<sub>2026-11-20 · 11d ago</sub>

> Changes since 1.2.23
> * release(langgraph): 1.2.24 (#9752)
> * fix(langgraph): handle `REMOVE_ALL_MESSAGES` in `_messages_delta_reducer` and `None` checkpoints in `DeltaChannel` (#9735)

### [1.2.23](https://github.com/langchain-ai/langgraph/releases/tag/1.2.23) — langgraph==1.2.23
<sub>2026-11-19 · 12d ago</sub>

> Changes since 1.2.22
> * release(langgraph): 1.2.23 (#9742)
> * release(prebuilt): 1.1.3 (#9741)
> * fix(langgraph,prebuilt): give Send-dispatched tool calls the same state as an edge (#9728)
> * chore(deps): bump opentelemetry-api from 1.45.1 to 1.45.2 in /libs/langgraph (#9696)
> * fix(langgraph): avoid warning races in dynamic schemas (#9716)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [release(cli): 0.4.45 (#9974)](https://github.com/langchain-ai/langgraph/commit/8bad677b0ae59209a21790b3f4c995357893d2b1) | HugoDurand |
| 2026-12-01 | [test(langgraph): fix flaky async test_stream_buffering_single_node (#…](https://github.com/langchain-ai/langgraph/commit/83888ec1706399a90f98f7dbf48d61d68f076de0) | HugoDurand |
| 2026-12-01 | [feat(cli): accept unchanged create-only flags when updating an Agent …](https://github.com/langchain-ai/langgraph/commit/6a3005b545eaca4ffbd4a5e351b48bb46bb5d2b0) | HugoDurand |
| 2026-12-01 | [test(langgraph): fix flaky test_stream_subgraphs_during_execution (#9…](https://github.com/langchain-ai/langgraph/commit/1ddf3cc19c6c14b12833f41f11173e3914bd1322) | HugoDurand |
| 2026-12-01 | [release(langgraph): 1.2.25 (#9968)](https://github.com/langchain-ai/langgraph/commit/c8a9bdda08070810f3f138f7d8f86236adc9a3bd) | sera-wi |
| 2026-11-25 | [feat(cli): add url to deploy list --json (#9793)](https://github.com/langchain-ai/langgraph/commit/3e3dbd42c5329dd404669ccd923c005c814bee3a) | HugoDurand |
| 2026-11-25 | [release(cli): 0.4.44 (#9794)](https://github.com/langchain-ai/langgraph/commit/ad48a3597d5f172099fed7a045a6b2db487a2224) | HugoDurand |
| 2026-11-24 | [fix(langgraph): give add_messages writes and StateGraph input message…](https://github.com/langchain-ai/langgraph/commit/f96105368f9e9385d4c9e38bffaa457aba17f095) | sera-wi |
| 2026-11-24 | [fix(langgraph): stream tool events live with stream_mode="tools" alon…](https://github.com/langchain-ai/langgraph/commit/732da52047a1658cccffca86ac27396871b3f385) | eliornl |
| 2026-11-24 | [fix(langgraph): add "tools" to the public `StreamMode` type (#9778)](https://github.com/langchain-ai/langgraph/commit/58d4a1c8d78eecdb1503a3d3d35ed2232f91c46a) | eliornl |

[See all commits ↗](https://github.com/langchain-ai/langgraph/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langgraph.git
```
