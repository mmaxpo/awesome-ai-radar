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
| 🐞 **Open issues + PRs** | [238](https://github.com/HKUDS/LightRAG/issues) |
| 💻 **Languages** | Python 91% · TypeScript 7% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `knowledge-graph` `large-language-models` `retrieval-augmented-generation` `genai` `graphrag` `llm` `rag` `gpt` `docling` `mineru` `ragas` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2024-10-02 |
| 📦 **Latest release** | [v1.5.9rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc2) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 114.6 MB |
| 🌐 **Website** | https://arxiv.org/abs/2410.05779 |

## 📦 Recent releases

### [v1.5.9rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc2)
<sub>2026-12-09 · 2d ago</sub>

> **Important Notes**
> > v1.5.9rc2 is a release candidate. Please test it on a copy of your data before upgrading production.
> >
> > These notes cover the changes since v1.5.9rc1. When upgrading from v1.5.8 or earlier, read the [v1.5.9rc1 notes](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1) first: their Breaking Changes and Upgrade Notes still apply.
> **Highlights**
> **1. `lightrag-mcp`, an MCP adapter for a running server**
> …

### [v1.5.9rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1)
<sub>2026-12-06 · 5d ago</sub>

> **Important Notes**
> > v1.5.9rc1 is a release candidate. Please test it on a copy of your data before upgrading production.
> **Highlights**
> **1. `lightrag`, a command-line client for a running server**
> The new `lightrag` command talks to a running `lightrag-server` over its REST API. It uploads and inserts documents, runs queries, reads document and pipeline status (with `--wait` until processing ends), and deletes or clears documents behind `--yes`. Every command prints one JSON document and returns a meaningful exit code, so it fits scripts, CI jobs and coding agents.
> * It is also published as its own package, **`lightrag-cli`**, whose only dependency is `aiohttp`: `pip install lightrag-cli` installs the client without the server stack. `lightrag-hku` depends on the `lightrag-cli` release of the same version, so a server installation has the command too.
> …

### [v1.5.8](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8)
<sub>2026-11-23 · 17d ago</sub>

> **Important Notes**
> **Highlights**
> **1. Introduces a new storage type: Configuration storage**
> This store holds the key LightRAG configuration. It prepares the ground for gradually moving settings from the .env file into backend storage, and it also lays the foundation for the next step: account and permission management.
> In v1.5.8 configuration storage holds each workspace's **embedding baselines**: for every vector target (entities, relationships, chunks), the embedding space its vectors were written in. **Changing the embedding model on an existing workspace now refuses startup**.
> * **Backends:** `JsonKVStorage`, `PGKVStorage`, `MongoKVStorage` and `OpenSearchKVStorage`, selected with `LIGHTRAG_CONFIG_STORAGE`. Left unset, it follows `LIGHTRAG_KV_STORAGE`, so most deployments need no new setting. `RedisKVStorage` is not admitted, so Redis deployments default to `JsonKVStorage`, with a startup warning.
> …

### [v1.5.8rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc2)
<sub>2026-11-21 · 20d ago</sub>

> **What's Changed**
> * fix(jina): stop retrying permanent 4xx errors by @Shizoqua in https://github.com/HKUDS/LightRAG/pull/4028
> * fix(pipeline): round-trip sidecar URIs for Windows drive paths by @rtmalikian in https://github.com/HKUDS/LightRAG/pull/4273
> * fix(rerank): stop retrying permanent errors in generic_rerank_api by @danielaskdd in https://github.com/HKUDS/LightRAG/pull/4420
> * fix(query): return the failure shape from aquery_data when no keywords are extracted by @Zhuoxi2000 in https://github.com/HKUDS/LightRAG/pull/4419
> * fix(postgres): give AGE a valid graph name for long or digit-leading workspaces by @zzjiho in https://github.com/HKUDS/LightRAG/pull/4408
> …

### [v1.5.8rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc1)
<sub>2026-11-15 · 26d ago</sub>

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
| 2026-12-11 | [Merge pull request #5136 from abhisheksharma001/fix/empty-table-keeps…](https://github.com/HKUDS/LightRAG/commit/4e89fe41e85d860d353dbef38b44811ae2c5495f) | danielaskdd |
| 2026-12-11 | [test(parser): pin that only a kept caption records a dropped table's …](https://github.com/HKUDS/LightRAG/commit/d3ed38ac468c13b633694fdefdb3a9182f9ba6f7) | danielaskdd |
| 2026-12-11 | [Merge pull request #5135 from abhisheksharma001/fix/mineru-dropped-ca…](https://github.com/HKUDS/LightRAG/commit/90d43412ec074a7ff6221037a779db352a2c7c2e) | danielaskdd |
| 2026-12-11 | [Merge pull request #5141 from MohammadHijjawi97/fix/anthropic-bedrock…](https://github.com/HKUDS/LightRAG/commit/65b8d7fd4d076c8bce1b373fcd15634817956f83) | danielaskdd |
| 2026-12-11 | [Merge pull request #5139 from LoniKarmon/autofix/20261210-222021-hkud…](https://github.com/HKUDS/LightRAG/commit/2e4775be2ebfa1f144a1749bcedcef942a08b87b) | danielaskdd |
| 2026-12-11 | [docs(parser): say a MinerU caption entry is a caption block, not a line](https://github.com/HKUDS/LightRAG/commit/0b8c85f86930d3bdf63da854308b5dde95b0f564) | danielaskdd |
| 2026-12-11 | [fix(llm): drop blank history system turns; fold Bedrock test into usa…](https://github.com/HKUDS/LightRAG/commit/f53e3d6e3b0630a8c0ba93e8a94a1e6f054c7fdc) | danielaskdd |
| 2026-12-11 | [test(parser): drop the duplicate default-language notebook case](https://github.com/HKUDS/LightRAG/commit/10a59ca958c25d89921a22d4129f43af72c09661) | danielaskdd |
| 2026-12-11 | [Merge pull request #5140 from xixi-box/fix/issue-2581-f33d049-d6320565](https://github.com/HKUDS/LightRAG/commit/b05a5654e7d8c9608f890bacc465d52a09a46155) | danielaskdd |
| 2026-12-11 | [Merge pull request #5137 from remote-controlled-man/codex/prflow-ac14…](https://github.com/HKUDS/LightRAG/commit/900f52629679f91ba567a0f64bb0c600f0a34180) | danielaskdd |

[See all commits ↗](https://github.com/HKUDS/LightRAG/commits)

## ⬇️ Get it

```bash
git clone https://github.com/HKUDS/LightRAG.git
```
