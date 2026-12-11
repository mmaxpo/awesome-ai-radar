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
| 💻 **Languages** | Go 73% · TypeScript 20% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 202.4 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from fd3ad51bc307a177ad13fe66a9a89d2f899e353d at 2026-12-11 13:16:03+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 4d ago</sub>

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
| 2026-12-11 | [fix(document): finish reparsing after request cancellation (#23505)](https://github.com/infiniflow/ragflow/commit/fd3ad51bc307a177ad13fe66a9a89d2f899e353d) | jay77721 |
| 2026-12-11 | [Add OCR model to default model settings (#23496)](https://github.com/infiniflow/ragflow/commit/719b18cf43b1ac12e3a7b28923034d570095994a) | xugangqiang |
| 2026-12-11 | [fix(ollama): send tool_calls arguments as object in request payloads …](https://github.com/infiniflow/ragflow/commit/6b0bd09e885fb790638a31b66aa4c68d2670358a) | Wang-Zephyr |
| 2026-12-11 | [fix(syncer): keep same-day edits of sitemap pages with a date-only <l…](https://github.com/infiniflow/ragflow/commit/a4e386dfc1e9ce334872a8d52c55a934b361df1a) | tanishqbaweja |
| 2026-12-11 | [fix(retrieval): aggregate source documents by document ID (#21544)](https://github.com/infiniflow/ragflow/commit/3d6cdf11dcbcc682341d0b71e102dfae3a86b9b7) | linkangjun |
| 2026-12-11 | [fix(syncer): keep Notion pages edited in the minute the previous sync…](https://github.com/infiniflow/ragflow/commit/72f499d892cf5979f3ddbae1f7fff72d2ded36b9) | tanishqbaweja |
| 2026-12-11 | [fix(web): stop retrying failed SSE reads (#20769)](https://github.com/infiniflow/ragflow/commit/370112a48befeb541d55059b14259768db329e10) | Arthur031221 |
| 2026-12-11 | [fix(web): deduplicate tags within a single input batch (#20766)](https://github.com/infiniflow/ragflow/commit/9e17e3f664e1b169e5c6e34978f902ef9239bdae) | rudycelekli |
| 2026-12-11 | [fix(web): include textarea borders in automatic height measurements (…](https://github.com/infiniflow/ragflow/commit/f507505d5f5c5ebd492dfd83f68a214bcc81a988) | rudycelekli |
| 2026-12-11 | [fix(web): hide pause indicators when streaming resumes (#20763)](https://github.com/infiniflow/ragflow/commit/e0c4506c53d5cd271d24425f64024c00d0aee249) | rudycelekli |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
