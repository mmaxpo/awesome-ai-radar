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
| ⭐ **Stars** | 61.7k |
| 🍴 **Forks** | 9.5k |
| 🐞 **Open issues + PRs** | [1.5k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 305.6 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51)
<sub>2026-12-08 · yesterday</sub>

> **What's Changed**
> **Features**
> - Add paginated read-only sqlite state history.
> **Bug Fixes**
> - Fix usage of provider-qualified catalog windows for OpenAI-compatible providers.
> - Fix separation of arxiv results with the rule.
> …

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 5d ago</sub>

> **What's Changed**
> **Features**
> - Add approval stand-in to specify reason for resumed call
> **Bug Fixes**
> - Fix preservation of any-value schemas in strict anyof/oneof
> - Fix preservation of legacy arxiv ID prefixes in downloads
> …

### [1.15.49](https://github.com/crewAIInc/crewAI/releases/tag/1.15.49)
<sub>2026-12-03 · 6d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix agent to offer state tools only when the agent may change a field.
> - Fix RAG to parse BOM-prefixed XML bodies instead of reopening the source.
> - Fix tools to preserve empty Exa content option dictionaries.
> **Documentation**
> …

### [1.15.48](https://github.com/crewAIInc/crewAI/releases/tag/1.15.48)
<sub>2026-12-02 · 8d ago</sub>

> **What's Changed**
> **Features**
> - Keep tool calls and results across conversational turns (#10026)
> - Pause a conversation turn for approval before listed tools run (#10030)
> - Let load_skill read a skill's reference files (#10029)
> - Sign each MCP HTTP request with an httpx.Auth (#10028)
> …

### [1.15.47](https://github.com/crewAIInc/crewAI/releases/tag/1.15.47)
<sub>2026-11-30 · 10d ago</sub>

> **What's Changed**
> **Documentation**
> - Update snapshot and changelog for v1.15.46
> **Other Changes**
> - Update litellm model catalog for v1.15.47
> **Contributors**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [fix: read_file returns text for Word, Excel and mislabelled text file…](https://github.com/crewAIInc/crewAI/commit/870274cc8a623f98a349ad558b8652a14fc4b327) | joaomdmoura |
| 2026-12-10 | [fix: give a standalone Agent read_file for files its model can't take…](https://github.com/crewAIInc/crewAI/commit/574aea425967b742a330841a1a0d6d5ec9596612) | joaomdmoura |
| 2026-12-10 | [feat(cli): add `crewai flow states` to list a flow's persisted states…](https://github.com/crewAIInc/crewAI/commit/809e15d457b150019cd1da9bd325cc058d45892f) | namupta-max |
| 2026-12-10 | [test(llms): extend shared message contracts to Gemini (#8433)](https://github.com/crewAIInc/crewAI/commit/72898c76decf1dd5bbd5da71aa3127c9688452a8) | Bmohmand |
| 2026-12-10 | [feat(tools): add Jev Score questions (#9273)](https://github.com/crewAIInc/crewAI/commit/ea9f7bf01c2f80c476854e947ae075a8e2fc3198) | chang-amy |
| 2026-12-10 | [fix: preserve cleanup state and propagate flow memory reset failures …](https://github.com/crewAIInc/crewAI/commit/1c9cff854579b32e6a77c851b3de68d9025e6b20) | alanisnc |
| 2026-12-10 | [feat(tools): read a base url for serper, brave, serply and tavily fro…](https://github.com/crewAIInc/crewAI/commit/e0076646376281f231d02083456ef1de561fa272) | joaomdmoura |
| 2026-12-09 | [fix(tools): honor an HTML page's meta charset in URLReadTool (#10285)](https://github.com/crewAIInc/crewAI/commit/0741af69da8735a3f342e7140cd6b17f0dd771c2) | willnhansen |
| 2026-12-09 | [feat(tools): add confidence-aware route selector for Jev Choice resul…](https://github.com/crewAIInc/crewAI/commit/df681e69b17135a86febc0c9fee1792434e02f1a) | Rosman-Carino |
| 2026-12-09 | [feat(openai): add hosted tool search with async tool execution on Res…](https://github.com/crewAIInc/crewAI/commit/cd0d0f54cffc2af3cb5dab38dcee2062174d3bf2) | Jiaming07 |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
