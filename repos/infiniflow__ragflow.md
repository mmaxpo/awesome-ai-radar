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
| ⭐ **Stars** | 95.1k |
| 🍴 **Forks** | 11.5k |
| 🐞 **Open issues + PRs** | [1.4k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 20% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 198.3 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from d4bbf36adbf875bba15e83deb66a84d37bcbfc3f at 2026-12-03 13:15:07+00:00

### [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0)
<sub>2026-11-06 · 27d ago</sub>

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

### [v1.0.0-rc2](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0-rc2)
<sub>2026-10-16 · 1mo ago</sub>

> 1.0.0-rc2 is the second release candidate for v1.0.0. This release fixes several issues in rc1 and introduces new features and expanded support.
> **Highlights**
> 1. Introduced Agentic mode for chat, replacing the Low, Medium, High, and Ultra thinking levels.
> 2. Preserved compatibility with existing v1.0.0-rc1 data, allowing direct upgrades.
> 3. Added support for Team/Me sharing.
> 4. Added support for model providers DemonRoute and Opper, web search tools Firecrawl and Search1API, and the MinerU 4 model.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [Add ingestor scaling hooks and harden HTTP endpoint lifecycle (#23153)](https://github.com/infiniflow/ragflow/commit/b11a9742d962f2e939a91e48497c498ae473636c) | xugangqiang |
| 2026-12-04 | [Feat: Bind data to the 'recents' module on the home page. (#23158)](https://github.com/infiniflow/ragflow/commit/591041e76565c87cc512f6b8dfeadcd3fd262ea5) | cike8899 |
| 2026-12-04 | [fix: align shared resource ownership (#23159)](https://github.com/infiniflow/ragflow/commit/2caf4144553da0ec71c29ffa0a7d83fda936592e) | buua436 |
| 2026-12-04 | [refactor(ingestion): select chunk payload by data shape, drop output_…](https://github.com/infiniflow/ragflow/commit/551ef9272a37521f63714d41e73371af0c07e9fe) | xugangqiang |
| 2026-12-04 | [feat: add Scaleway as a model provider (#22921)](https://github.com/infiniflow/ragflow/commit/29eb6d3da41e3147d6f49a29eef00ad8e58928ef) | cezarsandra |
| 2026-12-04 | [feat(paddleocr): list PaddleOCR-VL-1.8 for cloud document parsing (#2…](https://github.com/infiniflow/ragflow/commit/9ee7e3d9b5d4bfed4328af4aa0f5238206090b6e) | scyyh11 |
| 2026-12-04 | [docs(docker): move openGauss setup to deployment examples (#23045)](https://github.com/infiniflow/ragflow/commit/2dee817c37eaaad66740d9da7de4999ed7ac54dc) | wlff123 |
| 2026-12-04 | [support minimax m4 (#23156)](https://github.com/infiniflow/ragflow/commit/c42047412aa05a5a43f648ff88963dbe0e939146) | JinHai-CN |
| 2026-12-04 | [Fix: panic (#23157)](https://github.com/infiniflow/ragflow/commit/2ea8720a44caaf2dfc850077c55f2a00903263d4) | Lynn-Inf |
| 2026-12-04 | [Use aggregation instead of page by page list (#23132)](https://github.com/infiniflow/ragflow/commit/15b2c788854a2d9d6019ac9a1e77b6cd8ffd9b10) | wangq8 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
