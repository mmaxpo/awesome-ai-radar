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
| ⭐ **Stars** | 62.5k |
| 🍴 **Forks** | 9.7k |
| 🐞 **Open issues + PRs** | [2.1k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.56](https://github.com/crewAIInc/crewAI/releases/tag/1.15.56) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 311.5 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.56](https://github.com/crewAIInc/crewAI/releases/tag/1.15.56)
<sub>2026-12-27 · 4d ago</sub>

> **What's Changed**
> **Features**
> - Add model notes under LLM list items.
> - Add individual settings for models in the LLM object.
> **Bug Fixes**
> - Fix project files from replacing NumPy and other libraries during deployment checks.
> …

### [1.15.55](https://github.com/crewAIInc/crewAI/releases/tag/1.15.55)
<sub>2026-12-26 · 5d ago</sub>

> **What's Changed**
> **Features**
> - Add XLSXSearchTool for semantic search over Excel files
> - Implement reasoning_effort for GPT-6 Luna when it uses tools
> - Strengthen the standalone kickoff loop for agents
> - Allow agents to read the files of an always-on skill
> …

### [1.15.54](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54)
<sub>2026-12-19 · 13d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix import of crewai and crewai-tools on a default install
> **Documentation**
> - Update snapshot and changelog for v1.15.53
> **Contributors**
> …

### [1.15.53](https://github.com/crewAIInc/crewAI/releases/tag/1.15.53)
<sub>2026-12-18 · 13d ago</sub>

> **What's Changed**
> **Features**
> - Add optional `openpyxl` support for CrewAI.
> - Add optional `pdfplumber` support for CrewAI.
> - Move `instructor` into the CrewAI `litellm` extra.
> - Resume conversational checkpoints as conversations.
> …

### [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52)
<sub>2026-12-11 · 20d ago</sub>

> **What's Changed**
> **Features**
> - Add native async execution to JevDecisionTool
> - Wire notebooks into rag data type discovery
> - Graduate conversational agents and agent projects from experimental
> - Add decision predicate guardrail
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [docs(agents): rework the agent docs and fix repeated approvals (#11803)](https://github.com/crewAIInc/crewAI/commit/ca3e1592bab1b6a84bafdd4319a1b00a934aec1c) | joaomdmoura |
| 2026-12-31 | [fix(openai): translate chat content parts for the Responses API (#11719)](https://github.com/crewAIInc/crewAI/commit/c31e61e119aa5bece18cea1ac2bb48c507c86621) | joaomdmoura |
| 2026-12-31 | [feat(agent): one short line first when a streamed chat turn will take…](https://github.com/crewAIInc/crewAI/commit/76a6d3079a72e6edfe90bb0da2b3d187cbe16bc3) | joaomdmoura |
| 2026-12-27 | [[docs-freeze] docs: snapshot and changelog for v1.15.56 (#11612)](https://github.com/crewAIInc/crewAI/commit/7122963e4f05905a6c9581f8669830f362b4c5a6) | joaomdmoura |
| 2026-12-27 | [feat: bump versions to 1.15.56 (#11611)](https://github.com/crewAIInc/crewAI/commit/908243fa4c1e1c163ea0d0a738a4b7924dca4bdb) | joaomdmoura |
| 2026-12-27 | [chore: update litellm model catalog for v1.15.56 (#11610)](https://github.com/crewAIInc/crewAI/commit/4e0b36a2a033406e00c3100364e643e55dc7cbda) | joaomdmoura |
| 2026-12-27 | [feat(agent): a model in an llm list can carry its note under when (#1…](https://github.com/crewAIInc/crewAI/commit/9c38bd96bf7eeb10bca6ea48ecc2f01ac47fc4df) | joaomdmoura |
| 2026-12-27 | [fix: keep project files from replacing numpy, and libraries in the de…](https://github.com/crewAIInc/crewAI/commit/3211fe28d465f32cafe4394e0be987a0fd4b9d93) | joaomdmoura |
| 2026-12-27 | [fix(schema): harden create_model_from_schema against untrusted schema…](https://github.com/crewAIInc/crewAI/commit/f8bfd4758d72a38bde4371687842bea724864f54) | Vidit-Ostwal |
| 2026-12-27 | [fix(tools): send the SeleniumScrapingTool cookie only to its own site…](https://github.com/crewAIInc/crewAI/commit/3376cf2a132dc282d399468b37966f17aec1d43a) | joaomdmoura |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
