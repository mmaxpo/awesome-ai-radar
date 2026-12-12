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
| 🐞 **Open issues + PRs** | [237](https://github.com/HKUDS/LightRAG/issues) |
| 💻 **Languages** | Python 91% · TypeScript 7% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `knowledge-graph` `large-language-models` `retrieval-augmented-generation` `genai` `graphrag` `llm` `rag` `gpt` `docling` `mineru` `ragas` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2024-10-02 |
| 📦 **Latest release** | [v1.5.9rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc2) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 115.3 MB |
| 🌐 **Website** | https://arxiv.org/abs/2410.05779 |

## 📦 Recent releases

### [v1.5.9rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc2)
<sub>2026-12-09 · 3d ago</sub>

> **Important Notes**
> > v1.5.9rc2 is a release candidate. Please test it on a copy of your data before upgrading production.
> >
> > These notes cover the changes since v1.5.9rc1. When upgrading from v1.5.8 or earlier, read the [v1.5.9rc1 notes](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1) first: their Breaking Changes and Upgrade Notes still apply.
> **Highlights**
> **1. `lightrag-mcp`, an MCP adapter for a running server**
> …

### [v1.5.9rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1)
<sub>2026-12-06 · 6d ago</sub>

> **Important Notes**
> > v1.5.9rc1 is a release candidate. Please test it on a copy of your data before upgrading production.
> **Highlights**
> **1. `lightrag`, a command-line client for a running server**
> The new `lightrag` command talks to a running `lightrag-server` over its REST API. It uploads and inserts documents, runs queries, reads document and pipeline status (with `--wait` until processing ends), and deletes or clears documents behind `--yes`. Every command prints one JSON document and returns a meaningful exit code, so it fits scripts, CI jobs and coding agents.
> * It is also published as its own package, **`lightrag-cli`**, whose only dependency is `aiohttp`: `pip install lightrag-cli` installs the client without the server stack. `lightrag-hku` depends on the `lightrag-cli` release of the same version, so a server installation has the command too.
> …

### [v1.5.8](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8)
<sub>2026-11-23 · 18d ago</sub>

> **Important Notes**
> **Highlights**
> **1. Introduces a new storage type: Configuration storage**
> This store holds the key LightRAG configuration. It prepares the ground for gradually moving settings from the .env file into backend storage, and it also lays the foundation for the next step: account and permission management.
> In v1.5.8 configuration storage holds each workspace's **embedding baselines**: for every vector target (entities, relationships, chunks), the embedding space its vectors were written in. **Changing the embedding model on an existing workspace now refuses startup**.
> * **Backends:** `JsonKVStorage`, `PGKVStorage`, `MongoKVStorage` and `OpenSearchKVStorage`, selected with `LIGHTRAG_CONFIG_STORAGE`. Left unset, it follows `LIGHTRAG_KV_STORAGE`, so most deployments need no new setting. `RedisKVStorage` is not admitted, so Redis deployments default to `JsonKVStorage`, with a startup warning.
> …

### [v1.5.8rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc2)
<sub>2026-11-21 · 21d ago</sub>

> **What's Changed**
> * fix(jina): stop retrying permanent 4xx errors by @Shizoqua in https://github.com/HKUDS/LightRAG/pull/4028
> * fix(pipeline): round-trip sidecar URIs for Windows drive paths by @rtmalikian in https://github.com/HKUDS/LightRAG/pull/4273
> * fix(rerank): stop retrying permanent errors in generic_rerank_api by @danielaskdd in https://github.com/HKUDS/LightRAG/pull/4420
> * fix(query): return the failure shape from aquery_data when no keywords are extracted by @Zhuoxi2000 in https://github.com/HKUDS/LightRAG/pull/4419
> * fix(postgres): give AGE a valid graph name for long or digit-leading workspaces by @zzjiho in https://github.com/HKUDS/LightRAG/pull/4408
> …

### [v1.5.8rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc1)
<sub>2026-11-15 · 27d ago</sub>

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
| 2026-12-12 | [Merge pull request #5171 from Vicnik02/perf/neo4j-edges-batch-single-…](https://github.com/HKUDS/LightRAG/commit/d49e7f5435eae27286c3427436bbb4402c3a1ecf) | danielaskdd |
| 2026-12-12 | [Merge pull request #5168 from chuiwenwei/fix/markdown-unclosed-equati…](https://github.com/HKUDS/LightRAG/commit/ab27bcdf232fad9bd9c9757e017ccc08ab41a25a) | danielaskdd |
| 2026-12-12 | [Merge pull request #5170 from remote-controlled-man/codex/prflow-a804…](https://github.com/HKUDS/LightRAG/commit/42e5e05587845e9e6d8e3c7c7f49494a4ab36e52) | danielaskdd |
| 2026-12-12 | [test(neo4j): fold the one-record batch case into the defaults test](https://github.com/HKUDS/LightRAG/commit/1bbaf0d5dcd1c446807f4e6f1b2a35d932c153ca) | danielaskdd |
| 2026-12-12 | [fix(parser): stop an unclosed equation at backtick fences only](https://github.com/HKUDS/LightRAG/commit/5c698de060133c75373586149b6c7bee443191c5) | danielaskdd |
| 2026-12-12 | [perf(neo4j): return get_edges_batch as one record](https://github.com/HKUDS/LightRAG/commit/9554ff04062f5800149126c9ca1461dbcbd90550) | Vicnik02 |
| 2026-12-12 | [fix(cli): preserve upload results when an HTTP error body cannot be d…](https://github.com/HKUDS/LightRAG/commit/e3b242022875142c59aaedaa1bd75c02095c60da) | remote-controlled-man |
| 2026-12-12 | [fix(parser): stop an unclosed block equation at a code fence](https://github.com/HKUDS/LightRAG/commit/eab7f2a1e2c2a1907a1164ed78d0ab399ca05da4) | chuiwenwei |
| 2026-12-12 | [Bump API version to 0362](https://github.com/HKUDS/LightRAG/commit/40a1c074acbe17edfc52d0ca223b48791a8d424d) | danielaskdd |
| 2026-12-12 | [Merge pull request #5148 from XAE-A-Xii/fix/legacy-rtf-text](https://github.com/HKUDS/LightRAG/commit/b5ba1fe346150d5aeb40d179c98476b341b7dce4) | danielaskdd |

[See all commits ↗](https://github.com/HKUDS/LightRAG/commits)

## ⬇️ Get it

```bash
git clone https://github.com/HKUDS/LightRAG.git
```
