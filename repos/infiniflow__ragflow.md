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
| ⭐ **Stars** | 95.4k |
| 🍴 **Forks** | 11.6k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 20% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 202.0 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 0921ab989f583da2f059af6cd84dd3b77669daed at 2026-12-10 13:13:51+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 3d ago</sub>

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
| 2026-12-10 | [build: update Infinity to v0.7.6-dev3 (#23456)](https://github.com/infiniflow/ragflow/commit/a319f41ec0d3927278466111e7844fac78810f6f) | yuzhichang |
| 2026-12-10 | [Elasticsearch upgrade to 8.19.4 (#23447)](https://github.com/infiniflow/ragflow/commit/49f315c6f8b6aaa3848238cb8006382dff6a8b84) | myf-bee |
| 2026-12-10 | [Use Infinity development packages for native Go builds (#23454)](https://github.com/infiniflow/ragflow/commit/5b131a3af5c91b1f26c9e56a9e9c608d63c9df51) | yuzhichang |
| 2026-12-10 | [Feat: A small green dot appears in the menu for artifacts that contai…](https://github.com/infiniflow/ragflow/commit/0921ab989f583da2f059af6cd84dd3b77669daed) | cike8899 |
| 2026-12-10 | [fix(llm): decide provider add from owned instances (#23445)](https://github.com/infiniflow/ragflow/commit/d26dcaacca51ea3644682b7b5a22cb6f2aa4cf80) | dcc123456 |
| 2026-12-10 | [fix(ingestion): preserve task snapshot after CAS (#23429)](https://github.com/infiniflow/ragflow/commit/5e262a2b8e635ad2ff11d98082ff48712a5bf134) | 6ba3i |
| 2026-12-10 | [fix(document-preview): stop PDF preview re-render loop on large docum…](https://github.com/infiniflow/ragflow/commit/8b8456cb3f17faf59eab760e3c6c1a0709bfbb06) | dcc123456 |
| 2026-12-10 | [fix: align role and ACL permission checks (#23448)](https://github.com/infiniflow/ragflow/commit/30aea7cbc58d4f4d2ba09e7756be292905667db6) | buua436 |
| 2026-12-10 | [Renumber image parser config migration to 000006 (#23452)](https://github.com/infiniflow/ragflow/commit/0c362db33c3ca071600f2d4a205952f593de9286) | xugangqiang |
| 2026-12-10 | [fix(deepdoc): keep tables sharing an anchor in input order (#23444)](https://github.com/infiniflow/ragflow/commit/ca71bf6020f738990dbdff53031e54f3ab9c1869) | jay77721 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
