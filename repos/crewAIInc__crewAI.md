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
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 305.6 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 2d ago</sub>

> **What's Changed**
> **Features**
> - Add approval stand-in to specify reason for resumed call
> **Bug Fixes**
> - Fix preservation of any-value schemas in strict anyof/oneof
> - Fix preservation of legacy arxiv ID prefixes in downloads
> …

### [1.15.49](https://github.com/crewAIInc/crewAI/releases/tag/1.15.49)
<sub>2026-12-03 · 3d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix agent to offer state tools only when the agent may change a field.
> - Fix RAG to parse BOM-prefixed XML bodies instead of reopening the source.
> - Fix tools to preserve empty Exa content option dictionaries.
> **Documentation**
> …

### [1.15.48](https://github.com/crewAIInc/crewAI/releases/tag/1.15.48)
<sub>2026-12-02 · 4d ago</sub>

> **What's Changed**
> **Features**
> - Keep tool calls and results across conversational turns (#10026)
> - Pause a conversation turn for approval before listed tools run (#10030)
> - Let load_skill read a skill's reference files (#10029)
> - Sign each MCP HTTP request with an httpx.Auth (#10028)
> …

### [1.15.47](https://github.com/crewAIInc/crewAI/releases/tag/1.15.47)
<sub>2026-11-30 · 7d ago</sub>

> **What's Changed**
> **Documentation**
> - Update snapshot and changelog for v1.15.46
> **Other Changes**
> - Update litellm model catalog for v1.15.47
> **Contributors**
> …

### [1.15.46](https://github.com/crewAIInc/crewAI/releases/tag/1.15.46)
<sub>2026-11-30 · 7d ago</sub>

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
| 2026-12-07 | [ci: overwrite test durations cache under a fixed key (#9973)](https://github.com/crewAIInc/crewAI/commit/a1628671e92d2983f8636532f59e6c95e4574665) | Vidit-Ostwal |
| 2026-12-04 | [[docs-freeze] docs: snapshot and changelog for v1.15.50 (#10244)](https://github.com/crewAIInc/crewAI/commit/4a8b2e56c9d81348f1cfc2eea899eb3e6c079946) | joaomdmoura |
| 2026-12-04 | [feat: bump versions to 1.15.50 (#10243)](https://github.com/crewAIInc/crewAI/commit/6135386b113361990d805da7c49d592a25daa38c) | joaomdmoura |
| 2026-12-04 | [chore: update litellm model catalog for v1.15.50 (#10242)](https://github.com/crewAIInc/crewAI/commit/e77f36e1bb0fa8d5db0e52fe9ad5a54929fdd15a) | joaomdmoura |
| 2026-12-04 | [feat(tools): let an approval stand-in say what resumed its call (#10227)](https://github.com/crewAIInc/crewAI/commit/048ed2d563ef4f70936c07bb06e341d17e9cbc1b) | joaomdmoura |
| 2026-12-04 | [perf(agent): save a managed agent's state once per turn (#10234)](https://github.com/crewAIInc/crewAI/commit/e35890dd0ce28d21bf9d36aa70115891a08afaa6) | joaomdmoura |
| 2026-12-04 | [fix(utilities): preserve any-value schemas in strict anyof/oneof (#8106)](https://github.com/crewAIInc/crewAI/commit/f313ddc8a404d24e3b7d73267cc2eebba340078d) | sallyw02 |
| 2026-12-04 | [fix(deps): require transformers>=5.17.0 (GHSA-x9r9-c232-4q39) (#10226)](https://github.com/crewAIInc/crewAI/commit/696b02536b781dd7502a4136140a160b2ac1b8d4) | iris-clawd |
| 2026-12-04 | [fix(tools): preserve legacy arxiv id prefixes in downloads (#10135)](https://github.com/crewAIInc/crewAI/commit/5c28cde6f7c540f588792dac0facb285d9ca4fa5) | Kiko0301 |
| 2026-12-03 | [[docs-freeze] docs: snapshot and changelog for v1.15.49 (#10216)](https://github.com/crewAIInc/crewAI/commit/dcd5f3c932c2540a717a87f0fe0f82619542a57c) | joaomdmoura |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
