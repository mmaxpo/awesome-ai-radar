# HKUDS/LightRAG

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/HKUDS/LightRAG)

> [EMNLP2025] LightRAG: Simple and Fast Retrieval-Augmented Generation

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧠 RAG, memory & chat with your data |
| **Project** | — |
| **Why it's worth a look** | Simple, fast graph-based RAG |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 41.1k |
| 🍴 **Forks** | 5.9k |
| 🐞 **Open issues + PRs** | [232](https://github.com/HKUDS/LightRAG/issues) |
| 💻 **Languages** | Python 91% · TypeScript 7% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `knowledge-graph` `large-language-models` `retrieval-augmented-generation` `genai` `graphrag` `llm` `rag` `gpt` `docling` `mineru` `ragas` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2024-10-02 |
| 📦 **Latest release** | [v1.5.9rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1) — 2026-12-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 131.7 MB |
| 🌐 **Website** | https://arxiv.org/abs/2410.05779 |

## 📦 Recent releases

### [v1.5.9rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1)
<sub>2026-12-06 · yesterday</sub>

> **Important Notes**
> > v1.5.9rc1 is a release candidate. Please test it on a copy of your data before upgrading production.
> **Highlights**
> **1. `lightrag`, a command-line client for a running server**
> The new `lightrag` command talks to a running `lightrag-server` over its REST API. It uploads and inserts documents, runs queries, reads document and pipeline status (with `--wait` until processing ends), and deletes or clears documents behind `--yes`. Every command prints one JSON document and returns a meaningful exit code, so it fits scripts, CI jobs and coding agents.
> * It is also published as its own package, **`lightrag-cli`**, whose only dependency is `aiohttp`: `pip install lightrag-cli` installs the client without the server stack. `lightrag-hku` depends on the `lightrag-cli` release of the same version, so a server installation has the command too.
> …

### [v1.5.8](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8)
<sub>2026-11-23 · 13d ago</sub>

> **Important Notes**
> **Highlights**
> **1. Introduces a new storage type: Configuration storage**
> This store holds the key LightRAG configuration. It prepares the ground for gradually moving settings from the .env file into backend storage, and it also lays the foundation for the next step: account and permission management.
> In v1.5.8 configuration storage holds each workspace's **embedding baselines**: for every vector target (entities, relationships, chunks), the embedding space its vectors were written in. **Changing the embedding model on an existing workspace now refuses startup**.
> * **Backends:** `JsonKVStorage`, `PGKVStorage`, `MongoKVStorage` and `OpenSearchKVStorage`, selected with `LIGHTRAG_CONFIG_STORAGE`. Left unset, it follows `LIGHTRAG_KV_STORAGE`, so most deployments need no new setting. `RedisKVStorage` is not admitted, so Redis deployments default to `JsonKVStorage`, with a startup warning.
> …

### [v1.5.8rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc2)
<sub>2026-11-21 · 15d ago</sub>

> **What's Changed**
> * fix(jina): stop retrying permanent 4xx errors by @Shizoqua in https://github.com/HKUDS/LightRAG/pull/4028
> * fix(pipeline): round-trip sidecar URIs for Windows drive paths by @rtmalikian in https://github.com/HKUDS/LightRAG/pull/4273
> * fix(rerank): stop retrying permanent errors in generic_rerank_api by @danielaskdd in https://github.com/HKUDS/LightRAG/pull/4420
> * fix(query): return the failure shape from aquery_data when no keywords are extracted by @Zhuoxi2000 in https://github.com/HKUDS/LightRAG/pull/4419
> * fix(postgres): give AGE a valid graph name for long or digit-leading workspaces by @zzjiho in https://github.com/HKUDS/LightRAG/pull/4408
> …

### [v1.5.8rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc1)
<sub>2026-11-15 · 22d ago</sub>

> **Important Notes**
> > v1.5.8rc1 is a release candidate. Please test it on a copy of your data before upgrading production.
> **Highlights**
> **1. Configuration storage: LightRAG now remembers which embedding model built your vectors**
> In earlier releases, changing `EMBEDDING_MODEL` or `EMBEDDING_DIM` on an existing deployment failed silently. Depending on the backend, LightRAG either kept the old vectors and returned wrong neighbours, or opened a new, empty vector container (Milvus / Qdrant / PostgreSQL) and served a knowledge graph with no vectors at all.
> v1.5.8 adds a **configuration storage**. It is a small KV namespace (`config`) that holds each workspace's **embedding baselines**: for every vector target (entities, relationships, chunks), the embedding space its vectors were written in. Startup checks the baselines against the current embedding configuration. If the space has changed, the server **refuses to start** and names the target and the way out, instead of serving bad results.
> …

### [v1.5.7](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.7)
<sub>2026-09-02 · 3mo ago</sub>

> **Important Notes**
> **New Feature: Add end-user-facing entry point to WebUI**
> v1.5.7 adds a second, end-user-facing entry — `/workspace` — together with the **branding** and **prompt controls** a deployment needs before it can be handed to real users.
> * A query-only entry for end users: `/workspace`
> * Customizable welcome, login and empty-state pages
> * A global `USER_PROMPT_PREFIX`
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [Merge pull request #4999 from danielaskdd/fix/docx-clause-children-ne…](https://github.com/HKUDS/LightRAG/commit/5d355af92d3964bd5f5e68da8285f5846093065c) | danielaskdd |
| 2026-12-07 | [fix(docx): the nesting-pass check also covers the headings the repair…](https://github.com/HKUDS/LightRAG/commit/c31826bbf8b45d723529be3e3e5777fa13a2faea) | danielaskdd |
| 2026-12-07 | [Merge pull request #5006 from danielaskdd/docs/deprecate-opensearch-s…](https://github.com/HKUDS/LightRAG/commit/65283aac39dfab234163ceaa37d7d7560bb70f7f) | danielaskdd |
| 2026-12-07 | [docs: deprecate the OpenSearch storages, to be removed in 2.0](https://github.com/HKUDS/LightRAG/commit/6b24d0ec2937aeeb7547edec83acc96c43ed0ccc) | danielaskdd |
| 2026-12-07 | [fix(docx): decline a dotted-family repair the next nesting pass would…](https://github.com/HKUDS/LightRAG/commit/e38b89a253ab70f5bb1511a1e8c02b475ace2cf7) | danielaskdd |
| 2026-12-07 | [Merge pull request #5005 from chaitanya0305/fix/extraction-record-typ…](https://github.com/HKUDS/LightRAG/commit/f5273f30c63b3d76eb64762c85626b4938aec196) | danielaskdd |
| 2026-12-07 | [fix(extraction): keep the inline record splitters lowercase-only](https://github.com/HKUDS/LightRAG/commit/cb42cea1d828d8975b778b93988c565bc04bb3d3) | danielaskdd |
| 2026-12-07 | [fix(docx): keep a dotted heading's subtree in the clause scope; repai…](https://github.com/HKUDS/LightRAG/commit/6c321dc348f3ed72cea2087bc18a30a78b611987) | danielaskdd |
| 2026-12-07 | [fix(extraction): match the text-mode record type in any case](https://github.com/HKUDS/LightRAG/commit/d74ca9441284d6670a8b98674e03a4ab7c6d7cfc) | chaitanya0305 |
| 2026-12-07 | [fix(docx): an unclaimed dotted heading or a restarted clause number r…](https://github.com/HKUDS/LightRAG/commit/26a33f3abfae0bfc14cdf63e07f165fa87c4c81f) | danielaskdd |

[See all commits ↗](https://github.com/HKUDS/LightRAG/commits)

## ⬇️ Get it

```bash
git clone https://github.com/HKUDS/LightRAG.git
```
