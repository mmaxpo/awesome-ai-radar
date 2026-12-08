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
| ⭐ **Stars** | 61.6k |
| 🍴 **Forks** | 9.4k |
| 🐞 **Open issues + PRs** | [1.5k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 305.0 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 3d ago</sub>

> **What's Changed**
> **Features**
> - Add approval stand-in to specify reason for resumed call
> **Bug Fixes**
> - Fix preservation of any-value schemas in strict anyof/oneof
> - Fix preservation of legacy arxiv ID prefixes in downloads
> …

### [1.15.49](https://github.com/crewAIInc/crewAI/releases/tag/1.15.49)
<sub>2026-12-03 · 4d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix agent to offer state tools only when the agent may change a field.
> - Fix RAG to parse BOM-prefixed XML bodies instead of reopening the source.
> - Fix tools to preserve empty Exa content option dictionaries.
> **Documentation**
> …

### [1.15.48](https://github.com/crewAIInc/crewAI/releases/tag/1.15.48)
<sub>2026-12-02 · 5d ago</sub>

> **What's Changed**
> **Features**
> - Keep tool calls and results across conversational turns (#10026)
> - Pause a conversation turn for approval before listed tools run (#10030)
> - Let load_skill read a skill's reference files (#10029)
> - Sign each MCP HTTP request with an httpx.Auth (#10028)
> …

### [1.15.47](https://github.com/crewAIInc/crewAI/releases/tag/1.15.47)
<sub>2026-11-30 · 8d ago</sub>

> **What's Changed**
> **Documentation**
> - Update snapshot and changelog for v1.15.46
> **Other Changes**
> - Update litellm model catalog for v1.15.47
> **Contributors**
> …

### [1.15.46](https://github.com/crewAIInc/crewAI/releases/tag/1.15.46)
<sub>2026-11-30 · 8d ago</sub>

> **What's Changed**
> **Features**
> - Add Jev Choice decision tool
> - Create a temporary account when deploy or evals need a login
> - Answer human feedback in chat and skip classification for exact options
> - Give conversational agents a typed state
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [fix(llm): use provider-qualified catalog windows for OpenAI-compatibl…](https://github.com/crewAIInc/crewAI/commit/f754383446c4e07b7703e7172db220f9be26dc22) | Raghucharan16 |
| 2026-12-08 | [fix(tools): separate arxiv results with the rule (#10286) (#10287)](https://github.com/crewAIInc/crewAI/commit/0abe67d9df6283558f98f9385daaa6414bbd43e7) | AustinCLieu |
| 2026-12-08 | [fix(crewai-core): treat non-UTF-8 eval token file as no evaluation pe…](https://github.com/crewAIInc/crewAI/commit/a869086bf54c50fcd7bc01172e09a1c2f4f39107) | Kiko0301 |
| 2026-12-08 | [fix(crewai-tools): separate Serply query string with a question mark …](https://github.com/crewAIInc/crewAI/commit/57ce9037e0991547bf5e1658489f09b47ca68a74) | Kiko0301 |
| 2026-12-08 | [fix(crewai-core): treat non-UTF-8 user data file as corrupt, not fata…](https://github.com/crewAIInc/crewAI/commit/b8d7d97ce7b51b9e38db8728feceb0e6a07cdb69) | Kiko0301 |
| 2026-12-08 | [fix(tools): let Linkup, Scrapfly and Invoke Automation tools take Bas…](https://github.com/crewAIInc/crewAI/commit/6dc4b2efaf2f37a6e313f2b8dbe292e6dae3658d) | cyb3r-vishal |
| 2026-12-07 | [feat(flow): add paginated read-only sqlite state history (#8253)](https://github.com/crewAIInc/crewAI/commit/a6e24e13cfd66267072fb2b863f522d2dfdfb029) | Jiaming07 |
| 2026-12-07 | [fix(deps): bump filelock floor to 4.3.0 for GHSA advisories (#10294)](https://github.com/crewAIInc/crewAI/commit/c0256a0918632a8ca484d382f9ca5ba739f5ae91) | Vidit-Ostwal |
| 2026-12-07 | [ci: overwrite test durations cache under a fixed key (#9973)](https://github.com/crewAIInc/crewAI/commit/a1628671e92d2983f8636532f59e6c95e4574665) | Vidit-Ostwal |
| 2026-12-04 | [[docs-freeze] docs: snapshot and changelog for v1.15.50 (#10244)](https://github.com/crewAIInc/crewAI/commit/4a8b2e56c9d81348f1cfc2eea899eb3e6c079946) | joaomdmoura |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
