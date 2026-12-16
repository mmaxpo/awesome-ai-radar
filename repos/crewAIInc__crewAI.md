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
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2023-10-27 |
| 📦 **Latest release** | [1.15.52](https://github.com/crewAIInc/crewAI/releases/tag/1.15.52) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 306.9 MB |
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
| 2026-12-15 | [fix(rag): skip pull requests before limiting GithubLoader issues (#10…](https://github.com/crewAIInc/crewAI/commit/17a3510d6b7d180f4148200ae7d33549e695006f) | hemv-857 |
| 2026-12-15 | [fix(llm): preserve None return values in _finish_tool_execution (#10636)](https://github.com/crewAIInc/crewAI/commit/52d85cbefa23d110c916d0249dd078a9d422001c) | kapilrc |
| 2026-12-15 | [fix(rag): strip UTF-8 BOM in CSV and inline JSON loaders (#10618)](https://github.com/crewAIInc/crewAI/commit/64b8e4e5dd85963d5be0e947cd3d4bc1e71113fb) | surlymochan |
| 2026-12-15 | [fix(tools): exclude output archive from itself in FileCompressorTool …](https://github.com/crewAIInc/crewAI/commit/2d08b624d9a47a1d6922e75a0c3b4f6a9732790f) | surlymochan |
| 2026-12-15 | [fix(linkup): make the structured output type usable (#9965)](https://github.com/crewAIInc/crewAI/commit/b5e7cf1d759cdd862ed4be5343c0622027018a08) | Kiko0301 |
| 2026-12-15 | [fix(llm): use api_base as the endpoint for openai-compatible provider…](https://github.com/crewAIInc/crewAI/commit/493fcb787cd9269f6fd56384119b4146cf0de936) | MaiAditya |
| 2026-12-15 | [fix(tools): raise on HTTP errors in WebPageLoader instead of ingestin…](https://github.com/crewAIInc/crewAI/commit/37fd121820fa86e108120db0b6fcbc5e6abc719b) | surlymochan |
| 2026-12-15 | [fix(tools): keep ArxivPaperTool PDF filenames within the 255-byte lim…](https://github.com/crewAIInc/crewAI/commit/3ba6a494505b5ac4269630db1ea954274344dd00) | surlymochan |
| 2026-12-15 | [fix(rag): decode percent-encoded credentials in MySQL/Postgres loader…](https://github.com/crewAIInc/crewAI/commit/03a9d4a57bd6ad54e529d0de1a3b0e3145999046) | surlymochan |
| 2026-12-15 | [fix(cli): treat a non-UTF-8 provider cache as a cache miss (#10546)](https://github.com/crewAIInc/crewAI/commit/655cb05be1a103bc8f63d25969994b55c02407ea) | lyx516 |

[See all commits ↗](https://github.com/crewAIInc/crewAI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crewAIInc/crewAI.git
```
