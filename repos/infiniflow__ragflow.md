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
| ⭐ **Stars** | 95.5k |
| 🍴 **Forks** | 11.6k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 21% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 203.3 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 4cfdeea8f4c378ed241531b10b02fd2da11739b6 at 2026-12-14 13:13:58+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 7d ago</sub>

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
| 2026-12-14 | [feat(chat): queue follow-ups and persist ordered turn history (#23600)](https://github.com/infiniflow/ragflow/commit/d10fbff9754966daf296fd71c7faeb3e7fcadee0) | yuzhichang |
| 2026-12-14 | [fix(web): recognize table chunks that share text with prose (#23605)](https://github.com/infiniflow/ragflow/commit/4cfdeea8f4c378ed241531b10b02fd2da11739b6) | dcc123456 |
| 2026-12-14 | [Fix: model failover in agent and pipeline (#23596)](https://github.com/infiniflow/ragflow/commit/527c0d5e86144319520109dccb675b4402fb034b) | Lynn-Inf |
| 2026-12-14 | [fix(web): use full-width layout on data source detail page (#23601)](https://github.com/infiniflow/ragflow/commit/ab11eeb5c3716a2866aad33989a46e6d30489f2e) | dcc123456 |
| 2026-12-14 | [fix(metadata): align metadata filter pushdown and fallback semantics …](https://github.com/infiniflow/ragflow/commit/1cb6e64ee859b77252e3781cb387708c937a0c21) | qinling0210 |
| 2026-12-14 | [feat(i18n): add Persian UI translations (#23555)](https://github.com/infiniflow/ragflow/commit/1240d8da7d00048447b10be172c2798dcbb17b31) | AminAskariX |
| 2026-12-14 | [feat(minimax): add DeepSeek-Flash to the MiniMax models (#23559)](https://github.com/infiniflow/ragflow/commit/9982a49e564c09a6ffc123a96cfdd3c2660fd336) | SaladDay |
| 2026-12-14 | [refactor(ingestion): table-driven PDF backend dispatch (#23582)](https://github.com/infiniflow/ragflow/commit/ad7e51abe44783a6891a2e6924fd37e1ab69a079) | xugangqiang |
| 2026-12-14 | [Fix: Adjust the width of the chat message list based on the window si…](https://github.com/infiniflow/ragflow/commit/a0c8833acf4059fe3808d8653ed06a98f93beedb) | cike8899 |
| 2026-12-14 | [Fix user delete (#23592)](https://github.com/infiniflow/ragflow/commit/371677b7c9b70e8cd5593f27dbd03b078076ced7) | wangq8 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
