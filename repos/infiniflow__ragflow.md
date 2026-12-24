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
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 72% · TypeScript 22% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 212.8 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 149f74309023be8a1f7e9541243d56ee66153b9b at 2026-12-23 13:12:28+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 17d ago</sub>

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
| 2026-12-24 | [fix(agent): show plain numbers in the Code component's content (#24175)](https://github.com/infiniflow/ragflow/commit/1b5bc247798ffbc07a191ded6bae27900ad8b8d2) | abhiishek-sharma |
| 2026-12-24 | [fix(i18n): resolve UI typos (#24180)](https://github.com/infiniflow/ragflow/commit/4f34130ea663b6acbb7ebd7b1ecdc5eeb0d43a96) | JinHai-CN |
| 2026-12-24 | [reorder migration 29 to 24 (#24176)](https://github.com/infiniflow/ragflow/commit/5294deadffbf87d1f7f8c6d9e98db0541d04dd93) | wangq8 |
| 2026-12-24 | [feat(web): add 400 missing zh-TW strings for the settings pages (#24156)](https://github.com/infiniflow/ragflow/commit/76aa98b83a1761def3c3b1050a37666035b118ed) | angting-ai |
| 2026-12-24 | [fix(license) add more commands (#24167)](https://github.com/infiniflow/ragflow/commit/b9af42009aeda087b45b88bbc789d13099aa87bb) | JinHai-CN |
| 2026-12-24 | [fix migration order (#24173)](https://github.com/infiniflow/ragflow/commit/520c74e0bcca3116fdc650cab1d6695e3f41265e) | JinHai-CN |
| 2026-12-24 | [fix(service): mask the API token in the api_keys list response (#21093)](https://github.com/infiniflow/ragflow/commit/40e85ad2bf7112a3e3887ff3b77b8ecd7df7ff23) | RerankerGuo |
| 2026-12-24 | [docs: require CE in CE PR titles (#24168)](https://github.com/infiniflow/ragflow/commit/5dc447731bcac20716eceb98afca1a08bf2628cf) | yuzhichang |
| 2026-12-24 | [ci: skip PR Assistant on branch updates (#24166)](https://github.com/infiniflow/ragflow/commit/0d23dc0c2bc95434971af2dfbfacf4b869e489fc) | jay77721 |
| 2026-12-24 | [fix(dao): keep document name, latest log, and root folder lookups ind…](https://github.com/infiniflow/ragflow/commit/2a67cb347e507c889f5a8e9d82361aa8872b63d9) | zlg-codes |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
