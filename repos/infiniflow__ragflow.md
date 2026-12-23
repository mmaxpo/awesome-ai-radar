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
| 💻 **Languages** | Go 72% · TypeScript 23% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 211.8 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from df9bee34a6bfae5c2adc154c81185233f05e221a at 2026-12-22 13:21:23+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 16d ago</sub>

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
| 2026-12-23 | [fix(sdk): preserve inline image references in Python chunk results (#…](https://github.com/infiniflow/ragflow/commit/dde41732218c4b8d4d9c60862d00d51c8edef619) | itsbearfr |
| 2026-12-23 | [fix(agent): encode non-ASCII subjects in the Email tool (#24114)](https://github.com/infiniflow/ragflow/commit/06f89c9d3d417462a6fa4d450524d11784b529fd) | abhiishek-sharma |
| 2026-12-23 | [fix(agentic-rag): preserve structure relation endpoints in navigation…](https://github.com/infiniflow/ragflow/commit/9d62227d5e324f379462b6a7a735edf065e66781) | Jeze-T |
| 2026-12-23 | [fix(tree): enforce hard evidence validation and consistent claim sour…](https://github.com/infiniflow/ragflow/commit/f8ebbda9bef72c084a297f8df3e4c5ef607b5a35) | Jeze-T |
| 2026-12-23 | [fix(agentic-rag): prevent structure navigation hangs on cyclic parent…](https://github.com/infiniflow/ragflow/commit/912488b09e60b03ecaf5a87b82ffb677b7f83abf) | Jeze-T |
| 2026-12-23 | [fix(infinity): project vector column only when explicitly requested (…](https://github.com/infiniflow/ragflow/commit/19ef93dde09faff2d704af649729b42a464f6827) | qinling0210 |
| 2026-12-23 | [fix(cli) add more commands (#24111)](https://github.com/infiniflow/ragflow/commit/203526d516fa757665c8da184bad465a82162991) | JinHai-CN |
| 2026-12-23 | [fix(cli): add more commands (#24101)](https://github.com/infiniflow/ragflow/commit/e210c94f3e457ae98f1c6ee90e3a9593913244f6) | JinHai-CN |
| 2026-12-23 | [fix(parser): trim trailing apostrophes after shortening XLSX sheet na…](https://github.com/infiniflow/ragflow/commit/8a9a0ef473c4ed075c992cec782a7ac8fdab666e) | kremnyi |
| 2026-12-23 | [fix(dao): backfill user_id for rootFile (#24081)](https://github.com/infiniflow/ragflow/commit/a3acd477c2066ee78f3e7e7f15eaf40e46fd83df) | Lynn-Inf |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
