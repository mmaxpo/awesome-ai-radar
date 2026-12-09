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
| ⭐ **Stars** | 46.0k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [532](https://github.com/langchain-ai/langgraph/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `chatgpt` `deepagents` `enterprise` `framework` `gemini` `generative-ai` `langchain` `langgraph` `llm` `multiagent` `open-source` `openai` `pydantic` `python` `rag` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2023-08-09 |
| 📦 **Latest release** | [1.3.0](https://github.com/langchain-ai/langgraph/releases/tag/1.3.0) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 523.5 MB |
| 🌐 **Website** | https://docs.langchain.com/oss/python/langgraph/ |

## 📦 Recent releases

### [1.3.0](https://github.com/langchain-ai/langgraph/releases/tag/1.3.0) — langgraph==1.3.0
<sub>2026-12-08 · today</sub>

> Changes since 1.2.25
> * release(langgraph): 1.3.0 (#9994)
> * perf(langgraph): optimize StreamMessagesHandler output, subgraph, and v2 streaming paths (#10072)
> * perf(langgraph): scan only new input messages in stream_mode=messages (#10070)
> * chore(deps-dev): bump syrupy from 6.1.1 to 7.0.3 in /libs/langgraph in the major group (#10064)
> * fix(langgraph): forward cancel message through v3 run stream (#9727)
> …

### [cli==0.5.0](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.5.0) — langgraph-cli==0.5.0
<sub>2026-12-07 · 2d ago</sub>

> Changes since cli==0.4.45
> * release(cli): 0.5.0 (#10027)
> * chore(deps): bump the minor-and-patch group across 1 directory with 9 updates (#9988)
> * chore(deps): bump filelock from 4.3.0 to 4.3.3 in /libs/cli (#10042)
> * chore(deps): bump minimatch from 11.0.8 to 11.0.10 in /libs/cli/js-monorepo-example (#10041)
> * chore(deps): bump filelock from 4.2.9 to 4.3.0 in /libs/cli (#10028)
> …

### [cli==0.4.45](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.45) — langgraph-cli==0.4.45
<sub>2026-12-01 · 7d ago</sub>

> Changes since cli==0.4.44
> * release(cli): 0.4.45 (#9974)
> * feat(cli): accept unchanged create-only flags when updating an Agent Server (#9943)

### [1.2.25](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25) — langgraph==1.2.25
<sub>2026-12-01 · 8d ago</sub>

> Changes since 1.2.24
> * release(langgraph): 1.2.25 (#9968)
> * fix(langgraph): give add_messages writes and StateGraph input message ids before they are saved (#9772)
> * fix(langgraph): stream tool events live with stream_mode="tools" alone (#9779)
> * fix(langgraph): add "tools" to the public `StreamMode` type (#9778)
> * refactor(langgraph): name the `__root__` channel with a `ROOT` constant (#9775)
> …

### [cli==0.4.44](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.4.44) — langgraph-cli==0.4.44
<sub>2026-11-25 · 13d ago</sub>

> Changes since cli==0.4.43
> * feat(cli): add url to deploy list --json (#9793)
> * release(cli): 0.4.44 (#9794)
> * fix(cli): omit an empty secrets list when updating a deployment (#9737)
> * chore(deps): bump opentelemetry-api from 1.45.1 to 1.45.2 in /libs/cli (#9695)
> * feat(cli): deploy to BYOC data planes with only an API key (#9692)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [perf(langgraph): maintain message ID index across supersteps (#10071)](https://github.com/langchain-ai/langgraph/commit/a4d4b8002334009a48d2f1246e552a5bc042eb91) | eliornl |
| 2026-12-09 | [test(langgraph): pin message id behavior on langchain-core 1.9 (#10084)](https://github.com/langchain-ai/langgraph/commit/69aeb04c52f58756fc7ce4b427821d2996046e55) | sera-wi |
| 2026-12-09 | [docs(docs): remove retired Corridor instructions (#10082)](https://github.com/langchain-ai/langgraph/commit/bc56b63c56c1138c2e0c27620737eb2cc645306e) | mdrxy |
| 2026-12-08 | [release(langgraph): 1.3.0 (#9994)](https://github.com/langchain-ai/langgraph/commit/07eb85e580a8cb5611dd9a87672a84a9bb6cb39d) | sera-wi |
| 2026-12-08 | [perf(langgraph): optimize StreamMessagesHandler output, subgraph, and…](https://github.com/langchain-ai/langgraph/commit/6b6954b12ffbf1fc70f7544e09e4df4bfd621052) | eliornl |
| 2026-12-08 | [perf(langgraph): scan only new input messages in stream_mode=messages…](https://github.com/langchain-ai/langgraph/commit/0a10d0d4c7fb61e822ec35afeb158d2874f48d6d) | mdrxy |
| 2026-12-08 | [feat(checkpoint): add transcript storage to the saver interface (#9725)](https://github.com/langchain-ai/langgraph/commit/f3fe3a0cd74fbdd84ae72367cb1d4bc3cc853a92) | cwlbraa |
| 2026-12-08 | [fix(cli): honor --agent-server-type for --image-uri and --push-to on …](https://github.com/langchain-ai/langgraph/commit/5e4fd53de58f452a80208286a52881a7aab14113) | syachamaneni-lc |
| 2026-12-08 | [chore(deps): bump the minor-and-patch group in /libs/cli/js-monorepo-…](https://github.com/langchain-ai/langgraph/commit/92eb24ce4dce2f6826dc12168765113ccf69bb9a) | dependabot[bot] |
| 2026-12-08 | [chore(deps): bump langchain-core from 1.8.5 to 1.9.0 in /libs/sdk-py …](https://github.com/langchain-ai/langgraph/commit/984f5e3db91345c905622ef8e5dea23f34527aa5) | dependabot[bot] |

[See all commits ↗](https://github.com/langchain-ai/langgraph/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langgraph.git
```
