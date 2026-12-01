# infiniflow/ragflow

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/infiniflow/ragflow)

> RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Agent-native RAG engine with deep document understanding |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 95.0k |
| 🍴 **Forks** | 11.5k |
| 🐞 **Open issues + PRs** | [1.4k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 20% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 197.7 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 13c5024ed3f12b4eecb21253c24a588cd4e2e028 at 2026-12-01 13:18:45+00:00

### [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0)
<sub>2026-11-06 · 25d ago</sub>

> After three release candidates, we are pleased to announce the official release of RAGFlow 1.0, now ready for production. Built on a complete rewrite in Go, this release significantly reduces deployment and runtime overhead and introduces an all-new Agentic Chat experience. We encourage all users to upgrade for improved stability, performance, and question answering.
> **Highlights**
> - Rewritten in Go for lighter deployment: Docker images are approximately 10× smaller, and startup is approximately 10× faster.
> - Approximately 100× greater concurrency, with substantial improvements in query latency, memory usage, and document parsing speed.
> - All-new Agentic Chat: Enables multi-step reasoning and answers to complex questions through iterative retrieval, tool calls, and evidence sufficiency assessment.
> **Chat and Agents**
> …

### [v1.0.0-rc3](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0-rc3)
<sub>2026-10-30 · 1mo ago</sub>

> 1.0.0-rc3 is the third and final release candidate before the official v1.0.0 release. It fixes several issues found in rc2 and introduces new features and enhancements.
> **Key updates:**
> 1. Introduced the decision model for evidence sufficiency judgment within the agentic tool loop, and the Categorize component for agents.
> 2. Added support for multiple versions of ingestion pipeline DSL.
> 3. Chat history now stores and displays prompts, token usage, and execution time.
> 4. Compatible with existing v1.0.0-rc2 schema, allowing a direct upgrade.
> …

### [v0.27.3](https://github.com/infiniflow/ragflow/releases/tag/v0.27.3)
<sub>2026-10-23 · 1mo ago</sub>

> **What's Changed**
> * Port agentic RAG to GO by @qinling0210 in https://github.com/infiniflow/ragflow/pull/19500
> * Revert "fix(ingestion): allow re-parsing a document whose parse was canceled at progress 0" by @wangq8 in https://github.com/infiniflow/ragflow/pull/19503
> * fix(agent/tool): translate MCP tool inputSchema.properties in Info() by @mkaaad in https://github.com/infiniflow/ragflow/pull/19244
> * Fix: remove deprecated functions by @Lynn-Inf in https://github.com/infiniflow/ragflow/pull/19449
> * fix(sdk): preserve agent answer references by @AnnaSuSu in https://github.com/infiniflow/ragflow/pull/19365
> …

### [v1.0.0-rc2](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0-rc2)
<sub>2026-10-16 · 1mo ago</sub>

> 1.0.0-rc2 is the second release candidate for v1.0.0. This release fixes several issues in rc1 and introduces new features and expanded support.
> **Highlights**
> 1. Introduced Agentic mode for chat, replacing the Low, Medium, High, and Ultra thinking levels.
> 2. Preserved compatibility with existing v1.0.0-rc1 data, allowing direct upgrades.
> 3. Added support for Team/Me sharing.
> 4. Added support for model providers DemonRoute and Opper, web search tools Firecrawl and Search1API, and the MinerU 4 model.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [cli: add ingestor commands (#23046)](https://github.com/infiniflow/ragflow/commit/f4ffbe063bd7521e636aec8df3dc7ed537ae46e5) | JinHai-CN |
| 2026-12-01 | [refactor: desktop (#23041)](https://github.com/infiniflow/ragflow/commit/13c5024ed3f12b4eecb21253c24a588cd4e2e028) | JinHai-CN |
| 2026-12-01 | [docs(i18n): improve Turkish translation clarity and section link in R…](https://github.com/infiniflow/ragflow/commit/db7c20f6c5fdbf3f902031cb6352dea03329a7a4) | stickno |
| 2026-12-01 | [fix(memory): validate model-group refs only after they settle (#23032)](https://github.com/infiniflow/ragflow/commit/164d685a3c87ab44b1241d51d544c4e9d60aaccd) | dcc123456 |
| 2026-12-01 | [Feature: Add recent apps API (#23034)](https://github.com/infiniflow/ragflow/commit/0ba87afaa89845c597136625cac8d7b1206b6929) | wangq8 |
| 2026-12-01 | [Fix: failover precise flip stub for CE (#23020)](https://github.com/infiniflow/ragflow/commit/cf95b32921df8f65d97caf7b1a02188a79c03800) | Lynn-Inf |
| 2026-12-01 | [fix(parser): count encrypted PDF pages with PDFium for chapter split …](https://github.com/infiniflow/ragflow/commit/2339c88caf54842c4b079a16cf395fcd3b18969f) | Solquick24 |
| 2026-12-01 | [fix(parser): count encrypted source PDF pages with PDFium in Docling …](https://github.com/infiniflow/ragflow/commit/e37ad662d3d9b8472ba68f453d5d11f644b4941e) | Solquick24 |
| 2026-12-01 | [fix(agentic): use auto tool_choice across all ReAct turns (#23030)](https://github.com/infiniflow/ragflow/commit/d0c74074ab249c672ae37746bfe853d5cb7c4edc) | luanchang-zh |
| 2026-12-01 | [fix(chunker): keep the newlines the text-file sentence fallback split…](https://github.com/infiniflow/ragflow/commit/8c4817204b02501b9d5954985cb6e5b8e0db0d73) | 1BugKiller |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
