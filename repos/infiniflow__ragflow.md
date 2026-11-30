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
| ⭐ **Stars** | 95.0k |
| 🍴 **Forks** | 11.4k |
| 🐞 **Open issues + PRs** | [1.4k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 20% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 196.8 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 12mo ago</sub>

> Release nightly created from 45ee88e5b56f4bba627b5d65467b9d05581b869f at 2026-11-30 13:13:58+00:00

### [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0)
<sub>2026-11-06 · 24d ago</sub>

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
| 2026-11-30 | [fix(utility): avoid mutating shared headers in PostJSON (#22969)](https://github.com/infiniflow/ragflow/commit/45ee88e5b56f4bba627b5d65467b9d05581b869f) | guagucai |
| 2026-11-30 | [fix(syncer): replay REST POST bodies after rate limits (#22878)](https://github.com/infiniflow/ragflow/commit/93609c99ee3e57fed5aca5476db25ca799a28376) | linkangjun |
| 2026-11-30 | [Normalize the Intel macOS tokenizer architecture for CMake (#22774)](https://github.com/infiniflow/ragflow/commit/aa16534dc030fd4a7560a47c70c9fad855a0a5bd) | xixi-box |
| 2026-11-30 | [fix(agent): keep zero-hit web searches on partial failure (#22636)](https://github.com/infiniflow/ragflow/commit/05210e7ff27551ecd05f4a470272aecf1e362769) | xinpingzh |
| 2026-11-30 | [fix(agent): keep Unicode keyword hits in retrieval snippets (#22623)](https://github.com/infiniflow/ragflow/commit/c3a97fd258f1dfe128fde2542ae01f24f9f20349) | xinpingzh |
| 2026-11-30 | [fix(storage): list objects through logical bucket mappings (#22564)](https://github.com/infiniflow/ragflow/commit/b98ff475eed5a79a8c23667af1fac1d130f0fc7c) | linkangjun |
| 2026-11-30 | [fix(metafilter): keep NaN and Infinity filter values as strings (#22699)](https://github.com/infiniflow/ragflow/commit/d40d6a3cbc5d4f1afe13ad7656ff1001fece50a9) | adityajai119 |
| 2026-11-30 | [fix(parser): use cell-local context for DOCX table images (#22991)](https://github.com/infiniflow/ragflow/commit/898b568d6562feb7473697d3029e4a9a99b2e601) | jay77721 |
| 2026-11-30 | [Feat(deepdoc): adaptive session sizing with calibrated budget (#22899)](https://github.com/infiniflow/ragflow/commit/9a36bf841dfe4f0cb1037527a486338caba5a1ce) | xugangqiang |
| 2026-11-30 | [Admin api key - stub (#22994)](https://github.com/infiniflow/ragflow/commit/a851b326b2b3d87f2157ba6df909b74ce2bda40c) | wangq8 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
