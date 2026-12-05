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
| ⭐ **Stars** | 95.2k |
| 🍴 **Forks** | 11.5k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 20% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 200.2 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 60a93a6a3194c5f54fc2943e34e84193825a2b2f at 2026-12-05 13:11:38+00:00

### [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0)
<sub>2026-11-06 · 29d ago</sub>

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
| 2026-12-05 | [cli: add more syncer commands (#23194)](https://github.com/infiniflow/ragflow/commit/60a93a6a3194c5f54fc2943e34e84193825a2b2f) | JinHai-CN |
| 2026-12-04 | [feat: add UncensoredLabs as a model provider (#23129)](https://github.com/infiniflow/ragflow/commit/89a42372675afd022de94a415e941e7bbe1200f2) | xenxenxen00 |
| 2026-12-04 | [cli: add more ingestor commands (#23193)](https://github.com/infiniflow/ragflow/commit/f782a69a00e37e31350d057df81e7d4890e54f2d) | JinHai-CN |
| 2026-12-04 | [add ingestor infra (#23192)](https://github.com/infiniflow/ragflow/commit/29ff3279c9c0a3c3a24c92a978d7f1969865073a) | JinHai-CN |
| 2026-12-04 | [Use group instead of page by page in memory (#23184)](https://github.com/infiniflow/ragflow/commit/a18c60ba17a40aab7ee7daae25ff3b41ed5d398d) | wangq8 |
| 2026-12-04 | [Enforce database manul migration (#23160)](https://github.com/infiniflow/ragflow/commit/18b1637b0c3b1ab8e3c77d0769a7aad954fa3520) | wangq8 |
| 2026-12-04 | [fix(channels): explain missing API key configuration (#23189)](https://github.com/infiniflow/ragflow/commit/c6eef253dbcfab5678276341f385cda1771284a7) | 6ba3i |
| 2026-12-04 | [fix(files): preserve uploaded file locations when linking datasets (#…](https://github.com/infiniflow/ragflow/commit/4f5ab8729fc4a86c8eb24e45c045a77462f22d25) | 6ba3i |
| 2026-12-04 | [feat(web): add model-type filter to model settings sidebar (#23181)](https://github.com/infiniflow/ragflow/commit/89d28db59b29f1869e71e6fa19943aed2df1ec46) | dcc123456 |
| 2026-12-04 | [Feat: Set the corner radius for both dialogs and sheets to 20px. (#23…](https://github.com/infiniflow/ragflow/commit/9076d0b877bf214cff7106d5c1a3a1d88e28a149) | cike8899 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
