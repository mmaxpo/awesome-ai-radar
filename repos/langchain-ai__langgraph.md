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
| ⭐ **Stars** | 46.3k |
| 🍴 **Forks** | 8.0k |
| 🐞 **Open issues + PRs** | [525](https://github.com/langchain-ai/langgraph/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `chatgpt` `deepagents` `enterprise` `framework` `gemini` `generative-ai` `langchain` `langgraph` `llm` `multiagent` `open-source` `openai` `pydantic` `python` `rag` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2023-08-09 |
| 📦 **Latest release** | [1.3.3](https://github.com/langchain-ai/langgraph/releases/tag/1.3.3) — 2026-12-12 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 523.7 MB |
| 🌐 **Website** | https://docs.langchain.com/oss/python/langgraph/ |

## 📦 Recent releases

### [1.3.3](https://github.com/langchain-ai/langgraph/releases/tag/1.3.3) — langgraph==1.3.3
<sub>2026-12-12 · yesterday</sub>

> Changes since 1.3.2
> * release(langgraph): 1.3.3 (#10141)
> * feat(langgraph): deprecate v3 event streaming (#10137)
> * fix(langgraph): let two runs on one TranscriptChannel thread both finish (#10109)
> * fix(langgraph): stop an async run once one of its saves has failed (#10139)
> * test(langgraph): cover going back in time on a TranscriptChannel thread (#10115)
> …

### [sdk==0.4.17](https://github.com/langchain-ai/langgraph/releases/tag/sdk%3D%3D0.4.17) — langgraph-sdk==0.4.17
<sub>2026-12-12 · yesterday</sub>

> Changes since sdk==0.4.16
> * release(langgraph): 1.3.3 (#10141)
> * release(sdk-py): 0.4.17 (#10140)
> * feat(sdk-py): deprecate client.threads.stream() (#10138)
> * chore(deps): bump langsmith to 0.16.12 to drop orjson from the locks (#10116)

### [cli==0.5.1](https://github.com/langchain-ai/langgraph/releases/tag/cli%3D%3D0.5.1) — langgraph-cli==0.5.1
<sub>2026-12-11 · 2d ago</sub>

> Changes since cli==0.5.0
> * release(cli): 0.5.1 (#10114)
> * fix(cli): require langgraph-api 0.20.1 or newer in the inmem extra (#10113)
> * fix(cli): honor --agent-server-type for --image-uri and --push-to on data planes (#9944)
> * chore(deps): bump the minor-and-patch group in /libs/cli/js-monorepo-example with 3 updates (#10055)
> * chore(deps): bump the minor-and-patch group in /libs/cli/js-examples with 3 updates (#10059)
> …

### [1.3.2](https://github.com/langchain-ai/langgraph/releases/tag/1.3.2) — langgraph==1.3.2
<sub>2026-12-10 · 3d ago</sub>

> Changes since 1.3.1
> * fix(langgraph): bump TranscriptChannel's version on unchanged writes (#10106)
> * fix(langgraph): require langgraph-sdk 0.4.16 or newer (#10107)
> * release(checkpoint-sqlite): 3.2.0 (#10104)
> * release(checkpoint-postgres): 3.3.0 (#10105)
> * feat(langgraph): wire TranscriptChannel into Pregel (#10097)
> …

### [checkpointsqlite==3.2.0](https://github.com/langchain-ai/langgraph/releases/tag/checkpointsqlite%3D%3D3.2.0) — langgraph-checkpoint-sqlite==3.2.0
<sub>2026-12-10 · 3d ago</sub>

> Changes since checkpointsqlite==3.1.3
> * release(checkpoint-sqlite): 3.2.0 (#10104)
> * fix(deps): replace orjson with meteorjson in the Python SDK and stores (#10101)
> * chore(deps-dev): bump the minor-and-patch group across 1 directory with 3 updates (#9953)
> * chore(checkpoint-sqlite): drop Python 3.10 support (#9981)
> * release(checkpoint): 4.3.2 (#9699)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [release(langgraph): 1.3.3 (#10141)](https://github.com/langchain-ai/langgraph/commit/288f4046d72b2af31b1c5a9b3b8f5ce6a97ed0db) | eliornl |
| 2026-12-12 | [release(sdk-py): 0.4.17 (#10140)](https://github.com/langchain-ai/langgraph/commit/18b4e49957777d722be74980d81cf6697c0eb9a8) | eliornl |
| 2026-12-11 | [feat(sdk-py): deprecate client.threads.stream() (#10138)](https://github.com/langchain-ai/langgraph/commit/a7bfbd1ef6c6058ed9b9e403ec2b82332422ed47) | eliornl |
| 2026-12-11 | [feat(langgraph): deprecate v3 event streaming (#10137)](https://github.com/langchain-ai/langgraph/commit/4a7c1539ccf2247e6e8fc43a80a5bbbd51419d5a) | eliornl |
| 2026-12-11 | [fix(langgraph): let two runs on one TranscriptChannel thread both fin…](https://github.com/langchain-ai/langgraph/commit/2014475dc14a857e4bad5128cd64fd79ced7a427) | eliornl |
| 2026-12-11 | [fix(langgraph): stop an async run once one of its saves has failed (#…](https://github.com/langchain-ai/langgraph/commit/067c03a126a924fb376f5577e10f8e01462c292b) | eliornl |
| 2026-12-11 | [test(langgraph): cover going back in time on a TranscriptChannel thre…](https://github.com/langchain-ai/langgraph/commit/6f9f11e70ce5ea716b6689ab471597b38f19613f) | eliornl |
| 2026-12-11 | [chore(deps): bump langsmith to 0.16.12 to drop orjson from the locks …](https://github.com/langchain-ai/langgraph/commit/d2155000d4a94395e27d857937649e8c2ef5c6d9) | eliornl |
| 2026-12-11 | [release(cli): 0.5.1 (#10114)](https://github.com/langchain-ai/langgraph/commit/6d8a119632325df3f93bdcc330151b2dda13d622) | eliornl |
| 2026-12-11 | [fix(cli): require langgraph-api 0.20.1 or newer in the inmem extra (#…](https://github.com/langchain-ai/langgraph/commit/2da40283ca9c7a7f47f9d39e26709da89d08daa4) | eliornl |

[See all commits ↗](https://github.com/langchain-ai/langgraph/commits)

## ⬇️ Get it

```bash
git clone https://github.com/langchain-ai/langgraph.git
```
