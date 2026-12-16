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
| ⭐ **Stars** | 95.6k |
| 🍴 **Forks** | 11.6k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 21% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 204.6 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 692a5a950a5791b2ea9e34fd4ee91314d546f63c at 2026-12-16 13:13:04+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 9d ago</sub>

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
| 2026-12-16 | [Fix: embedding failover in compiler (#23707)](https://github.com/infiniflow/ragflow/commit/692a5a950a5791b2ea9e34fd4ee91314d546f63c) | Lynn-Inf |
| 2026-12-16 | [fix(document): allow saving General parser settings for JSON and EPUB…](https://github.com/infiniflow/ragflow/commit/82512226b320eea2fb8f0b9a4f5c9236c3ee9a6e) | xinxuxin |
| 2026-12-16 | [fix(mcp): restore saved service access (#23684)](https://github.com/infiniflow/ragflow/commit/b9a3f9800be8e60f43c31e47c160dc0a70f2fbb2) | 6ba3i |
| 2026-12-16 | [fix(migration): restore dataset model references after upgrades (#23700)](https://github.com/infiniflow/ragflow/commit/4add616f7f7764b8d76b0db4c60a16f53ed9dad3) | jay77721 |
| 2026-12-16 | [fix(parser): exclude attachments from body-only EML output (#23565)](https://github.com/infiniflow/ragflow/commit/683aa8afd2c117f97e7af1426b6d77392acf64bc) | Horse-Plus7 |
| 2026-12-16 | [fix(nginx): preserve incoming host port (#23698)](https://github.com/infiniflow/ragflow/commit/fea892ffc1841d775bdff48743b52ff29cf0ae08) | 6ba3i |
| 2026-12-16 | [Fix: stub for handle role_default_model data (#23696)](https://github.com/infiniflow/ragflow/commit/a26d3e66efe80efc07f0bb1806e51540b4a89081) | Lynn-Inf |
| 2026-12-16 | [fix(sdk): surface agent input requests in Python session streams (#23…](https://github.com/infiniflow/ragflow/commit/901108531bc88c8717db196ac65856ea8d4d5089) | no-name-touse |
| 2026-12-16 | [fix(web): render XLS preview flowcharts and preserve column widths (#…](https://github.com/infiniflow/ragflow/commit/4edd4631ddf0ed0cdde3dc43eaf407eab0caa2ea) | dcc123456 |
| 2026-12-16 | [Sync tests (#23689)](https://github.com/infiniflow/ragflow/commit/6c032e4861a47bedc03bc23fff8f9a5e573aefc3) | wangq8 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
