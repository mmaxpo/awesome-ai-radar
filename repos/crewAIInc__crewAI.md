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
| ⭐ **Stars** | 62.3k |
| 🍴 **Forks** | 9.7k |
| 🐞 **Open issues + PRs** | [1.9k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.55](https://github.com/crewAIInc/crewAI/releases/tag/1.15.55) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 311.4 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.55](https://github.com/crewAIInc/crewAI/releases/tag/1.15.55)
<sub>2026-12-26 · today</sub>

> **What's Changed**
> **Features**
> - Add XLSXSearchTool for semantic search over Excel files
> - Implement reasoning_effort for GPT-6 Luna when it uses tools
> - Strengthen the standalone kickoff loop for agents
> - Allow agents to read the files of an always-on skill
> …

### [1.15.54](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54)
<sub>2026-12-19 · 8d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix import of crewai and crewai-tools on a default install
> **Documentation**
> - Update snapshot and changelog for v1.15.53
> **Contributors**
> …

### [1.15.53](https://github.com/crewAIInc/crewAI/releases/tag/1.15.53)
<sub>2026-12-18 · 8d ago</sub>

> **What's Changed**
> **Features**
> - Add optional `openpyxl` support for CrewAI.
> - Add optional `pdfplumber` support for CrewAI.
> - Move `instructor` into the CrewAI `litellm` extra.
> - Resume conversational checkpoints as conversations.
> …

### [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52)
<sub>2026-12-11 · 15d ago</sub>

> **What's Changed**
> **Features**
> - Add native async execution to JevDecisionTool
> - Wire notebooks into rag data type discovery
> - Graduate conversational agents and agent projects from experimental
> - Add decision predicate guardrail
> …

### [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51)
<sub>2026-12-08 · 18d ago</sub>

> **What's Changed**
> **Features**
> - Add paginated read-only sqlite state history.
> **Bug Fixes**
> - Fix usage of provider-qualified catalog windows for OpenAI-compatible providers.
> - Fix separation of arxiv results with the rule.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [feat(agent): a model in an llm list can carry its note under when (#1…](https://github.com/crewAIInc/crewAI/commit/9c38bd96bf7eeb10bca6ea48ecc2f01ac47fc4df) | joaomdmoura |
| 2026-12-27 | [fix: keep project files from replacing numpy, and libraries in the de…](https://github.com/crewAIInc/crewAI/commit/3211fe28d465f32cafe4394e0be987a0fd4b9d93) | joaomdmoura |
| 2026-12-27 | [fix(schema): harden create_model_from_schema against untrusted schema…](https://github.com/crewAIInc/crewAI/commit/f8bfd4758d72a38bde4371687842bea724864f54) | Vidit-Ostwal |
| 2026-12-27 | [fix(tools): send the SeleniumScrapingTool cookie only to its own site…](https://github.com/crewAIInc/crewAI/commit/3376cf2a132dc282d399468b37966f17aec1d43a) | joaomdmoura |
| 2026-12-27 | [feat(agent): a model in the llm object can have its own settings (#11…](https://github.com/crewAIInc/crewAI/commit/d9550449d269d6bad6c36ce68df1dbe9e4a3fd63) | joaomdmoura |
| 2026-12-27 | [fix(planning): a planned chat turn keeps its tool results and can use…](https://github.com/crewAIInc/crewAI/commit/ed94e8a8c205682965544f5edb6b35fb6fc097d9) | joaomdmoura |
| 2026-12-26 | [[docs-freeze] docs: snapshot and changelog for v1.15.55 (#11548)](https://github.com/crewAIInc/crewAI/commit/6927863361c29d8aee70bffd7865728af3f0c7e4) | joaomdmoura |
| 2026-12-26 | [feat: bump versions to 1.15.55 (#11546)](https://github.com/crewAIInc/crewAI/commit/47e929c59a4e6e8e9e3d0b28fc5d4f78b49651b5) | joaomdmoura |
| 2026-12-26 | [chore: update litellm model catalog for v1.15.55 (#11544)](https://github.com/crewAIInc/crewAI/commit/9968cae7a20460d11666b27abdcd57692b6d0310) | joaomdmoura |
| 2026-12-26 | [fix(memory): give a restored memory its model back (#11542)](https://github.com/crewAIInc/crewAI/commit/b41e71b01df24d7efa013e1f876e454bd8d64a51) | joaomdmoura |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
