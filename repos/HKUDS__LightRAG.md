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
| ⭐ **Stars** | 41.3k |
| 🍴 **Forks** | 6.0k |
| 🐞 **Open issues + PRs** | [348](https://github.com/HKUDS/LightRAG/issues) |
| 💻 **Languages** | Python 92% · TypeScript 7% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `knowledge-graph` `large-language-models` `retrieval-augmented-generation` `genai` `graphrag` `llm` `rag` `gpt` `docling` `mineru` `ragas` |
| 🕒 **Last activity** | 2026-12-22 (yesterday) |
| 📅 **Created** | 2024-10-02 |
| 📦 **Latest release** | [v1.5.9rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc2) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 118.5 MB |
| 🌐 **Website** | https://arxiv.org/abs/2410.05779 |

## 📦 Recent releases

### [v1.5.9rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc2)
<sub>2026-12-09 · 14d ago</sub>

> **Important Notes**
> > v1.5.9rc2 is a release candidate. Please test it on a copy of your data before upgrading production.
> >
> > These notes cover the changes since v1.5.9rc1. When upgrading from v1.5.8 or earlier, read the [v1.5.9rc1 notes](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1) first: their Breaking Changes and Upgrade Notes still apply.
> **Highlights**
> **1. `lightrag-mcp`, an MCP adapter for a running server**
> …

### [v1.5.9rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1)
<sub>2026-12-06 · 17d ago</sub>

> **Important Notes**
> > v1.5.9rc1 is a release candidate. Please test it on a copy of your data before upgrading production.
> **Highlights**
> **1. `lightrag`, a command-line client for a running server**
> The new `lightrag` command talks to a running `lightrag-server` over its REST API. It uploads and inserts documents, runs queries, reads document and pipeline status (with `--wait` until processing ends), and deletes or clears documents behind `--yes`. Every command prints one JSON document and returns a meaningful exit code, so it fits scripts, CI jobs and coding agents.
> * It is also published as its own package, **`lightrag-cli`**, whose only dependency is `aiohttp`: `pip install lightrag-cli` installs the client without the server stack. `lightrag-hku` depends on the `lightrag-cli` release of the same version, so a server installation has the command too.
> …

### [v1.5.8](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8)
<sub>2026-11-23 · 1mo ago</sub>

> **Important Notes**
> **Highlights**
> **1. Introduces a new storage type: Configuration storage**
> This store holds the key LightRAG configuration. It prepares the ground for gradually moving settings from the .env file into backend storage, and it also lays the foundation for the next step: account and permission management.
> In v1.5.8 configuration storage holds each workspace's **embedding baselines**: for every vector target (entities, relationships, chunks), the embedding space its vectors were written in. **Changing the embedding model on an existing workspace now refuses startup**.
> * **Backends:** `JsonKVStorage`, `PGKVStorage`, `MongoKVStorage` and `OpenSearchKVStorage`, selected with `LIGHTRAG_CONFIG_STORAGE`. Left unset, it follows `LIGHTRAG_KV_STORAGE`, so most deployments need no new setting. `RedisKVStorage` is not admitted, so Redis deployments default to `JsonKVStorage`, with a startup warning.
> …

### [v1.5.8rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc2)
<sub>2026-11-21 · 1mo ago</sub>

> **What's Changed**
> * fix(jina): stop retrying permanent 4xx errors by @Shizoqua in https://github.com/HKUDS/LightRAG/pull/4028
> * fix(pipeline): round-trip sidecar URIs for Windows drive paths by @rtmalikian in https://github.com/HKUDS/LightRAG/pull/4273
> * fix(rerank): stop retrying permanent errors in generic_rerank_api by @danielaskdd in https://github.com/HKUDS/LightRAG/pull/4420
> * fix(query): return the failure shape from aquery_data when no keywords are extracted by @Zhuoxi2000 in https://github.com/HKUDS/LightRAG/pull/4419
> * fix(postgres): give AGE a valid graph name for long or digit-leading workspaces by @zzjiho in https://github.com/HKUDS/LightRAG/pull/4408
> …

### [v1.5.8rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc1)
<sub>2026-11-15 · 1mo ago</sub>

> **Important Notes**
> > v1.5.8rc1 is a release candidate. Please test it on a copy of your data before upgrading production.
> **Highlights**
> **1. Configuration storage: LightRAG now remembers which embedding model built your vectors**
> In earlier releases, changing `EMBEDDING_MODEL` or `EMBEDDING_DIM` on an existing deployment failed silently. Depending on the backend, LightRAG either kept the old vectors and returned wrong neighbours, or opened a new, empty vector container (Milvus / Qdrant / PostgreSQL) and served a knowledge graph with no vectors at all.
> v1.5.8 adds a **configuration storage**. It is a small KV namespace (`config`) that holds each workspace's **embedding baselines**: for every vector target (entities, relationships, chunks), the embedding space its vectors were written in. Startup checks the baselines against the current embedding configuration. If the space has changed, the server **refuses to start** and names the target and the way out, instead of serving bad results.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [Merge pull request #5479 from lin833532-crypto/perf/skip-single-group…](https://github.com/HKUDS/LightRAG/commit/b0ca8a0e2af907561d347cca3b789fed0900b97f) | danielaskdd |
| 2026-12-22 | [test(chunker): fold the percentile rounding case into the span table](https://github.com/HKUDS/LightRAG/commit/d17f183f58da2504254c46b3ae540543de060dcc) | danielaskdd |
| 2026-12-22 | [fix(chunker): keep the distance path when the chunk-count percentile …](https://github.com/HKUDS/LightRAG/commit/78d751073b4de5c04363335272764753486b3798) | danielaskdd |
| 2026-12-22 | [Merge pull request #5440 from shengwei-peng/fix/embed-validate-uninde…](https://github.com/HKUDS/LightRAG/commit/f1e9c39c535d9fb459bf52e8aa1fbe1b6fa1e343) | danielaskdd |
| 2026-12-22 | [Merge pull request #5515 from danielaskdd/fix/webui-mock-module-insta…](https://github.com/HKUDS/LightRAG/commit/47a56276fb4cb09a75b00cae3890220cd6d9d8c7) | danielaskdd |
| 2026-12-22 | [perf(chunker): skip embeddings for any target of at most one group](https://github.com/HKUDS/LightRAG/commit/141077999933e8db991c228825d3473d2fe12288) | danielaskdd |
| 2026-12-22 | [fix(llm): name the gateway error when an embedding response has no data](https://github.com/HKUDS/LightRAG/commit/78e2fdfcc8e7f2eabeb90caaa8b95824e36666fb) | danielaskdd |
| 2026-12-22 | [test(webui): share one store instance between a test and its page](https://github.com/HKUDS/LightRAG/commit/5cc0b90d3a5c569a270d9313183c6900d2bdcad7) | danielaskdd |
| 2026-12-22 | [Merge pull request #5433 from MEGH06/fix/strip-stray-opener](https://github.com/HKUDS/LightRAG/commit/a498fd2a42ae920e0e361ed5cbfe7df59aaea2cd) | danielaskdd |
| 2026-12-22 | [Merge pull request #4603 from MohammadHijjawi97/fix/networkx-graph-ed…](https://github.com/HKUDS/LightRAG/commit/7653a944ed8ff9298b3b9962af945123da8813cf) | danielaskdd |

[See all commits ↗](https://github.com/HKUDS/LightRAG/commits)

## ⬇️ Get it

```bash
git clone https://github.com/HKUDS/LightRAG.git
```
