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
| ⭐ **Stars** | 95.6k |
| 🍴 **Forks** | 11.6k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/infiniflow/ragflow/issues) |
| 💻 **Languages** | Go 73% · TypeScript 21% · C++ 3% · Python 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `ai` `ai-agents` `rag` `retrieval-augmented-generation` `agentic-ai` `agentic-retrieval` `agentic-search` `context-management` `knowledge-compilation` `agent-harness` `context-engineering` `harness-engineering` `search-harness` `agent-native-database` `context-engine` `retrieval-harness` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2023-12-12 |
| 📦 **Latest release** | [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 205.1 MB |
| 🌐 **Website** | https://ragflow.io |

## 📦 Recent releases

### [nightly](https://github.com/infiniflow/ragflow/releases/tag/nightly) _(pre-release)_
<sub>2025-12-01 · 1y ago</sub>

> Release nightly created from 692a5a950a5791b2ea9e34fd4ee91314d546f63c at 2026-12-16 13:13:04+00:00

### [v1.1.0](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)
<sub>2026-12-07 · 9d ago</sub>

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
| 2026-12-17 | [feat(web): add MCP server presets with AI/ML API (#23190)](https://github.com/infiniflow/ragflow/commit/e6ca9e1298f86eef84605377e5dba3ac9726cd8b) | Lookoff-AIMLAPI |
| 2026-12-17 | [Fix: Center the data source configuration form horizontally. (#23753)](https://github.com/infiniflow/ragflow/commit/1178b916f8d7056ab9baad068ef898fd85be03ea) | cike8899 |
| 2026-12-17 | [Feat: Standardize the styling of cards across all modules. (#23758)](https://github.com/infiniflow/ragflow/commit/7d764925353c48a11672b764324b72a3862fcd5c) | cike8899 |
| 2026-12-17 | [Fix: Add a tooltip to the conversation title. (#23766)](https://github.com/infiniflow/ragflow/commit/58c87cdb6698d84b670c3fbaa6cca5844ec2ce7e) | cike8899 |
| 2026-12-17 | [Fix: Change the MCP import icon (#23764)](https://github.com/infiniflow/ragflow/commit/7db89e69c1932a8a00bf62f54841e5db0f2147b9) | cike8899 |
| 2026-12-17 | [fix(agent): separate reasoning from OpenAI-compatible answers (#23767)](https://github.com/infiniflow/ragflow/commit/9111773cb4b0b55e819d984d395e521ecd75c274) | W205614 |
| 2026-12-17 | [fix(agent): deliver the webhook request to Begin intact (#23228)](https://github.com/infiniflow/ragflow/commit/00dc6170755ccc061948da70d50ad2965ae0f931) | DavidSche |
| 2026-12-17 | [fix(runtime): keep checkpoint numbers that only overflow in magnitude…](https://github.com/infiniflow/ragflow/commit/3572f77ee530be6259bb191468b87dc631b0a3da) | DavidSche |
| 2026-12-17 | [test(nats): remove two flaky races in embedded JetStream tests (#23756)](https://github.com/infiniflow/ragflow/commit/fb53dc9b4515fb79956d733e13055fe73e605869) | xugangqiang |
| 2026-12-17 | [fix(channels): restore conversations after upgrades (#23690)](https://github.com/infiniflow/ragflow/commit/1dc6996d2d9c59f089d920789eca6556b7e65005) | 6ba3i |

[See all commits ↗](https://github.com/infiniflow/ragflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/infiniflow/ragflow.git
```
