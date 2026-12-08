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
| ⭐ **Stars** | 95.3k |
| 🍴 **Forks** | 11.6k |
| 🐞 **Open issues + PRs** | [1.4k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 20% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 200.4 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from e978d9a75751564a3cf1b88d28413ad94cd5cd72 at 2026-12-08 13:12:21+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · yesterday</sub>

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
<sub>2026-10-23 · 1mo ago</sub>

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
| 2026-12-08 | [Fix: If a chunk contains angle brackets, the rendered result does not…](https://github.com/infiniflow/ragflow/commit/e978d9a75751564a3cf1b88d28413ad94cd5cd72) | cike8899 |
| 2026-12-08 | [fix(parser,chunker): preserve BIFF8 merged cells in XLS and skip merg…](https://github.com/infiniflow/ragflow/commit/cf5a7c0eac2e28777175a385727cbd0b49c9538b) | jay77721 |
| 2026-12-08 | [feat: route DeepDoc PDF parsing to selectable inference backends (#23…](https://github.com/infiniflow/ragflow/commit/2761fcb37db2a427e44d35004d4572e228bbf51f) | xugangqiang |
| 2026-12-08 | [Fix ci check (#23353)](https://github.com/infiniflow/ragflow/commit/f90ebc5c5ade477b3ff1f345d2cb80194137cdaa) | wangq8 |
| 2026-12-08 | [feat(chunker): add configurable rows_per_chunk to TableChunker (#23344)](https://github.com/infiniflow/ragflow/commit/18907ff8df856cab46ce7e0acc648f8313d9d92c) | jay77721 |
| 2026-12-08 | [re-embedding stub (#23331)](https://github.com/infiniflow/ragflow/commit/a1f8ca4ac29a634f937b2af5465d7b33f1560552) | wangq8 |
| 2026-12-08 | [Fix OpenDataLoader nested table parsing and duplicate cell text (#23221)](https://github.com/infiniflow/ragflow/commit/c63e5b7f1f0d8391cd588975eb9f4b7782a59713) | xixi-box |
| 2026-12-08 | [Fix: The sensitive-word filtering operator cannot be connected to oth…](https://github.com/infiniflow/ragflow/commit/964e9e11637d871efcc6920b98f33ca6064cc61f) | cike8899 |
| 2026-12-08 | [fix(compilation): count unanswered LLM calls in the units they are sp…](https://github.com/infiniflow/ragflow/commit/967f54bc8bf14657b58e34c031aa0e3167402843) | DavidSche |
| 2026-12-08 | [refactor(ingestion): make the Tokenizer the single exit for question/…](https://github.com/infiniflow/ragflow/commit/f76b2099abcf9cedc3973b7d980a86c28973bc97) | jay77721 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
