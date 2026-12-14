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
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/crewAIInc/crewAI/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `ai-agents` `llms` `aiagentframework` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 306.7 MB |
| 🌐 **Website** | https://crewai.com |

## 📦 Recent releases

### [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52)
<sub>2026-12-11 · 3d ago</sub>

> **What's Changed**
> **Features**
> - Add native async execution to JevDecisionTool
> - Wire notebooks into rag data type discovery
> - Graduate conversational agents and agent projects from experimental
> - Add decision predicate guardrail
> …

### [1.15.51](https://github.com/crewAIInc/crewAI/releases/tag/1.15.51)
<sub>2026-12-08 · 6d ago</sub>

> **What's Changed**
> **Features**
> - Add paginated read-only sqlite state history.
> **Bug Fixes**
> - Fix usage of provider-qualified catalog windows for OpenAI-compatible providers.
> - Fix separation of arxiv results with the rule.
> …

### [1.15.50](https://github.com/crewAIInc/crewAI/releases/tag/1.15.50)
<sub>2026-12-04 · 10d ago</sub>

> **What's Changed**
> **Features**
> - Add approval stand-in to specify reason for resumed call
> **Bug Fixes**
> - Fix preservation of any-value schemas in strict anyof/oneof
> - Fix preservation of legacy arxiv ID prefixes in downloads
> …

### [1.15.49](https://github.com/crewAIInc/crewAI/releases/tag/1.15.49)
<sub>2026-12-03 · 10d ago</sub>

> **What's Changed**
> **Bug Fixes**
> - Fix agent to offer state tools only when the agent may change a field.
> - Fix RAG to parse BOM-prefixed XML bodies instead of reopening the source.
> - Fix tools to preserve empty Exa content option dictionaries.
> **Documentation**
> …

### [1.15.48](https://github.com/crewAIInc/crewAI/releases/tag/1.15.48)
<sub>2026-12-02 · 12d ago</sub>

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
| 2026-12-14 | [fix(ci): close PRs whose linked issues were closed as not planned (#1…](https://github.com/crewAIInc/crewAI/commit/f80a0fc2ef2704db64432ff11b74a7ee33db0915) | Vidit-Ostwal |
| 2026-12-14 | [ci: add manual backfill trigger to ftc-require-issue (#10547)](https://github.com/crewAIInc/crewAI/commit/51379b1754376a43238dc6c8d7c4a823594d3dcb) | Vidit-Ostwal |
| 2026-12-14 | [ci: only run agents-md-eval for organization members (#10534)](https://github.com/crewAIInc/crewAI/commit/9354e94c537b973e105767151090937d0f1ea302) | Vidit-Ostwal |
| 2026-12-14 | [fix(rag): split Chinese and Japanese text at full-width sentence ends…](https://github.com/crewAIInc/crewAI/commit/c96c9b5b9fa530a26f490731e6b42833870de48d) | RionHwang0 |
| 2026-12-14 | [test: cover drive-relative output_file inputs and no_proxy domains an…](https://github.com/crewAIInc/crewAI/commit/021a13ec67f966b6563d84a87e7d1c87a3794d23) | rahulpurohit789 |
| 2026-12-14 | [fix(core): handle UnicodeDecodeError in get_project_id and get_or_cre…](https://github.com/crewAIInc/crewAI/commit/c2171c45c6563750ff72161cd040d9c067477164) | dhruvmakhija2006-tech |
| 2026-12-14 | [fix(cli): treat non-UTF-8 token and cache files as unreadable (#10479)](https://github.com/crewAIInc/crewAI/commit/a1bd85fb381d186cdec14f643b8fe85563edc559) | jimmyallinai |
| 2026-12-14 | [fix(openai): send stop sequences on Chat Completions requests (#10522)](https://github.com/crewAIInc/crewAI/commit/1c64339a6cfdef21a8c05f3bb9dc7e46a66c7322) | abhishekacharya200 |
| 2026-12-12 | [refactor(cli): deduplicate read-only query in flow state CLI (#10459)](https://github.com/crewAIInc/crewAI/commit/a3bed5bab0c9905644b5e0bd63b1ab06cf0bb150) | sallyw02 |
| 2026-12-11 | [[docs-freeze] docs: snapshot and changelog for v1.15.52 (#10458)](https://github.com/crewAIInc/crewAI/commit/a9ede40f0bf3a2be53fb946dee2a100f8e9e0340) | Vidit-Ostwal |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
