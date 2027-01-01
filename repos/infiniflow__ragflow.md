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
| ⭐ **Stars** | 97.5k |
| 🍴 **Forks** | 12.0k |
| 🐞 **Open issues + PRs** | [685](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 72% · TypeScript 23% · C++ 2% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 217.5 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 665a2f20c93d236b875df0ccf9f5102f536be30d at 2027-01-01 13:11:48+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 25d ago</sub>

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
| 2027-01-01 | [fix(deepdoc) remove unused debug printout (#24686)](https://github.com/infiniflow/ragflow/commit/665a2f20c93d236b875df0ccf9f5102f536be30d) | JinHai-CN |
| 2027-01-01 | [fix(deepdoc) sync from EE (#24679)](https://github.com/infiniflow/ragflow/commit/755e64b16d10599ec56565c2780450ea245c69e5) | JinHai-CN |
| 2027-01-01 | [fix(deepdoc) sync from EE (#24676)](https://github.com/infiniflow/ragflow/commit/cca3edfd1362fc411f8e563755f627ffd8dda56c) | JinHai-CN |
| 2027-01-01 | [Refactor: move user deletion into admin (#24674)](https://github.com/infiniflow/ragflow/commit/da456d7762a53f10a5a5c45acc754d0c737d71ba) | wangq8 |
| 2026-12-31 | [Fix tool and tests (#24636)](https://github.com/infiniflow/ragflow/commit/ede0799eefc7231498012a309b0cfc75c3f14d9f) | wangq8 |
| 2026-12-31 | [fix(agent): isolate generated files in nested agent tool results (#24…](https://github.com/infiniflow/ragflow/commit/a8d102aa08bb39cb83618108d10ac37aa6e7b949) | WangJinyangX |
| 2026-12-31 | [fix(ingestion): keep a late worker from settling a re-parsed task (#2…](https://github.com/infiniflow/ragflow/commit/37b236e21f7cd331ddfbfc8c69f7e52b1c50ec2d) | Junead04 |
| 2026-12-31 | [feat: add Guts Verse as a model provider (#24437)](https://github.com/infiniflow/ragflow/commit/6faf387cd72e877c9105c14a71bfca335787a155) | bynguts |
| 2026-12-31 | [feat: add Lebrel as a model provider (#24259)](https://github.com/infiniflow/ragflow/commit/df2fdb7b64b19992e3ad5a396d13983aa5d08533) | olivervr3 |
| 2026-12-31 | [chore(deps): bump ws from 8.23.1 to 8.23.4 in /internal/channels/what…](https://github.com/infiniflow/ragflow/commit/d8a33069c8102ae4b33b2cbd22583982279fdd42) | dependabot[bot] |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
