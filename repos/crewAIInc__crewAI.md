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
| ⭐ **Stars** | 61.8k |
| 🍴 **Forks** | 9.5k |
| 🐞 **Open issues + PRs** | [1.5k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-12 (yesterday) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 306.0 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52)
<sub>2026-12-11 · 2d ago</sub>

> **What's Changed**
> **Features**
> - Add native async execution to JevDecisionTool
> - Wire notebooks into rag data type discovery
> - Graduate conversational agents and agent projects from experimental
> - Add decision predicate guardrail
> …

### [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51)
<sub>2026-12-08 · 4d ago</sub>

> **What's Changed**
> **Features**
> - Add paginated read-only sqlite state history.
> **Bug Fixes**
> - Fix usage of provider-qualified catalog windows for OpenAI-compatible providers.
> - Fix separation of arxiv results with the rule.
> …

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 8d ago</sub>

> **What's Changed**
> **Features**
> - Add approval stand-in to specify reason for resumed call
> **Bug Fixes**
> - Fix preservation of any-value schemas in strict anyof/oneof
> - Fix preservation of legacy arxiv ID prefixes in downloads
> …

### [1.15.49](https://github.com/crewAIInc/crewAI/releases/tag/1.15.49)
<sub>2026-12-03 · 9d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix agent to offer state tools only when the agent may change a field.
> - Fix RAG to parse BOM-prefixed XML bodies instead of reopening the source.
> - Fix tools to preserve empty Exa content option dictionaries.
> **Documentation**
> …

### [1.15.48](https://github.com/crewAIInc/crewAI/releases/tag/1.15.48)
<sub>2026-12-02 · 11d ago</sub>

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
| 2026-12-12 | [refactor(cli): deduplicate read-only query in flow state CLI (#10459)](https://github.com/crewAIInc/crewAI/commit/a3bed5bab0c9905644b5e0bd63b1ab06cf0bb150) | sallyw02 |
| 2026-12-11 | [[docs-freeze] docs: snapshot and changelog for v1.15.52 (#10458)](https://github.com/crewAIInc/crewAI/commit/a9ede40f0bf3a2be53fb946dee2a100f8e9e0340) | Vidit-Ostwal |
| 2026-12-11 | [feat: bump versions to 1.15.52 (#10455)](https://github.com/crewAIInc/crewAI/commit/df497dee4a604f4e03c3d809f9d476ce201c57e6) | Vidit-Ostwal |
| 2026-12-11 | [chore: update litellm model catalog for v1.15.52 (#10454)](https://github.com/crewAIInc/crewAI/commit/a119d3633990c888944731bc49172da543acd7f9) | Vidit-Ostwal |
| 2026-12-11 | [fix(flow): start a new conversation session from its own state (#10452)](https://github.com/crewAIInc/crewAI/commit/b6f79f24e7693c16eeae50225f3e595815110cf4) | lorenzejay |
| 2026-12-11 | [fix(cli): treat a non-UTF-8 eval config as absent, not fatal (#10419)](https://github.com/crewAIInc/crewAI/commit/965fd7fc8a839d7e9cf504c7ef7128d248f98af5) | Kiko0301 |
| 2026-12-11 | [feat(tools): wire notebooks into rag data type discovery (#9481)](https://github.com/crewAIInc/crewAI/commit/5eddbe1619b433388ecb6d65440803d63cc486ec) | AustinCLieu |
| 2026-12-11 | [fix(tools): count each ReAct tool call once toward max_usage_count (#…](https://github.com/crewAIInc/crewAI/commit/998c77b28825d1dce613b15820fcb3f02a6b2f57) | adityasingh2400 |
| 2026-12-11 | [feat(tools): add native async execution to JevDecisionTool (#8123) (#…](https://github.com/crewAIInc/crewAI/commit/577a09f41ae7ae922572a032ce6ecb055f992b8b) | YAfe27 |
| 2026-12-11 | [refactor(files): deduplicate cache-only removal in upload cleanup (#1…](https://github.com/crewAIInc/crewAI/commit/52eef7a1600ef13f6329797d4870d43feee6588c) | sallyw02 |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
