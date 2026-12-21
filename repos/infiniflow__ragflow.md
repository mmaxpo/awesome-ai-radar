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
| ⭐ **Stars** | 95.8k |
| 🍴 **Forks** | 11.7k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 72% · TypeScript 22% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 213.9 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 99b71423cfb31fbd251592837c3c4bc8c7ff2cbb at 2026-12-20 13:09:35+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 14d ago</sub>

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
| 2026-12-21 | [fix(agent): propagate caller cancellation in dataset navigation (#23993)](https://github.com/infiniflow/ragflow/commit/a599bfbc7b17b48aa914ba4c7310dbdeb6c4e1b1) | WangJinyangX |
| 2026-12-21 | [fix(agent): check array elements when restoring draft conversation va…](https://github.com/infiniflow/ragflow/commit/8e7be89316074ff832064deb56a563f7218a1a55) | WangJinyangX |
| 2026-12-21 | [Fix: The "Directory" column is not displayed in the dataset files tab…](https://github.com/infiniflow/ragflow/commit/771cfad21ae55653492c27688f19ca49b6c51595) | cike8899 |
| 2026-12-21 | [fix(dao): fix unused functions (#23998)](https://github.com/infiniflow/ragflow/commit/4d769c00d9f34461f23c705b48bcb70a3dbdc701) | JinHai-CN |
| 2026-12-21 | [refactor: move TruncateRunes to common package. (#23983)](https://github.com/infiniflow/ragflow/commit/16a376fbc86da7e3312d8c3ad96af2b50b38acf0) | JinHai-CN |
| 2026-12-21 | [Fix: The checkbox in the header is no longer visible. (#23995)](https://github.com/infiniflow/ragflow/commit/95e9eaf6b0a26cd55585ffc72d9c0d88c1dda6ca) | cike8899 |
| 2026-12-21 | [chore: normalize Go license headers (#23992)](https://github.com/infiniflow/ragflow/commit/7c0e3b9d6fdc1f05f455b6a99ff3d7f428161a88) | jay77721 |
| 2026-12-21 | [fix(syncer): page Discord archived threads by archive time (#23955)](https://github.com/infiniflow/ragflow/commit/a5f82e4c1db959f9c15e4c4ab071dde7e83ee28b) | Harsh23Kashyap |
| 2026-12-21 | [feat(web): redesign chat UI scroll anchoring, auto-collapsing process…](https://github.com/infiniflow/ragflow/commit/97114f683f977c7861847bdaf1462acc87a0c6ca) | jay77721 |
| 2026-12-21 | [feat(web): add Portuguese to cross-language retrieval (#20984)](https://github.com/infiniflow/ragflow/commit/0a637b43f3ed90eac7588eee9641d03bf7f82ad3) | Pika-Yalei |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
