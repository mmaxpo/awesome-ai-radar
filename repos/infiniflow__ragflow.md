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
| 🍴 **Forks** | 11.5k |
| 🐞 **Open issues + PRs** | [1.4k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 20% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 199.5 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · today</sub>

> **v1.1.0**
> Released on Dec 7, 2026
> **Highlights**
> 1. UI redesign: The redesigned interface is easier to use.
> 2. Model support: Added support for MiniMax M3.1-Flash, MiniMax M4, Unlimited-OCR-2, and PaddleOCR-VL-1.8.
> 3. Integrations: Added 12 model providers and 3 web search providers.
> …

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 43ee1ef65c11b15f6979c7a487fed7cc47a3da98 at 2026-12-07 13:13:31+00:00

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
| 2026-12-07 | [Docs: Update version references to v1.1.0 in READMEs and docs (#23308)](https://github.com/infiniflow/ragflow/commit/43ee1ef65c11b15f6979c7a487fed7cc47a3da98) | asiroliu |
| 2026-12-07 | [fix(ingestion): make DB STOPPING the single cancel signal (#23281)](https://github.com/infiniflow/ragflow/commit/03c422f7ac81094982005c56b114db9c06e04a94) | justrightnow |
| 2026-12-07 | [Docs: release notes 1.1 (#23309)](https://github.com/infiniflow/ragflow/commit/3f8bcf927aa556f251890ad14cb97b0261c584f7) | wangq8 |
| 2026-12-07 | [Stop polling chunk writes and map missing chunks to 404 (#23303)](https://github.com/infiniflow/ragflow/commit/966011e915698d81f1822b2b78333050f016545d) | xugangqiang |
| 2026-12-07 | [Feat: Split the account page into profile and preference pages. (#23304)](https://github.com/infiniflow/ragflow/commit/c56fe684796e5341668ad2f181421a94dc67522f) | cike8899 |
| 2026-12-07 | [docs: drop stale Python tree references from Go comments (#23300)](https://github.com/infiniflow/ragflow/commit/a07464ab0688577d68c8ca6c8212796db0e7d2aa) | xixi-box |
| 2026-12-07 | [Fix: align vlm model type label name (#23302)](https://github.com/infiniflow/ragflow/commit/044fe82f8909b8bef17f501dac4ae364c8cc1049) | Lynn-Inf |
| 2026-12-07 | [fix: chunk list response returns content only, dropping content_with_…](https://github.com/infiniflow/ragflow/commit/e4b23d51c4f8d9c65eced11f100b632645dea989) | qinling0210 |
| 2026-12-07 | [Add ner.json synonym.json (#23298)](https://github.com/infiniflow/ragflow/commit/959eee116d26aa9204f3e0a7c39307585cce5ead) | wangq8 |
| 2026-12-07 | [Require tenant context for canvas dataset retrieval (#22815)](https://github.com/infiniflow/ragflow/commit/1bd6cf4104d14cf539e6a86812afa7e40106cb9d) | xixi-box |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
