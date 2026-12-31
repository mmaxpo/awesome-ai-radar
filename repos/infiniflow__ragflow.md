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
| ⭐ **Stars** | 97.4k |
| 🍴 **Forks** | 11.9k |
| 🐞 **Open issues + PRs** | [640](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 72% · TypeScript 23% · C++ 2% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 217.8 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 7f054ecaa10dcad7a5bfc2f388dd58c88f1c77d8 at 2026-12-30 13:11:33+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 24d ago</sub>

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
| 2026-12-31 | [chore(deps): bump ws from 8.23.1 to 8.23.4 in /internal/channels/what…](https://github.com/infiniflow/ragflow/commit/d8a33069c8102ae4b33b2cbd22583982279fdd42) | dependabot[bot] |
| 2026-12-31 | [fix(file): remove MAX_FILE_NUM_PER_USER (#24620)](https://github.com/infiniflow/ragflow/commit/304f59d685d5dc98ec09d56b8fd7b4da876bf565) | Lynn-Inf |
| 2026-12-31 | [fix(web): portal hover card content to escape clipping containers (#2…](https://github.com/infiniflow/ragflow/commit/f604b5740a01a05b4060477671e70f2758e798a9) | cike8899 |
| 2026-12-31 | [fix(chunker): preserve PDF layout in text chunk previews (#24615)](https://github.com/infiniflow/ragflow/commit/e56573849c4a693385eaded5ed9b01483d3678e6) | jay77721 |
| 2026-12-31 | [feat(ee-sync): add manual knowledge graph editing with version histor…](https://github.com/infiniflow/ragflow/commit/408bc70b7eeaaefa46231700137d9544c0e14438) | qinling0210 |
| 2026-12-31 | [fix(storage): honor the configured GCS bucket and prefix_path (#24558)](https://github.com/infiniflow/ragflow/commit/4094dc7902d8f259240bb30af78f17c5ff120a88) | filippolmt |
| 2026-12-31 | [fix(parser): resolve regional XLSX date and time formats before chunk…](https://github.com/infiniflow/ragflow/commit/f5b91c03418899f49ac5a18b6b3d9ddf0ffc92c7) | lucky-y8 |
| 2026-12-31 | [fix(agent): preserve completed Loop body outputs across user input pa…](https://github.com/infiniflow/ragflow/commit/6de144f332f29066f91fe74a41d68775e66f999c) | WangJinyangX |
| 2026-12-31 | [fix(sdk): keep Session history aliases synchronized after update (#24…](https://github.com/infiniflow/ragflow/commit/a1261f8d129f20fd408fcdfda290b5cd34db0226) | HaseebUllahButt |
| 2026-12-31 | [fix(retrieval): keep doc_aggs order stable for documents with equal c…](https://github.com/infiniflow/ragflow/commit/e50b791a7c8cf3bf9f3d42483107c670b5d91ea1) | yan-debuger |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
