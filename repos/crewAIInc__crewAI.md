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
| ⭐ **Stars** | 61.5k |
| 🍴 **Forks** | 9.4k |
| 🐞 **Open issues + PRs** | [1.4k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.49](https://github.com/crewAIInc/crewAI/releases/tag/1.15.49) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 304.3 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.49](https://github.com/crewAIInc/crewAI/releases/tag/1.15.49)
<sub>2026-12-03 · today</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix agent to offer state tools only when the agent may change a field.
> - Fix RAG to parse BOM-prefixed XML bodies instead of reopening the source.
> - Fix tools to preserve empty Exa content option dictionaries.
> **Documentation**
> …

### [1.15.48](https://github.com/crewAIInc/crewAI/releases/tag/1.15.48)
<sub>2026-12-02 · yesterday</sub>

> **What's Changed**
> **Features**
> - Keep tool calls and results across conversational turns (#10026)
> - Pause a conversation turn for approval before listed tools run (#10030)
> - Let load_skill read a skill's reference files (#10029)
> - Sign each MCP HTTP request with an httpx.Auth (#10028)
> …

### [1.15.47](https://github.com/crewAIInc/crewAI/releases/tag/1.15.47)
<sub>2026-11-30 · 3d ago</sub>

> **What's Changed**
> **Documentation**
> - Update snapshot and changelog for v1.15.46
> **Other Changes**
> - Update litellm model catalog for v1.15.47
> **Contributors**
> …

### [1.15.46](https://github.com/crewAIInc/crewAI/releases/tag/1.15.46)
<sub>2026-11-30 · 3d ago</sub>

> **What's Changed**
> **Features**
> - Add Jev Choice decision tool
> - Create a temporary account when deploy or evals need a login
> - Answer human feedback in chat and skip classification for exact options
> - Give conversational agents a typed state
> …

### [1.15.45](https://github.com/crewAIInc/crewAI/releases/tag/1.15.45)
<sub>2026-11-24 · 10d ago</sub>

> **What's Changed**
> **Features**
> - Add ability to save HTML or markdown output as a PDF artifact.
> **Bug Fixes**
> - Fix dependency issue by bumping e2b for Python >=3.11 to pull patched wcmatch.
> - Wrap file-like inputs in `normalize_input_files`.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [fix(utilities): preserve any-value schemas in strict anyof/oneof (#8106)](https://github.com/crewAIInc/crewAI/commit/f313ddc8a404d24e3b7d73267cc2eebba340078d) | sallyw02 |
| 2026-12-04 | [fix(deps): require transformers>=5.17.0 (GHSA-x9r9-c232-4q39) (#10226)](https://github.com/crewAIInc/crewAI/commit/696b02536b781dd7502a4136140a160b2ac1b8d4) | iris-clawd |
| 2026-12-04 | [fix(tools): preserve legacy arxiv id prefixes in downloads (#10135)](https://github.com/crewAIInc/crewAI/commit/5c28cde6f7c540f588792dac0facb285d9ca4fa5) | Kiko0301 |
| 2026-12-03 | [[docs-freeze] docs: snapshot and changelog for v1.15.49 (#10216)](https://github.com/crewAIInc/crewAI/commit/dcd5f3c932c2540a717a87f0fe0f82619542a57c) | joaomdmoura |
| 2026-12-03 | [feat: bump versions to 1.15.49 (#10215)](https://github.com/crewAIInc/crewAI/commit/47d8ac241d3ee3cfe96caac415a17cb923feb813) | joaomdmoura |
| 2026-12-03 | [chore: update litellm model catalog for v1.15.49 (#10214)](https://github.com/crewAIInc/crewAI/commit/2595842933e49d8eecc26925a7397175681110c6) | joaomdmoura |
| 2026-12-03 | [fix(agent): offer state tools only when the agent may change a field …](https://github.com/crewAIInc/crewAI/commit/61a0d1efeb5133fc63ab4d2b86012ea7c7ba1213) | joaomdmoura |
| 2026-12-03 | [docs(mcp): have the signer example refuse a missing user (#10210)](https://github.com/crewAIInc/crewAI/commit/7dd1f25e1d46f9d1a9d812c915ee660ba230110b) | joaomdmoura |
| 2026-12-03 | [perf(tools): resolve an agent's platform apps in one request (#10193)](https://github.com/crewAIInc/crewAI/commit/8035b21754fb72da3485aeef6d49958c6bda65e2) | joaomdmoura |
| 2026-12-03 | [fix(rag): parse BOM-prefixed XML bodies instead of reopening the sour…](https://github.com/crewAIInc/crewAI/commit/7f2e10a9a9011e212a72b945176d762a86151b82) | Kiko0301 |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
