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
| ⭐ **Stars** | 62.2k |
| 🍴 **Forks** | 9.6k |
| 🐞 **Open issues + PRs** | [1.7k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.54](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 314.1 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.54](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54)
<sub>2026-12-19 · 5d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix import of crewai and crewai-tools on a default install
> **Documentation**
> - Update snapshot and changelog for v1.15.53
> **Contributors**
> …

### [1.15.53](https://github.com/crewAIInc/crewAI/releases/tag/1.15.53)
<sub>2026-12-18 · 5d ago</sub>

> **What's Changed**
> **Features**
> - Add optional `openpyxl` support for CrewAI.
> - Add optional `pdfplumber` support for CrewAI.
> - Move `instructor` into the CrewAI `litellm` extra.
> - Resume conversational checkpoints as conversations.
> …

### [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52)
<sub>2026-12-11 · 12d ago</sub>

> **What's Changed**
> **Features**
> - Add native async execution to JevDecisionTool
> - Wire notebooks into rag data type discovery
> - Graduate conversational agents and agent projects from experimental
> - Add decision predicate guardrail
> …

### [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51)
<sub>2026-12-08 · 15d ago</sub>

> **What's Changed**
> **Features**
> - Add paginated read-only sqlite state history.
> **Bug Fixes**
> - Fix usage of provider-qualified catalog windows for OpenAI-compatible providers.
> - Fix separation of arxiv results with the rule.
> …

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 19d ago</sub>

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
| 2026-12-24 | [fix(files): fetch FileUrl and spreadsheet URLs through the SSRF guard…](https://github.com/crewAIInc/crewAI/commit/80b769d746105c3d593f7cdc0c94446d626dbb5e) | Vidit-Ostwal |
| 2026-12-24 | [refactor(security): move the SSRF guard to crewai-core and refuse hid…](https://github.com/crewAIInc/crewAI/commit/aa61ef80ff431274559eaf68f0c7169af2d37e60) | Vidit-Ostwal |
| 2026-12-24 | [fix(checkpoint): keep keys of tools and MCP servers out of checkpoint…](https://github.com/crewAIInc/crewAI/commit/31d70eca25f8a16fd649f126cf851bac710ca2ba) | joaomdmoura |
| 2026-12-24 | [fix(a2a): check audience and issuer when introspecting oauth2 tokens …](https://github.com/crewAIInc/crewAI/commit/5b99b514926a70d625f3e238bf5bd8b31a472d06) | joaomdmoura |
| 2026-12-24 | [docs: match the login, telemetry and install docs to recent changes (…](https://github.com/crewAIInc/crewAI/commit/53b9132233724d12cae70ac7db1f203e5eb5ba45) | joaomdmoura |
| 2026-12-24 | [feat(skills): let an agent read the files of an always-on skill (#11353)](https://github.com/crewAIInc/crewAI/commit/8a8468d9ff91364cafe6c19bd300ce354485125e) | joaomdmoura |
| 2026-12-24 | [fix: keep runs that share an agent apart (#11355)](https://github.com/crewAIInc/crewAI/commit/249760c22a9e72ab55e9adcd783a48d377b08f4a) | joaomdmoura |
| 2026-12-23 | [feat: reasoning_effort works for GPT-6 Luna when it uses tools (#11318)](https://github.com/crewAIInc/crewAI/commit/531fb176af6a1b844271a4b83f877ac8bb4ce5d9) | joaomdmoura |
| 2026-12-23 | [fix(agent): log no second error when a timed-out kickoff stops (#11352)](https://github.com/crewAIInc/crewAI/commit/97ad500ab6b59f5d5fddded349e1c56b35608789) | joaomdmoura |
| 2026-12-23 | [feat(agent): pick a model for each run from several (#11317)](https://github.com/crewAIInc/crewAI/commit/093f1b9449cb5d84badc9ebde5ef46592e0cfd86) | joaomdmoura |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
