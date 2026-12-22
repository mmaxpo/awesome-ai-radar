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
| ⭐ **Stars** | 95.8k |
| 🍴 **Forks** | 11.7k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 72% · TypeScript 22% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 211.4 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from a599bfbc7b17b48aa914ba4c7310dbdeb6c4e1b1 at 2026-12-21 13:11:45+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 15d ago</sub>

> **v1.1.0**
> Released on Dec 7, 2026
> **Highlights**
> 1. UI redesign: The redesigned interface is easier to use.
> 2. Model support: Added support for MiniMax M3.1-Flash, MiniMax M4, Unlimited-OCR-2, and PaddleOCR-VL-1.8.
> 3. Integrations: Added 12 model providers and 3 web search providers.
> …

### [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0)
<sub>2026-11-06 · 1mo ago</sub>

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
<sub>2026-10-23 · 2mo ago</sub>

> **What's Changed**
> * Port agentic RAG to GO by @qinling0210 in https://github.com/infiniflow/ragflow/pull/19500
> * Revert "fix(ingestion): allow re-parsing a document whose parse was canceled at progress 0" by @wangq8 in https://github.com/infiniflow/ragflow/pull/19503
> * fix(agent/tool): translate MCP tool inputSchema.properties in Info() by @mkaaad in https://github.com/infiniflow/ragflow/pull/19244
> * Fix: remove deprecated functions by @Lynn-Inf in https://github.com/infiniflow/ragflow/pull/19449
> * fix(sdk): preserve agent answer references by @AnnaSuSu in https://github.com/infiniflow/ragflow/pull/19365
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [fix(config) add model dir to the config file (#24059)](https://github.com/infiniflow/ragflow/commit/df9bee34a6bfae5c2adc154c81185233f05e221a) | JinHai-CN |
| 2026-12-22 | [fix(migration): restore runner and edition ownership (#24056)](https://github.com/infiniflow/ragflow/commit/4ef17d8f7e287f5a0ca22d5bf30ce8b607a6c8bb) | 6ba3i |
| 2026-12-22 | [feat(cli): add deepdoc in admin mode (#24048)](https://github.com/infiniflow/ragflow/commit/0d2d07afed4324cd896c9abf3d896ba2bd3fc141) | JinHai-CN |
| 2026-12-22 | [feat(permission): expose dataset availability hooks (#23757)](https://github.com/infiniflow/ragflow/commit/1f884b6d7ed7afcd762a174002327a1c91569d57) | 6ba3i |
| 2026-12-22 | [feat: add shared directory sync hooks (#23803)](https://github.com/infiniflow/ragflow/commit/f802346fc703cd7a8f1d6e9666d0a040918d21a7) | buua436 |
| 2026-12-22 | [Feat: Encapsulate the behavior and styling of `@tanstack/react-table`…](https://github.com/infiniflow/ragflow/commit/030aac9d6e07f93d4d35da2cfe632a271218cde0) | cike8899 |
| 2026-12-22 | [Feat: Display the icons on the right side of the document menu only o…](https://github.com/infiniflow/ragflow/commit/359f3d959f473d0999c8b26127aa36928e682014) | cike8899 |
| 2026-12-22 | [Fix: When in full-screen view mode on the dataset-graph page, perform…](https://github.com/infiniflow/ragflow/commit/2cc290dd1e732016c06ee3688ef17a2048c43325) | cike8899 |
| 2026-12-22 | [feat(ontology): add ontology-aware knowledge layer as knowledge compi…](https://github.com/infiniflow/ragflow/commit/c368279a1be935a1aa1ef741702755120bc47fa3) | yingfeng |
| 2026-12-22 | [refactor(dao): extract conversation history representation (#24032)](https://github.com/infiniflow/ragflow/commit/402f110cbdf1a93f27cb39794443a20253414822) | 6ba3i |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
