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
| ⭐ **Stars** | 96.2k |
| 🍴 **Forks** | 11.8k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 72% · TypeScript 22% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 214.1 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 82722ef34a35f18ab7c1aa94b8d0b854de9659ee at 2026-12-28 13:14:49+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 21d ago</sub>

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
| 2026-12-28 | [docs: match List documents examples to the Go API (#24261)](https://github.com/infiniflow/ragflow/commit/82722ef34a35f18ab7c1aa94b8d0b854de9659ee) | liiider |
| 2026-12-28 | [docs(sdk): correct the Python list_chunks signature and example (#23534)](https://github.com/infiniflow/ragflow/commit/1a726e6fcc9bbd8b9e492b8a4884ccf60e331791) | remote-controlled-man |
| 2026-12-28 | [docs(agents): remove desktop file pair that no longer exists (#24234)](https://github.com/infiniflow/ragflow/commit/3e42504ee38624169adea0bdfeba2dd6447ae044) | aditi-p31 |
| 2026-12-28 | [chore: update CODEOWNERS ownership (#24335)](https://github.com/infiniflow/ragflow/commit/425c87c92fb820ce2db9ec07c52e72000601f9fb) | yuzhichang |
| 2026-12-28 | [Fix migration check tool (#24334)](https://github.com/infiniflow/ragflow/commit/388df865175d33c4c2cf0517777d724fe881bcc9) | wangq8 |
| 2026-12-28 | [test(common): make the vector-column vocabulary guard Windows-safe (#…](https://github.com/infiniflow/ragflow/commit/9854450fd5ec021cdee8dd72e3b6e3d18fd7dbd0) | DZH166 |
| 2026-12-28 | [fix(ingestion): preserve chunk metadata across indexing and edits (#2…](https://github.com/infiniflow/ragflow/commit/501dd0639c829c4572ca0990181ffbfeb4a4d4e2) | jay77721 |
| 2026-12-28 | [fix(executor): Prohibit the release of non-compliant legacy pipelines…](https://github.com/infiniflow/ragflow/commit/1732fae8edc2e3cceb57784c42aa242b29066281) | cike8899 |
| 2026-12-28 | [fix(syncer): keep an RSS item's own title, link and description (#24238)](https://github.com/infiniflow/ragflow/commit/afd145c138af71ed3d8217355e77b4fcf60c8eab) | Aman4563 |
| 2026-12-28 | [fix(migrate): judge model status within provider (#24328)](https://github.com/infiniflow/ragflow/commit/71d094d26d735389602e3a4f8f7b639d444ceb03) | Lynn-Inf |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
