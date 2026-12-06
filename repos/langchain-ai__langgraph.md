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
| ⭐ **Stars** | 45.9k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [528](https://github.com/langchain-ai/langgraph/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `chatgpt` `deepagents` `enterprise` `framework` `gemini` `generative-ai` `langchain` `langgraph` `llm` `multiagent` `open-source` `openai` `pydantic` `python` `rag` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2023-08-09 |
| 📦 **Latest release** | [cli==0.4.45](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.45) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 522.6 MB |
| 🌐 **Website** | https://docs.langchain.com/oss/python/langgraph/ |

## 📦 Recent releases

### [cli==0.4.45](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.45) — langgraph-cli==0.4.45
<sub>2026-12-01 · 4d ago</sub>

> Changes since cli==0.4.44
> * release(cli): 0.4.45 (#9974)
> * feat(cli): accept unchanged create-only flags when updating an Agent Server (#9943)

### [1.2.25](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25) — langgraph==1.2.25
<sub>2026-12-01 · 4d ago</sub>

> Changes since 1.2.24
> * release(langgraph): 1.2.25 (#9968)
> * fix(langgraph): give add_messages writes and StateGraph input message ids before they are saved (#9772)
> * fix(langgraph): stream tool events live with stream_mode="tools" alone (#9779)
> * fix(langgraph): add "tools" to the public `StreamMode` type (#9778)
> * refactor(langgraph): name the `__root__` channel with a `ROOT` constant (#9775)
> …

### [cli==0.4.44](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.44) — langgraph-cli==0.4.44
<sub>2026-11-25 · 10d ago</sub>

> Changes since cli==0.4.43
> * feat(cli): add url to deploy list --json (#9793)
> * release(cli): 0.4.44 (#9794)
> * fix(cli): omit an empty secrets list when updating a deployment (#9737)
> * chore(deps): bump opentelemetry-api from 1.45.1 to 1.45.2 in /libs/cli (#9695)
> * feat(cli): deploy to BYOC data planes with only an API key (#9692)

### [1.2.24](https://github.com/langchain-ai/langgraph/releases/tag/1.2.24) — langgraph==1.2.24
<sub>2026-11-20 · 16d ago</sub>

> Changes since 1.2.23
> * release(langgraph): 1.2.24 (#9752)
> * fix(langgraph): handle `REMOVE_ALL_MESSAGES` in `_messages_delta_reducer` and `None` checkpoints in `DeltaChannel` (#9735)

### [1.2.23](https://github.com/langchain-ai/langgraph/releases/tag/1.2.23) — langgraph==1.2.23
<sub>2026-11-19 · 17d ago</sub>

> Changes since 1.2.22
> * release(langgraph): 1.2.23 (#9742)
> * release(prebuilt): 1.1.3 (#9741)
> * fix(langgraph,prebuilt): give Send-dispatched tool calls the same state as an edge (#9728)
> * chore(deps): bump opentelemetry-api from 1.45.1 to 1.45.2 in /libs/langgraph (#9696)
> * fix(langgraph): avoid warning races in dynamic schemas (#9716)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [chore(deps): bump filelock from 4.3.0 to 4.3.3 in /libs/cli (#10042)](https://github.com/langchain-ai/langgraph/commit/c3c96aea56269a2f1c4cc546b5b25547dd27bfaa) | dependabot[bot] |
| 2026-12-06 | [chore(deps): bump minimatch from 11.0.8 to 11.0.10 in /libs/cli/js-mo…](https://github.com/langchain-ai/langgraph/commit/f961cec59d3b964b2ebc4a42337744349d435d00) | dependabot[bot] |
| 2026-12-06 | [chore(deps): bump filelock from 4.2.9 to 4.3.0 in /libs/cli (#10028)](https://github.com/langchain-ai/langgraph/commit/c33a9ca73c21e593d424bce13f4c10cb0281cff0) | dependabot[bot] |
| 2026-12-06 | [chore(deps): bump tornado from 6.5.9 to 6.6.1 in /libs/langgraph (#10…](https://github.com/langchain-ai/langgraph/commit/aa84b209e869ed2054a7cdf19aed805756e786d6) | dependabot[bot] |
| 2026-12-06 | [chore(deps): bump soupsieve from 2.9 to 4.0 in /libs/langgraph (#10030)](https://github.com/langchain-ai/langgraph/commit/82ed7d046f99d1acfb617ef19cd198d535113ee1) | dependabot[bot] |
| 2026-12-04 | [fix(cli): avoid Hadolint warnings for local Python packages (#10006)](https://github.com/langchain-ai/langgraph/commit/1947e3b58703d9a1f62db6a29af3376c44ad0c25) | jdrogers940 |
| 2026-12-04 | [feat(sdk-py): type gap stream events (#10017)](https://github.com/langchain-ai/langgraph/commit/7ad8cdad86f12631f6531fddbd4091eca8b0f3c1) | eliornl |
| 2026-12-04 | [fix(langgraph): stop sync stream waiter from taking a max_concurrency…](https://github.com/langchain-ai/langgraph/commit/1f6eb47e2ec5da3f5a700a006ca42e2098009a68) | eliornl |
| 2026-12-04 | [docs(sdk-py): clarify what stream_resumable controls (#10012)](https://github.com/langchain-ai/langgraph/commit/6ebd394d4281792d71f4beee720aeb6ef206a9a1) | eliornl |
| 2026-12-03 | [chore(deps): bump the minor-and-patch group in libs/langgraph with 9 …](https://github.com/langchain-ai/langgraph/commit/8f3d009ae01c640eba5c39c9b52ba1b89069ecdd) | dependabot[bot] |

[See all commits ↗](https://github.com/langchain-ai/langgraph/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langgraph.git
```
