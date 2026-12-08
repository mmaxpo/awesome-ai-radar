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
| 🐞 **Open issues + PRs** | [225](https://github.com/HKUDS/LightRAG/issues) |
| 💻 **Languages** | Python 91% · TypeScript 7% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `knowledge-graph` `large-language-models` `retrieval-augmented-generation` `genai` `graphrag` `llm` `rag` `gpt` `docling` `mineru` `ragas` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2024-10-02 |
| 📦 **Latest release** | [v1.5.9rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1) — 2026-12-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 132.8 MB |
| 🌐 **Website** | https://arxiv.org/abs/2410.05779 |

## 📦 Recent releases

### [v1.5.9rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.9rc1)
<sub>2026-12-06 · 2d ago</sub>

> **Important Notes**
> > v1.5.9rc1 is a release candidate. Please test it on a copy of your data before upgrading production.
> **Highlights**
> **1. `lightrag`, a command-line client for a running server**
> The new `lightrag` command talks to a running `lightrag-server` over its REST API. It uploads and inserts documents, runs queries, reads document and pipeline status (with `--wait` until processing ends), and deletes or clears documents behind `--yes`. Every command prints one JSON document and returns a meaningful exit code, so it fits scripts, CI jobs and coding agents.
> * It is also published as its own package, **`lightrag-cli`**, whose only dependency is `aiohttp`: `pip install lightrag-cli` installs the client without the server stack. `lightrag-hku` depends on the `lightrag-cli` release of the same version, so a server installation has the command too.
> …

### [v1.5.8](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8)
<sub>2026-11-23 · 14d ago</sub>

> **Important Notes**
> **Highlights**
> **1. Introduces a new storage type: Configuration storage**
> This store holds the key LightRAG configuration. It prepares the ground for gradually moving settings from the .env file into backend storage, and it also lays the foundation for the next step: account and permission management.
> In v1.5.8 configuration storage holds each workspace's **embedding baselines**: for every vector target (entities, relationships, chunks), the embedding space its vectors were written in. **Changing the embedding model on an existing workspace now refuses startup**.
> * **Backends:** `JsonKVStorage`, `PGKVStorage`, `MongoKVStorage` and `OpenSearchKVStorage`, selected with `LIGHTRAG_CONFIG_STORAGE`. Left unset, it follows `LIGHTRAG_KV_STORAGE`, so most deployments need no new setting. `RedisKVStorage` is not admitted, so Redis deployments default to `JsonKVStorage`, with a startup warning.
> …

### [v1.5.8rc2](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc2)
<sub>2026-11-21 · 16d ago</sub>

> **What's Changed**
> * fix(jina): stop retrying permanent 4xx errors by @Shizoqua in https://github.com/HKUDS/LightRAG/pull/4028
> * fix(pipeline): round-trip sidecar URIs for Windows drive paths by @rtmalikian in https://github.com/HKUDS/LightRAG/pull/4273
> * fix(rerank): stop retrying permanent errors in generic_rerank_api by @danielaskdd in https://github.com/HKUDS/LightRAG/pull/4420
> * fix(query): return the failure shape from aquery_data when no keywords are extracted by @Zhuoxi2000 in https://github.com/HKUDS/LightRAG/pull/4419
> * fix(postgres): give AGE a valid graph name for long or digit-leading workspaces by @zzjiho in https://github.com/HKUDS/LightRAG/pull/4408
> …

### [v1.5.8rc1](https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc1)
<sub>2026-11-15 · 23d ago</sub>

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
| 2026-12-08 | [Merge pull request #5033 from zzjiho/fix/korean-middle-dot-entity-names](https://github.com/HKUDS/LightRAG/commit/34b6c2bbfccb1d14a1ea57b7b9bc9d9214737f1f) | danielaskdd |
| 2026-12-08 | [test(extraction): pin that a description keeps the Korean interpunct](https://github.com/HKUDS/LightRAG/commit/31bc1da36537140e79b679920d9a59ca2a609133) | danielaskdd |
| 2026-12-08 | [Merge pull request #5035 from danielaskdd/fix/docx-paren-hangul-lette…](https://github.com/HKUDS/LightRAG/commit/ac6f468dbe38caecbee3d48ea65f478d8dae3d8a) | danielaskdd |
| 2026-12-08 | [Merge pull request #5034 from danielaskdd/fix/docx-single-parent-dott…](https://github.com/HKUDS/LightRAG/commit/90236abc9f4002e472c1c2109067c84829af9a98) | danielaskdd |
| 2026-12-08 | [fix(docx): read parenthesized Korean letter labels in smart_heading](https://github.com/HKUDS/LightRAG/commit/c83724f99ae3c9598eb64dbcd28462121311e6cd) | danielaskdd |
| 2026-12-08 | [fix(docx): nest a lone parent's dotted list under it in smart_heading](https://github.com/HKUDS/LightRAG/commit/a3b9213166f013b6afaa7118e2ad4c4a90a53452) | danielaskdd |
| 2026-12-08 | [Merge pull request #5008 from xixi-box/fix/issue-5007-5d355af-f49ff45c](https://github.com/HKUDS/LightRAG/commit/4c432a49b495ac0e7eb56672dc5892617f401c2c) | danielaskdd |
| 2026-12-08 | [Merge pull request #5017 from RionHwang0/fix/roman-numeral-captions](https://github.com/HKUDS/LightRAG/commit/c548f28f8b0016ff38e7c5e685fb71665d755ca2) | danielaskdd |
| 2026-12-08 | [fix(extraction): write the Korean interpunct ㆍ as · in entity names](https://github.com/HKUDS/LightRAG/commit/58c12c3620fd99e22b2b6df60098d7999fc8de7e) | zzjiho |
| 2026-12-08 | [fix(docx): keep a larger-font family out of an outlined heading's scope](https://github.com/HKUDS/LightRAG/commit/b96639b983b1feb95f36c34f2d69792d6edc030c) | danielaskdd |

[See all commits ↗](https://github.com/HKUDS/LightRAG/commits)

## ⬇️ Get it

```bash
git clone https://github.com/HKUDS/LightRAG.git
```
