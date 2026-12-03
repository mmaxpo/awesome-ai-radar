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
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 198.6 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 270c86f5701fe1952b2d9acabaa710c44943b77b at 2026-12-02 13:14:38+00:00

### [v1.0.0](https://github.com/infiniflow/ragflow/releases/tag/v1.0.0)
<sub>2026-11-06 · 26d ago</sub>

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
| 2026-12-03 | [fix(server): provide nocgo fallback for deepdoc server registration (…](https://github.com/infiniflow/ragflow/commit/50d335c48b9c08dc206ce8f6ff3a93a2a4d32e02) | ccclucky |
| 2026-12-03 | [Feat: Move BulkOperateBar to the bottom of the page (#23084)](https://github.com/infiniflow/ragflow/commit/96e3b1166aeed73a765775c5c61c1f88df8fd2f1) | cike8899 |
| 2026-12-03 | [feat(user-setting): add ee-stub seams for model groups entry and type…](https://github.com/infiniflow/ragflow/commit/7bf01048bf4d2f0667198ed099870988af79821e) | dcc123456 |
| 2026-12-03 | [Refactor: relocate ingestion progress store under internal/service (#…](https://github.com/infiniflow/ragflow/commit/1b350c4c5b28a29a0eaaf44fe528a96d56f40c74) | xugangqiang |
| 2026-12-02 | [add ingestor HTTP server (#23089)](https://github.com/infiniflow/ragflow/commit/dd7018cd85dcb8b04ef21fb64c6e4783f8624fd8) | JinHai-CN |
| 2026-12-02 | [refactor (#23080)](https://github.com/infiniflow/ragflow/commit/270c86f5701fe1952b2d9acabaa710c44943b77b) | JinHai-CN |
| 2026-12-02 | [docs(admin): use actual runtime service type names in LIST SERVICES (…](https://github.com/infiniflow/ragflow/commit/04ec26ebbde3e2446d93d8bc7673126308d6f26e) | justrightnow |
| 2026-12-02 | [Resolve workflow embeddings in the shared dataset's tenant (#22968)](https://github.com/infiniflow/ragflow/commit/a97301275033c70588c14a9ecaa8a4bf8768bcf5) | xixi-box |
| 2026-12-02 | [fix: make web embed sessions read-only in history (#23073)](https://github.com/infiniflow/ragflow/commit/fae8c42b0a691633cce2026280cdfb86094dbaac) | wangq8 |
| 2026-12-02 | [test(cli/utils): cover API path and query escaping (#23012)](https://github.com/infiniflow/ragflow/commit/fe53f2b19c8cf61918da36e2f0abb1a68f042e0b) | justrightnow |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
