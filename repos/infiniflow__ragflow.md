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
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 21% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 204.4 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 8055c381fb551557ea3db9b70dab6c35aef4331e at 2026-12-15 13:13:13+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 8d ago</sub>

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
| 2026-12-15 | [fix(parser): preserve nested HTML preformatted blocks (#23528)](https://github.com/infiniflow/ragflow/commit/f9471c6ec1f369992aae88190e25e08c76f9c387) | Horse-Plus7 |
| 2026-12-15 | [refactor(user): remove unrouted ChangePassword handler and service (#…](https://github.com/infiniflow/ragflow/commit/c2471f16a81c09ed8bb2611b222580c9f1606c2a) | Sanderhoff-alt |
| 2026-12-15 | [refactor(ingestion): remove unused symbols from ingestion pipeline (#…](https://github.com/infiniflow/ragflow/commit/b4825e2583bbc233c544eddfe57e0829aec0febd) | xugangqiang |
| 2026-12-15 | [fix(nats): skip acked gaps when listing queued messages (#23502)](https://github.com/infiniflow/ragflow/commit/55c3ec63ae6e089381f14a03d015a5eac75e7482) | Tong-bit-art |
| 2026-12-15 | [docs : align documentation with the current UI  (#23666)](https://github.com/infiniflow/ragflow/commit/8055c381fb551557ea3db9b70dab6c35aef4331e) | Yannnnnnny |
| 2026-12-15 | [docs(sdk): consume the iterator in the non-streaming Session.ask exam…](https://github.com/infiniflow/ragflow/commit/c10b4f2bd3c8eb505f4e00b97a8da7edb71fc23e) | TeRiRi-H |
| 2026-12-15 | [update cli (#23660)](https://github.com/infiniflow/ragflow/commit/30a0370f71ebcbe328e28318fe995992be74587a) | JinHai-CN |
| 2026-12-15 | [docs(sdk): supply the required question in the Python retrieval examp…](https://github.com/infiniflow/ragflow/commit/a7e285b493984c52f5c82ce86ee0347c22ffa4a3) | TeRiRi-H |
| 2026-12-15 | [Support RespondWarning message (#23670)](https://github.com/infiniflow/ragflow/commit/a4956a65c2f597d77cc1b8f821c1a443d6166b4d) | wangq8 |
| 2026-12-15 | [fix: resolve role-default models across shared runtime paths (#23643)](https://github.com/infiniflow/ragflow/commit/3e1bded92a58dd4e5eb1ed0ff07f743563719e3c) | buua436 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
