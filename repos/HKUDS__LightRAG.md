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
| ⭐ **Stars** | 41.2k |
| 🍴 **Forks** | 5.9k |
| 🐞 **Open issues + PRs** | [248](https://github.com/HKUDS/LightRAG/issues) |
| 💻 **Languages** | Python 91% · TypeScript 7% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `knowledge-graph` `large-language-models` `retrieval-augmented-generation` `genai` `graphrag` `llm` `rag` `gpt` `docling` `mineru` `ragas` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2024-10-02 |
| 📦 **Latest release** | [v1.5.9rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc2) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 116.9 MB |
| 🌐 **Website** | https://arxiv.org/abs/2410.05779 |

## 📦 Recent releases

### [v1.5.9rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc2)
<sub>2026-12-09 · 7d ago</sub>

> **Important Notes**
> > v1.5.9rc2 is a release candidate. Please test it on a copy of your data before upgrading production.
> >
> > These notes cover the changes since v1.5.9rc1. When upgrading from v1.5.8 or earlier, read the [v1.5.9rc1 notes](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1) first: their Breaking Changes and Upgrade Notes still apply.
> **Highlights**
> **1. `lightrag-mcp`, an MCP adapter for a running server**
> …

### [v1.5.9rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1)
<sub>2026-12-06 · 9d ago</sub>

> **Important Notes**
> > v1.5.9rc1 is a release candidate. Please test it on a copy of your data before upgrading production.
> **Highlights**
> **1. `lightrag`, a command-line client for a running server**
> The new `lightrag` command talks to a running `lightrag-server` over its REST API. It uploads and inserts documents, runs queries, reads document and pipeline status (with `--wait` until processing ends), and deletes or clears documents behind `--yes`. Every command prints one JSON document and returns a meaningful exit code, so it fits scripts, CI jobs and coding agents.
> * It is also published as its own package, **`lightrag-cli`**, whose only dependency is `aiohttp`: `pip install lightrag-cli` installs the client without the server stack. `lightrag-hku` depends on the `lightrag-cli` release of the same version, so a server installation has the command too.
> …

### [v1.5.8](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8)
<sub>2026-11-23 · 22d ago</sub>

> **Important Notes**
> **Highlights**
> **1. Introduces a new storage type: Configuration storage**
> This store holds the key LightRAG configuration. It prepares the ground for gradually moving settings from the .env file into backend storage, and it also lays the foundation for the next step: account and permission management.
> In v1.5.8 configuration storage holds each workspace's **embedding baselines**: for every vector target (entities, relationships, chunks), the embedding space its vectors were written in. **Changing the embedding model on an existing workspace now refuses startup**.
> * **Backends:** `JsonKVStorage`, `PGKVStorage`, `MongoKVStorage` and `OpenSearchKVStorage`, selected with `LIGHTRAG_CONFIG_STORAGE`. Left unset, it follows `LIGHTRAG_KV_STORAGE`, so most deployments need no new setting. `RedisKVStorage` is not admitted, so Redis deployments default to `JsonKVStorage`, with a startup warning.
> …

### [v1.5.8rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc2)
<sub>2026-11-21 · 24d ago</sub>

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
| 2026-12-16 | [Merge pull request #5311 from Shizoqua/fix/api-openai-ollama-provider…](https://github.com/HKUDS/LightRAG/commit/066023eae7b84148b31553cd73f6f09c0f57599e) | danielaskdd |
| 2026-12-16 | [Merge pull request #5313 from Shizoqua/fix/tools-rebuild-vdb-embeddin…](https://github.com/HKUDS/LightRAG/commit/bdf08bbdf54923892bf52c4ea05a324e1a7bff0d) | danielaskdd |
| 2026-12-16 | [Merge pull request #5306 from MEGH06/fix/networkx-kg-false-truncation](https://github.com/HKUDS/LightRAG/commit/e9a27fd923487ddade327e23e8fcd8413218cb31) | danielaskdd |
| 2026-12-16 | [Merge pull request #5301 from xixi-box/fix/issue-5294-2c28779-f5ab4c97](https://github.com/HKUDS/LightRAG/commit/47aaa6a582944168b971ffda39a8baafa14c317c) | danielaskdd |
| 2026-12-16 | [test(openai): keep only the mixed-parts image-rejection case](https://github.com/HKUDS/LightRAG/commit/773df57fc707d669b95f94edd77e21a703e6ee17) | danielaskdd |
| 2026-12-16 | [test(networkx): pin the queued-neighbor truncation branch instead of …](https://github.com/HKUDS/LightRAG/commit/83d858acc2ca4f1a671c28f485fe2c1a1d5b62ce) | danielaskdd |
| 2026-12-16 | [test(tools): yield instead of sleeping in the rebuild-vdb concurrency…](https://github.com/HKUDS/LightRAG/commit/6fe8e784d7dc311deb08a19e0c2781f0419176a7) | danielaskdd |
| 2026-12-16 | [test(openai): record tokenizer calls in the request-limit test](https://github.com/HKUDS/LightRAG/commit/a7979357b4fffcd45c61af459cba8541faa0c375) | danielaskdd |
| 2026-12-16 | [Merge pull request #5305 from qiqixuan-sk/fix/unicode-retrieval-terms](https://github.com/HKUDS/LightRAG/commit/7c5cd5cc8868bc9b5686364257c0560b1f2ef020) | danielaskdd |
| 2026-12-16 | [Merge pull request #5304 from qiqixuan-sk/fix/distinct-chunk-scores](https://github.com/HKUDS/LightRAG/commit/792a899559afbe31261a8dda565eb4fe99e60cc8) | danielaskdd |

[See all commits ↗](https://github.com/HKUDS/LightRAG/commits)

## ⬇️ Get it

```bash
git clone https://github.com/HKUDS/LightRAG.git
```
