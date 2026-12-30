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
| ⭐ **Stars** | 97.0k |
| 🍴 **Forks** | 11.9k |
| 🐞 **Open issues + PRs** | [947](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 72% · TypeScript 22% · C++ 2% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 216.4 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from c98cedfb4a6c6b026bbd84983b1708ea74566770 at 2026-12-29 13:13:30+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 23d ago</sub>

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
<sub>2026-10-30 · 2mo ago</sub>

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
| 2026-12-30 | [refactor(memory): decouple raw ingestion from fact extraction and uni…](https://github.com/infiniflow/ragflow/commit/7f054ecaa10dcad7a5bfc2f388dd58c88f1c77d8) | luanchang-zh |
| 2026-12-30 | [fix(deepdoc): sync the code from EE to OSS (#24547)](https://github.com/infiniflow/ragflow/commit/d7ef986ec1b2e30a9cefe715968871deae4466ce) | JinHai-CN |
| 2026-12-30 | [fix(desktop): harden sync writes and manual scan wakeups and add back…](https://github.com/infiniflow/ragflow/commit/f10c93883f2c076b12b9bc3140cfce6bac9f4e92) | yingfeng |
| 2026-12-30 | [fix(syncer): make the BigQuery data source work with the real client …](https://github.com/infiniflow/ragflow/commit/a4b2ea2d74d2458e1ae682d537e306ece4eec73f) | iskhakovzak |
| 2026-12-30 | [fix(sdk): populate Chunk.document_name from docnm_kwd (#24520)](https://github.com/infiniflow/ragflow/commit/c2df4993eaf1a084d807943c16c2b6ca925f366d) | TR2335 |
| 2026-12-30 | [fix(sdk): preserve pinned pipeline versions on datasets (#23533)](https://github.com/infiniflow/ragflow/commit/9fe6cfc2a528403a2c08f3cd31a962583e5b2953) | DX39062 |
| 2026-12-30 | [feat(agent): add Automatio web search tool (#24463)](https://github.com/infiniflow/ragflow/commit/24ef96674f290775758d9329d8d71607239c97ac) | shtefcs |
| 2026-12-30 | [fix(deepdoc): rejoin words hyphenated on consecutive PDF lines (#24384)](https://github.com/infiniflow/ragflow/commit/9085f5693d5594bdece5b556d9dc045d37adcd10) | VeerbhadraMahant |
| 2026-12-30 | [fix: Q&A chunk parsing zero chunks (#23118) (#24432)](https://github.com/infiniflow/ragflow/commit/b210c4e0c8216dd0103746a56e6e5e7eaa005312) | zzy89216-gif |
| 2026-12-30 | [fix(web): only keep "<...>" runs that are rendered tags (#23553)](https://github.com/infiniflow/ragflow/commit/854707d6f1fd47043802c90f7889e4cf488ecc3a) | swjtuhuangjunfu |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
