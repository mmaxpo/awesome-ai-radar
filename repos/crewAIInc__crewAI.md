# crewAIInc/crewAI

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/crewAIInc/crewAI)

> Framework for orchestrating role-playing, autonomous AI agents. By fostering collaborative intelligence, CrewAI empowers agents to work together seamlessly, tackling complex tasks.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Role-based agent teams (crews) working on tasks |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 62.1k |
| 🍴 **Forks** | 9.6k |
| 🐞 **Open issues + PRs** | [1.6k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.54](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 311.2 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.54](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54)
<sub>2026-12-19 · 3d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix import of crewai and crewai-tools on a default install
> **Documentation**
> - Update snapshot and changelog for v1.15.53
> **Contributors**
> …

### [1.15.53](https://github.com/crewAIInc/crewAI/releases/tag/1.15.53)
<sub>2026-12-18 · 3d ago</sub>

> **What's Changed**
> **Features**
> - Add optional `openpyxl` support for CrewAI.
> - Add optional `pdfplumber` support for CrewAI.
> - Move `instructor` into the CrewAI `litellm` extra.
> - Resume conversational checkpoints as conversations.
> …

### [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52)
<sub>2026-12-11 · 10d ago</sub>

> **What's Changed**
> **Features**
> - Add native async execution to JevDecisionTool
> - Wire notebooks into rag data type discovery
> - Graduate conversational agents and agent projects from experimental
> - Add decision predicate guardrail
> …

### [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51)
<sub>2026-12-08 · 13d ago</sub>

> **What's Changed**
> **Features**
> - Add paginated read-only sqlite state history.
> **Bug Fixes**
> - Fix usage of provider-qualified catalog windows for OpenAI-compatible providers.
> - Fix separation of arxiv results with the rule.
> …

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 17d ago</sub>

> **What's Changed**
> **Features**
> - Add approval stand-in to specify reason for resumed call
> **Bug Fixes**
> - Fix preservation of any-value schemas in strict anyof/oneof
> - Fix preservation of legacy arxiv ID prefixes in downloads
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [perf(llms): skip the token count request when a prompt cannot overflo…](https://github.com/crewAIInc/crewAI/commit/052f43e4652c866d9963f3e87cebce0b5d50ec87) | RaghavChamadiya |
| 2026-12-22 | [perf(agent): summarize a long chat once instead of on every turn (#11…](https://github.com/crewAIInc/crewAI/commit/b018de01882d9ddd6cd820e946cd729afd4cd7d7) | lorenzejay |
| 2026-12-22 | [chore(deps): ignore the pillow and transformers advisories that have …](https://github.com/crewAIInc/crewAI/commit/c776eaef8ba92a127e88e994bb2a64ba01674d0b) | joaomdmoura |
| 2026-12-22 | [perf(memory): build the storage backend on first use (#11216)](https://github.com/crewAIInc/crewAI/commit/dcc72a124dac5bf032b7118df920a3f99aa8891f) | joaomdmoura |
| 2026-12-22 | [fix(telemetry): stop double-counting turns and close attribution gaps…](https://github.com/crewAIInc/crewAI/commit/45e2e1ad8774d73451eed9a601de9f62cd87aea0) | lorenzejay |
| 2026-12-21 | [fix(llm): keep the provider's tool-call id when litellm streams (#11196)](https://github.com/crewAIInc/crewAI/commit/a7b3f5b4a6a3f4273de589673a02de897f443e54) | joaomdmoura |
| 2026-12-21 | [test: restore the event listener singleton after each test (#11213)](https://github.com/crewAIInc/crewAI/commit/5312b5788b2e3f9417e7c0873193a7e3e15d5c4e) | joaomdmoura |
| 2026-12-21 | [fix(anthropic): cache a turn's own tool results between calls (#11201)](https://github.com/crewAIInc/crewAI/commit/7a08501e1ef518c8a4ba15607549a28922d5ebcd) | joaomdmoura |
| 2026-12-21 | [fix(deps): require snowflake-connector-python 4.8.1 on Python 3.11+ (…](https://github.com/crewAIInc/crewAI/commit/7bab61803ebfac986faccfa87cbe8095ae33fab8) | joaomdmoura |
| 2026-12-21 | [fix(cli): don't write eval.jsonc from a broken run, and stamp the cri…](https://github.com/crewAIInc/crewAI/commit/d317b76f78e86e071d00c4f4f8b76932b851ada4) | alexmarchenko-crewai |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
