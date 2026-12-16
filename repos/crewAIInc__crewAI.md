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
| ⭐ **Stars** | 61.9k |
| 🍴 **Forks** | 9.5k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 307.0 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52)
<sub>2026-12-11 · 4d ago</sub>

> **What's Changed**
> **Features**
> - Add native async execution to JevDecisionTool
> - Wire notebooks into rag data type discovery
> - Graduate conversational agents and agent projects from experimental
> - Add decision predicate guardrail
> …

### [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51)
<sub>2026-12-08 · 7d ago</sub>

> **What's Changed**
> **Features**
> - Add paginated read-only sqlite state history.
> **Bug Fixes**
> - Fix usage of provider-qualified catalog windows for OpenAI-compatible providers.
> - Fix separation of arxiv results with the rule.
> …

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 11d ago</sub>

> **What's Changed**
> **Features**
> - Add approval stand-in to specify reason for resumed call
> **Bug Fixes**
> - Fix preservation of any-value schemas in strict anyof/oneof
> - Fix preservation of legacy arxiv ID prefixes in downloads
> …

### [1.15.49](https://github.com/crewAIInc/crewAI/releases/tag/1.15.49)
<sub>2026-12-03 · 12d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix agent to offer state tools only when the agent may change a field.
> - Fix RAG to parse BOM-prefixed XML bodies instead of reopening the source.
> - Fix tools to preserve empty Exa content option dictionaries.
> **Documentation**
> …

### [1.15.48](https://github.com/crewAIInc/crewAI/releases/tag/1.15.48)
<sub>2026-12-02 · 13d ago</sub>

> **What's Changed**
> **Features**
> - Keep tool calls and results across conversational turns (#10026)
> - Pause a conversation turn for approval before listed tools run (#10030)
> - Let load_skill read a skill's reference files (#10029)
> - Sign each MCP HTTP request with an httpx.Auth (#10028)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [docs(mcp): clarify per-call connections for mcps (#10742)](https://github.com/crewAIInc/crewAI/commit/34aac81d8c82e417700406021953b6ef5e70ef69) | Jyotiraditya21-bug |
| 2026-12-16 | [fix(tools): accept Shorts and live URLs in YoutubeVideoLoader (#10707)](https://github.com/crewAIInc/crewAI/commit/4812553900fb6402ba56589b421df72e46888783) | surlymochan |
| 2026-12-16 | [fix(tools): keep same-site absolute nav links in DocsSiteLoader (#10726)](https://github.com/crewAIInc/crewAI/commit/94f1c7ceaefbfd6ae89a7cf0b5d05927058e30aa) | surlymochan |
| 2026-12-16 | [fix(gemini): preserve exception cause on SDK errors (#10720) (#10724)](https://github.com/crewAIInc/crewAI/commit/af50b1e5abe8b763ffb9d07d945a5fddf007c65f) | wangentong50-cmyk |
| 2026-12-16 | [fix(memory): use explicit embedding batch emptiness check (#10340)](https://github.com/crewAIInc/crewAI/commit/1a07a932598feb87814bfb23dffe9d8a50134832) | suhasagg |
| 2026-12-16 | [fix(tools): reject negative max_files in DirectoryLoader (#10728)](https://github.com/crewAIInc/crewAI/commit/c2c6202180e5b37c7cd3d6794ecc38cc4c82b437) | surlymochan |
| 2026-12-16 | [fix(tools): strip UTF-8 BOM in TextFileLoader (#10686)](https://github.com/crewAIInc/crewAI/commit/2849d57a9c0304fe30c67cfc126d08b60f0445d1) | surlymochan |
| 2026-12-16 | [Fix outdated `ComposioProvider` in Python example (composiotool.mdx) …](https://github.com/crewAIInc/crewAI/commit/77f19c914c637fb983ea966b517192a37e74669d) | askhanatgithub |
| 2026-12-16 | [fix(bedrock): preserve signed and decimal values in markdown list rec…](https://github.com/crewAIInc/crewAI/commit/21eed535f2440b99a0ba53157e2368dd6402f540) | wangentong50-cmyk |
| 2026-12-16 | [fix(tools): only treat http(s) sources as URLs in SourceContent (#10730)](https://github.com/crewAIInc/crewAI/commit/760e17f51ba15d204cb65f6c7e369e0309f595e7) | surlymochan |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
