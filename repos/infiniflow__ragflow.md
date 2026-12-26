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
| ⭐ **Stars** | 95.9k |
| 🍴 **Forks** | 11.7k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 72% · TypeScript 22% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 213.0 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 0af1d8f247afb1ce6aba0314c6b5961fe8fe64f9 at 2026-12-25 13:12:59+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 18d ago</sub>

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
| 2026-12-25 | [fix(memory): drop per-memory Infinity chunk table on memory deletion …](https://github.com/infiniflow/ragflow/commit/229eb4dcff41d67b3548c4960edbb5e2cf904054) | zlg-codes |
| 2026-12-25 | [feat(web): add 406 missing zh-TW strings for the agent canvas (flow, …](https://github.com/infiniflow/ragflow/commit/0af1d8f247afb1ce6aba0314c6b5961fe8fe64f9) | angting-ai |
| 2026-12-25 | [fix(deps): serialize shared native-lib cache updates (#24216)](https://github.com/infiniflow/ragflow/commit/0144bc67f424792933ed0988f17673f5ee7c8ee7) | jay77721 |
| 2026-12-25 | [fix(model): decision usage email (#24179)](https://github.com/infiniflow/ragflow/commit/74a231f374560cced8070a9be059d4bcc8f49cd7) | Lynn-Inf |
| 2026-12-25 | [chore(deps): bump pdf_oxide/go from v0.3.78 to v0.3.81 (#24214)](https://github.com/infiniflow/ragflow/commit/e6d7b5613a0b4916bb96015544e906ec9d414297) | jay77721 |
| 2026-12-25 | [fix(wiki): do not split UTF-8 characters when truncating topic (#24064)](https://github.com/infiniflow/ragflow/commit/2df3f8c8213ed67746080f5d5b703e22c051c4c3) | chiamsun |
| 2026-12-25 | [docs: remove CE PR title requirement (#24227)](https://github.com/infiniflow/ragflow/commit/f381158bb44ed7dc0e016c9a802ec4dc36211639) | yuzhichang |
| 2026-12-25 | [feat(cli): add deepdoc admin commands (#24215)](https://github.com/infiniflow/ragflow/commit/7b2d440a60fe2b42568f425900728ccf08c2b905) | JinHai-CN |
| 2026-12-25 | [feat(web): add 295 missing zh-TW strings for skills, memory, MCP and …](https://github.com/infiniflow/ragflow/commit/cf2ea25899327d22a59fea6e26e296718d648137) | angting-ai |
| 2026-12-25 | [fix(agent): preserve Categorize routes when deriving the canvas graph…](https://github.com/infiniflow/ragflow/commit/25cf9d87cffb9fbbde2f641637d6bb260419e989) | BlueX888 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
