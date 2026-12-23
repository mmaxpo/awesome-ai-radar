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
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.54](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 310.6 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.54](https://github.com/crewAIInc/crewAI/releases/tag/1.15.54)
<sub>2026-12-19 · 4d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix import of crewai and crewai-tools on a default install
> **Documentation**
> - Update snapshot and changelog for v1.15.53
> **Contributors**
> …

### [1.15.53](https://github.com/crewAIInc/crewAI/releases/tag/1.15.53)
<sub>2026-12-18 · 4d ago</sub>

> **What's Changed**
> **Features**
> - Add optional `openpyxl` support for CrewAI.
> - Add optional `pdfplumber` support for CrewAI.
> - Move `instructor` into the CrewAI `litellm` extra.
> - Resume conversational checkpoints as conversations.
> …

### [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52)
<sub>2026-12-11 · 11d ago</sub>

> **What's Changed**
> **Features**
> - Add native async execution to JevDecisionTool
> - Wire notebooks into rag data type discovery
> - Graduate conversational agents and agent projects from experimental
> - Add decision predicate guardrail
> …

### [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51)
<sub>2026-12-08 · 14d ago</sub>

> **What's Changed**
> **Features**
> - Add paginated read-only sqlite state history.
> **Bug Fixes**
> - Fix usage of provider-qualified catalog windows for OpenAI-compatible providers.
> - Fix separation of arxiv results with the rule.
> …

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 18d ago</sub>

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
| 2026-12-23 | [feat(agent): strengthen the standalone kickoff loop (#11281)](https://github.com/crewAIInc/crewAI/commit/c9beff7a94e96fb305b37160ff6e1690f9787abf) | lorenzejay |
| 2026-12-23 | [perf(agent): open the model connection when a chat starts (#11198)](https://github.com/crewAIInc/crewAI/commit/787e76622bab063a5aa1f1490ec91e5739ed1714) | lorenzejay |
| 2026-12-23 | [fix(cli): end crewai run promptly when the chat quits mid-turn (#11206)](https://github.com/crewAIInc/crewAI/commit/918a3da4b40f088cad0671c721a904a13fe445ec) | lorenzejay |
| 2026-12-23 | [feat(cli): show how long a chat turn has been waiting in the TUI (#11…](https://github.com/crewAIInc/crewAI/commit/1715072b5e1e886456b86afe9d959675178dad3a) | lorenzejay |
| 2026-12-23 | [perf(cli): redraw only what changed in the chat TUI (#11199)](https://github.com/crewAIInc/crewAI/commit/8190bca1c90acf40bb634a02a61b76f1a7422197) | lorenzejay |
| 2026-12-23 | [fix(deps): raise pypdf to 7.2 and wcmatch to 13 for new advisories (#…](https://github.com/crewAIInc/crewAI/commit/16c082bafa2a281f9ed9101bf49a1b71f3f9f004) | lorenzejay |
| 2026-12-22 | [perf(mcp): list an agent's mcp servers at once instead of one by one …](https://github.com/crewAIInc/crewAI/commit/637b78ac1b338b1c91bd442c3ebe0164cdb6091a) | joaomdmoura |
| 2026-12-22 | [fix(telemetry): carry each task's declared templates on its spans (#1…](https://github.com/crewAIInc/crewAI/commit/0a5b1bad5a4eece99d6e1c5b3ecba3bf2f727c20) | alexmarchenko-crewai |
| 2026-12-22 | [perf(llms): skip the token count request when a prompt cannot overflo…](https://github.com/crewAIInc/crewAI/commit/052f43e4652c866d9963f3e87cebce0b5d50ec87) | RaghavChamadiya |
| 2026-12-22 | [perf(agent): summarize a long chat once instead of on every turn (#11…](https://github.com/crewAIInc/crewAI/commit/b018de01882d9ddd6cd820e946cd729afd4cd7d7) | lorenzejay |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
