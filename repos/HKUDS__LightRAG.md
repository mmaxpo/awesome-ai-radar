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
| 🐞 **Open issues + PRs** | [233](https://github.com/HKUDS/LightRAG/issues) |
| 💻 **Languages** | Python 91% · TypeScript 7% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `knowledge-graph` `large-language-models` `retrieval-augmented-generation` `genai` `graphrag` `llm` `rag` `gpt` `docling` `mineru` `ragas` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2024-10-02 |
| 📦 **Latest release** | [v1.5.9rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc2) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 116.0 MB |
| 🌐 **Website** | https://arxiv.org/abs/2410.05779 |

## 📦 Recent releases

### [v1.5.9rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc2)
<sub>2026-12-09 · yesterday</sub>

> **Important Notes**
> > v1.5.9rc2 is a release candidate. Please test it on a copy of your data before upgrading production.
> >
> > These notes cover the changes since v1.5.9rc1. When upgrading from v1.5.8 or earlier, read the [v1.5.9rc1 notes](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1) first: their Breaking Changes and Upgrade Notes still apply.
> **Highlights**
> **1. `lightrag-mcp`, an MCP adapter for a running server**
> …

### [v1.5.9rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1)
<sub>2026-12-06 · 4d ago</sub>

> **Important Notes**
> > v1.5.9rc1 is a release candidate. Please test it on a copy of your data before upgrading production.
> **Highlights**
> **1. `lightrag`, a command-line client for a running server**
> The new `lightrag` command talks to a running `lightrag-server` over its REST API. It uploads and inserts documents, runs queries, reads document and pipeline status (with `--wait` until processing ends), and deletes or clears documents behind `--yes`. Every command prints one JSON document and returns a meaningful exit code, so it fits scripts, CI jobs and coding agents.
> * It is also published as its own package, **`lightrag-cli`**, whose only dependency is `aiohttp`: `pip install lightrag-cli` installs the client without the server stack. `lightrag-hku` depends on the `lightrag-cli` release of the same version, so a server installation has the command too.
> …

### [v1.5.8](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8)
<sub>2026-11-23 · 16d ago</sub>

> **Important Notes**
> **Highlights**
> **1. Introduces a new storage type: Configuration storage**
> This store holds the key LightRAG configuration. It prepares the ground for gradually moving settings from the .env file into backend storage, and it also lays the foundation for the next step: account and permission management.
> In v1.5.8 configuration storage holds each workspace's **embedding baselines**: for every vector target (entities, relationships, chunks), the embedding space its vectors were written in. **Changing the embedding model on an existing workspace now refuses startup**.
> * **Backends:** `JsonKVStorage`, `PGKVStorage`, `MongoKVStorage` and `OpenSearchKVStorage`, selected with `LIGHTRAG_CONFIG_STORAGE`. Left unset, it follows `LIGHTRAG_KV_STORAGE`, so most deployments need no new setting. `RedisKVStorage` is not admitted, so Redis deployments default to `JsonKVStorage`, with a startup warning.
> …

### [v1.5.8rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc2)
<sub>2026-11-21 · 19d ago</sub>

> **What's Changed**
> * fix(jina): stop retrying permanent 4xx errors by @Shizoqua in https://github.com/HKUDS/LightRAG/pull/4028
> * fix(pipeline): round-trip sidecar URIs for Windows drive paths by @rtmalikian in https://github.com/HKUDS/LightRAG/pull/4273
> * fix(rerank): stop retrying permanent errors in generic_rerank_api by @danielaskdd in https://github.com/HKUDS/LightRAG/pull/4420
> * fix(query): return the failure shape from aquery_data when no keywords are extracted by @Zhuoxi2000 in https://github.com/HKUDS/LightRAG/pull/4419
> * fix(postgres): give AGE a valid graph name for long or digit-leading workspaces by @zzjiho in https://github.com/HKUDS/LightRAG/pull/4408
> …

### [v1.5.8rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc1)
<sub>2026-11-15 · 25d ago</sub>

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
| 2026-12-10 | [Bump API version to 0361](https://github.com/HKUDS/LightRAG/commit/f33d049d5f0355aa2273afc13fd06df9244b780d) | danielaskdd |
| 2026-12-10 | [Merge pull request #5070 from kongxinjun/fix/ollama-429-backoff](https://github.com/HKUDS/LightRAG/commit/80a8b001c89f7e9c2f5d8f678a8c203fb753a63f) | danielaskdd |
| 2026-12-10 | [Merge pull request #5083 from mekala27-45/fix/legacy-pptx-unclassifie…](https://github.com/HKUDS/LightRAG/commit/6997761efbf16a335a1f63b5a25f0cb9e275014a) | danielaskdd |
| 2026-12-10 | [docs(api): say which bindings send a retry hint for a 429](https://github.com/HKUDS/LightRAG/commit/b2f60a433370308f45c5d448b865f7020ab8cb88) | danielaskdd |
| 2026-12-10 | [Merge pull request #5130 from HKUDS/chore/webui-i18next-27](https://github.com/HKUDS/LightRAG/commit/964d156d9861013cd5736b0a631768d6d2f56ca8) | danielaskdd |
| 2026-12-10 | [build(webui): bump i18next to 27 and react-i18next to 18 together](https://github.com/HKUDS/LightRAG/commit/3fdaa7787c9e96d546f034ba3b07f5e68fbdbe4e) | danielaskdd |
| 2026-12-10 | [Merge pull request #5126 from HKUDS/dependabot/uv/gunicorn-27.0.0](https://github.com/HKUDS/LightRAG/commit/d1565aba952c5a8769897bc53db3933e7fc9570c) | danielaskdd |
| 2026-12-10 | [Merge pull request #5121 from HKUDS/dependabot/bun/lightrag_webui/fro…](https://github.com/HKUDS/LightRAG/commit/019fb09469f91e9d21aa4a5932879a75c0c923e8) | danielaskdd |
| 2026-12-10 | [Merge pull request #5125 from HKUDS/dependabot/uv/python-minor-patch-…](https://github.com/HKUDS/LightRAG/commit/5dd117bc56236ba43a32eda637ce1ad502db576e) | danielaskdd |
| 2026-12-10 | [Merge pull request #5129 from remote-controlled-man/codex/prflow-60ec…](https://github.com/HKUDS/LightRAG/commit/58dcf26ed707de9d6b7ee67362b30f2b70b629af) | danielaskdd |

[See all commits ↗](https://github.com/HKUDS/LightRAG/commits)

## ⬇️ Get it

```bash
git clone https://github.com/HKUDS/LightRAG.git
```
