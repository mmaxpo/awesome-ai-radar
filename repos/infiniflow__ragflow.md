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
| ⭐ **Stars** | 95.4k |
| 🍴 **Forks** | 11.6k |
| 🐞 **Open issues + PRs** | [1.4k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 21% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 201.5 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from f06a6cca24cf30bc11ddcc27f05e4d5c80f3787b at 2026-12-09 13:14:20+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 2d ago</sub>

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
| 2026-12-09 | [Unify PDF parse_method and layout_recognizer for DeepDoc and MinerU (…](https://github.com/infiniflow/ragflow/commit/848d5d4e98a37a0f7978b9f0fe76e338d53a9f55) | xugangqiang |
| 2026-12-09 | [Fix: The collapse/expand icon on the left side of the top-level menu …](https://github.com/infiniflow/ragflow/commit/f06a6cca24cf30bc11ddcc27f05e4d5c80f3787b) | cike8899 |
| 2026-12-09 | [add server type for deepdoc server (#23399)](https://github.com/infiniflow/ragflow/commit/1d24a43b9dc6ea01b80ef222a5fa53e8cc2cb27e) | JinHai-CN |
| 2026-12-09 | [fix(ingestion): preserve structured lifecycle failures (#23356)](https://github.com/infiniflow/ragflow/commit/0068e62f668232d0ec4cf1ac84fa5f42ff135125) | 6ba3i |
| 2026-12-09 | [Fix: runagent permission update (#23389)](https://github.com/infiniflow/ragflow/commit/f4731b641d2117a9566c002973bafbc73e58d120) | flyingwhit |
| 2026-12-09 | [refactor(ingestion): remove the unwired NER extractor and SPACY confi…](https://github.com/infiniflow/ragflow/commit/00fbb9bd4a35a58750d8532573cf08995f4e1872) | justrightnow |
| 2026-12-09 | [fix syncer port in heartbeat (#23396)](https://github.com/infiniflow/ragflow/commit/d6814e78e0f1d38c9f5570c54c54cb257af5a0d3) | JinHai-CN |
| 2026-12-09 | [fix(ingestor): report the configured HTTP port in heartbeats (#23393)](https://github.com/infiniflow/ragflow/commit/71bb25ca332a254f9a0eea3d3eea385cfb1b55c7) | xugangqiang |
| 2026-12-09 | [Fix: The agent webhook reported an error Cannot read properties of un…](https://github.com/infiniflow/ragflow/commit/fc5b8b99cca14e5f885e93d2af0923ad2df99c5e) | cike8899 |
| 2026-12-09 | [fix(web): keep tree-view hover background within the row (#23392)](https://github.com/infiniflow/ragflow/commit/a06b1c5182b349dd488565a297f7adbb67475bb7) | dcc123456 |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
