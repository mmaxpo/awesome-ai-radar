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
| ⭐ **Stars** | 96.4k |
| 🍴 **Forks** | 11.8k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 72% · TypeScript 22% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 215.6 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from c98cedfb4a6c6b026bbd84983b1708ea74566770 at 2026-12-29 13:13:30+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 22d ago</sub>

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
<sub>2026-10-30 · 2mo ago</sub>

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
| 2026-12-29 | [Sync ee files (#24430)](https://github.com/infiniflow/ragflow/commit/c98cedfb4a6c6b026bbd84983b1708ea74566770) | wangq8 |
| 2026-12-29 | [refactor(canvas): move version resolution into service (#24411)](https://github.com/infiniflow/ragflow/commit/c9b1c0c1d5e583fc8c215f16673ae74645a23e3f) | 6ba3i |
| 2026-12-29 | [Sync ee files (#24420)](https://github.com/infiniflow/ragflow/commit/c3bbe62c62123d7b23880a84c6d7c49ad4c706b1) | wangq8 |
| 2026-12-29 | [feat(agent): add Scrape.do extract tool [CE] (#24170)](https://github.com/infiniflow/ragflow/commit/d257f75c4c403e088072ab71797908f3a86b9635) | bugrahansss |
| 2026-12-29 | [perf(ingestion): load cached embeddings in batches when indexing docu…](https://github.com/infiniflow/ragflow/commit/50a698cb07572fbf1b82a112bb91b1126860238c) | jay77721 |
| 2026-12-29 | [fix(sdk): keep private attributes out of Base.to_json() (#24396)](https://github.com/infiniflow/ragflow/commit/e2681e87a70b59367fb1cfaa82136a094093bb28) | jimmyallinai |
| 2026-12-29 | [fix(syncer): keep Airtable fingerprints stable when attachment links …](https://github.com/infiniflow/ragflow/commit/0aa0292641b0a6a85b468c4a2216c0facfeacce5) | VeerbhadraMahant |
| 2026-12-29 | [fix(sdk): surface cancelled agent runs during Python stream iteration…](https://github.com/infiniflow/ragflow/commit/a7001828aaa2cdecfcda39ae6aa8980b3b153c85) | yuanshane76-lang |
| 2026-12-29 | [fix(parser): use the dataset language to decode legacy CJK text (#23370)](https://github.com/infiniflow/ragflow/commit/446c9a7a26b141055690a480d608019ea741bc1f) | azizu06 |
| 2026-12-29 | [chore(deps): bump dompurify from 3.4.17 to 3.5.2 in /web (#24409)](https://github.com/infiniflow/ragflow/commit/6e9e246c45c60ec3ca1e5aec87ec2752be40f70f) | dependabot[bot] |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
