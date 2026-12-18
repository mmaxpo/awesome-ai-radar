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
| ⭐ **Stars** | 95.7k |
| 🍴 **Forks** | 11.6k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 21% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 213.0 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 9f68f4f8b38ca9c1e5f482d5df2b991f9ad648d5 at 2026-12-17 13:15:01+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 10d ago</sub>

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
| 2026-12-18 | [docs(web): add Apache-2.0 license headers to web/src/pages TS files (…](https://github.com/infiniflow/ragflow/commit/986840ab90ed3380a3e9f961296ff3a5850144ff) | jay77721 |
| 2026-12-18 | [fix(syncer): cap Salesforce and Azure connector error text on a chara…](https://github.com/infiniflow/ragflow/commit/cd0fe3d95adab95149414bd7bb8a9f8e50764434) | ayobamiseun |
| 2026-12-18 | [Fix: align error msg between web and shared link (#23855)](https://github.com/infiniflow/ragflow/commit/19ddce37d26f2c5ab562fa8f63fb5f6eed2a91d1) | Lynn-Inf |
| 2026-12-18 | [Feat: Replace `muted-foreground` with a system-designed color. (#23862)](https://github.com/infiniflow/ragflow/commit/a68236057d277d26e23bb4e3eec2527cb1180224) | cike8899 |
| 2026-12-18 | [chore: register tenant owner index migration stub (#23820)](https://github.com/infiniflow/ragflow/commit/4911011235b53d1d93c1594e66439151e9c0ab09) | buua436 |
| 2026-12-18 | [fix(storage): keep the object when Move targets itself (#23854)](https://github.com/infiniflow/ragflow/commit/9735b5a39c67c532305cd7d1b1e954c807ad6210) | amazon-yu |
| 2026-12-18 | [fix(sdk): preserve chunk types in Document.list_chunks (#23853)](https://github.com/infiniflow/ragflow/commit/dc5f6d54ecbbeb3274e0cb256445e2f2bd140cac) | TeRiRi-H |
| 2026-12-18 | [fix(syncer): cap Teams and REST API document names on a character bou…](https://github.com/infiniflow/ragflow/commit/eaa89fb1f31559a654d40bd998d4353b1bad08dd) | ayobamiseun |
| 2026-12-18 | [fix(syncer): cap database connector document names on a character bou…](https://github.com/infiniflow/ragflow/commit/fa5a7894f794f2a5acebb53e05da02069290aa70) | ayobamiseun |
| 2026-12-18 | [chore(ci): enforce canonical Apache-2.0 Go license headers via leftho…](https://github.com/infiniflow/ragflow/commit/7c437291a1e1cf86ed824bac8be3345bc9b685c7) | jay77721 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
