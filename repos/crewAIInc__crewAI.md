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
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.54](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 309.0 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.54](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54)
<sub>2026-12-19 · 2d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix import of crewai and crewai-tools on a default install
> **Documentation**
> - Update snapshot and changelog for v1.15.53
> **Contributors**
> …

### [1.15.53](https://github.com/crewAIInc/crewAI/releases/tag/1.15.53)
<sub>2026-12-18 · 2d ago</sub>

> **What's Changed**
> **Features**
> - Add optional `openpyxl` support for CrewAI.
> - Add optional `pdfplumber` support for CrewAI.
> - Move `instructor` into the CrewAI `litellm` extra.
> - Resume conversational checkpoints as conversations.
> …

### [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52)
<sub>2026-12-11 · 9d ago</sub>

> **What's Changed**
> **Features**
> - Add native async execution to JevDecisionTool
> - Wire notebooks into rag data type discovery
> - Graduate conversational agents and agent projects from experimental
> - Add decision predicate guardrail
> …

### [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51)
<sub>2026-12-08 · 12d ago</sub>

> **What's Changed**
> **Features**
> - Add paginated read-only sqlite state history.
> **Bug Fixes**
> - Fix usage of provider-qualified catalog windows for OpenAI-compatible providers.
> - Fix separation of arxiv results with the rule.
> …

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 16d ago</sub>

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
| 2026-12-21 | [fix(cli): make Esc cancel arrow-key pickers on Windows (#11135)](https://github.com/crewAIInc/crewAI/commit/1371d6078524ca511ceba7a005d350cf4485b84c) | kunal8164705 |
| 2026-12-21 | [fix(skills): tolerate UTF-8 BOM in SKILL.md frontmatter (#11134)](https://github.com/crewAIInc/crewAI/commit/907ee599166859b03a7a7d5b489d20fae52dc55a) | surlymochan |
| 2026-12-21 | [fix(rag): validate VoyageAI retry/timeout/dimension limits (#11141)](https://github.com/crewAIInc/crewAI/commit/80577b60f859794ae614c753c976c7fa461ce537) | surlymochan |
| 2026-12-21 | [fix(openai): validate timeout/retry/token limits in OpenAICompletion …](https://github.com/crewAIInc/crewAI/commit/a06e543c863bae1dc739cb3d5da297f3dc1ec09d) | surlymochan |
| 2026-12-21 | [feat(agent): send older tool results as outlines the agent can reread…](https://github.com/crewAIInc/crewAI/commit/ca0239ef64f8ec7e21e86feb64bf361a6138e57f) | joaomdmoura |
| 2026-12-20 | [fix(agent): keep the tool calls that ran before an approval pause (#1…](https://github.com/crewAIInc/crewAI/commit/2bb1c263cc929d83139bf4935ed4142f838515e2) | joaomdmoura |
| 2026-12-20 | [fix(planning): give the planner and every step the conversation's sta…](https://github.com/crewAIInc/crewAI/commit/69359350b2240f8aaf08d02a8d53d22c40c1824a) | joaomdmoura |
| 2026-12-20 | [fix(planning): resume a turn after a tool approval without doing it a…](https://github.com/crewAIInc/crewAI/commit/6687883b81f76b42842bee618aa00f6f3dbe801e) | joaomdmoura |
| 2026-12-20 | [feat(telemetry): export spans with crewai's own otlp encoder (#11068)](https://github.com/crewAIInc/crewAI/commit/642b1ad6ab697e6fe321ab701262127451b77c0b) | joaomdmoura |
| 2026-12-20 | [feat(mcp): replace the mcp sdk with crewai's own client (#11059)](https://github.com/crewAIInc/crewAI/commit/256d92e1d581347f8e5c7e1cc4dc8e411a01df81) | joaomdmoura |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
