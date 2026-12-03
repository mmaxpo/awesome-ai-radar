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
| 🐞 **Open issues + PRs** | [530](https://github.com/langchain-ai/langgraph/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `chatgpt` `deepagents` `enterprise` `framework` `gemini` `generative-ai` `langchain` `langgraph` `llm` `multiagent` `open-source` `openai` `pydantic` `python` `rag` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2023-08-09 |
| 📦 **Latest release** | [cli==0.4.45](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.45) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 522.5 MB |
| 🌐 **Website** | https://docs.langchain.com/oss/python/langgraph/ |

## 📦 Recent releases

### [cli==0.4.45](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.45) — langgraph-cli==0.4.45
<sub>2026-12-01 · yesterday</sub>

> Changes since cli==0.4.44
> * release(cli): 0.4.45 (#9974)
> * feat(cli): accept unchanged create-only flags when updating an Agent Server (#9943)

### [1.2.25](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25) — langgraph==1.2.25
<sub>2026-12-01 · yesterday</sub>

> Changes since 1.2.24
> * release(langgraph): 1.2.25 (#9968)
> * fix(langgraph): give add_messages writes and StateGraph input message ids before they are saved (#9772)
> * fix(langgraph): stream tool events live with stream_mode="tools" alone (#9779)
> * fix(langgraph): add "tools" to the public `StreamMode` type (#9778)
> * refactor(langgraph): name the `__root__` channel with a `ROOT` constant (#9775)
> …

### [cli==0.4.44](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.44) — langgraph-cli==0.4.44
<sub>2026-11-25 · 7d ago</sub>

> Changes since cli==0.4.43
> * feat(cli): add url to deploy list --json (#9793)
> * release(cli): 0.4.44 (#9794)
> * fix(cli): omit an empty secrets list when updating a deployment (#9737)
> * chore(deps): bump opentelemetry-api from 1.45.1 to 1.45.2 in /libs/cli (#9695)
> * feat(cli): deploy to BYOC data planes with only an API key (#9692)

### [1.2.24](https://github.com/langchain-ai/langgraph/releases/tag/1.2.24) — langgraph==1.2.24
<sub>2026-11-20 · 13d ago</sub>

> Changes since 1.2.23
> * release(langgraph): 1.2.24 (#9752)
> * fix(langgraph): handle `REMOVE_ALL_MESSAGES` in `_messages_delta_reducer` and `None` checkpoints in `DeltaChannel` (#9735)

### [1.2.23](https://github.com/langchain-ai/langgraph/releases/tag/1.2.23) — langgraph==1.2.23
<sub>2026-11-19 · 13d ago</sub>

> Changes since 1.2.22
> * release(langgraph): 1.2.23 (#9742)
> * release(prebuilt): 1.1.3 (#9741)
> * fix(langgraph,prebuilt): give Send-dispatched tool calls the same state as an edge (#9728)
> * chore(deps): bump opentelemetry-api from 1.45.1 to 1.45.2 in /libs/langgraph (#9696)
> * fix(langgraph): avoid warning races in dynamic schemas (#9716)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [chore: remove obsolete Python 3.10 compatibility paths (#9985)](https://github.com/langchain-ai/langgraph/commit/84b42d3b38a592ec4a8118685bd277913f6c766e) | ccurme |
| 2026-12-02 | [feat(langgraph): derive id-less input message ids from the run id (#9…](https://github.com/langchain-ai/langgraph/commit/733613272e5e99a3459c3c7685c91f7ee20e86ad) | sera-wi |
| 2026-12-01 | [chore(checkpoint): drop Python 3.10 support (#9983)](https://github.com/langchain-ai/langgraph/commit/a43e9586aea6886f0e447510c919e5befdc2f1eb) | ccurme |
| 2026-12-01 | [chore(checkpoint): drop Python 3.10 support in checkpoint-conformance…](https://github.com/langchain-ai/langgraph/commit/3e0547878d90556f9fa0d0f12e979f33bd4da18b) | ccurme |
| 2026-12-01 | [chore(checkpoint-sqlite): drop Python 3.10 support (#9981)](https://github.com/langchain-ai/langgraph/commit/c69d3343738d86ce591718bec285c95c6b39a408) | ccurme |
| 2026-12-01 | [chore(checkpoint-postgres): drop Python 3.10 support (#9980)](https://github.com/langchain-ai/langgraph/commit/01378244965c2106722478659d8e346b796f272b) | ccurme |
| 2026-12-01 | [chore(sdk-py): drop Python 3.10 support (#9979)](https://github.com/langchain-ai/langgraph/commit/7a308c309366c4198f858e3633a981cc441ce7fe) | ccurme |
| 2026-12-01 | [chore(prebuilt): drop Python 3.10 support (#9978)](https://github.com/langchain-ai/langgraph/commit/5f2105f768cc8957c686b4e789fa1635bd989797) | ccurme |
| 2026-12-01 | [chore(langgraph): drop Python 3.10 support (#9977)](https://github.com/langchain-ai/langgraph/commit/918aa3b6bb35e5799d97c4f17b173740db5c3c52) | ccurme |
| 2026-12-01 | [chore(cli): drop Python 3.10 support (#9976)](https://github.com/langchain-ai/langgraph/commit/4a39df80b3f9f4d4f877fbfbca97974c8d457d20) | ccurme |

[See all commits ↗](https://github.com/langchain-ai/langgraph/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langgraph.git
```
