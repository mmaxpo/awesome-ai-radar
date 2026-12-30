# headroomlabs-ai/headroom

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/headroomlabs-ai/headroom)

> Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | TCOS |
| **Why it's worth a look** | Compress tool outputs, logs and RAG chunks before they hit the LLM |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 82.8k |
| 🍴 **Forks** | 6.6k |
| 🐞 **Open issues + PRs** | [363](https://github.com/headroomlabs-ai/headroom/issues) |
| 💻 **Languages** | Python 81% · Rust 12% · JavaScript 3% · TypeScript 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `ai` `anthropic` `compression` `context-engineering` `context-window` `fastapi` `langchain` `llm` `mcp` `openai` `proxy` `python` `rag` `token-optimization` `claude-code` `cursor` `prompt-engineering` `tokens` `typescript` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-01-07 |
| 📦 **Latest release** | [v0.46.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.46.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 121.7 MB |
| 🌐 **Website** | https://docs.headroomlabs.ai/docs |

## 📦 Recent releases

### [v0.46.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.46.0) — Release v0.46.0
<sub>2026-12-09 · 20d ago</sub>

> **[0.46.0](https://github.com/headroomlabs-ai/headroom/compare/v0.45.0...v0.46.0) (2026-12-09)**
> **Features**
> * **core:** add lossless reformats and verify csv-schema compaction ([#5094](https://github.com/headroomlabs-ai/headroom/issues/5094)) ([3c9bffd](https://github.com/headroomlabs-ai/headroom/commit/3c9bffd67c932e41f280b37b745024aba66ec43e))
> * **mcp:** add HEADROOM_MCP_STATS=off to hide headroom_stats ([#4954](https://github.com/headroomlabs-ai/headroom/issues/4954)) ([5e93a50](https://github.com/headroomlabs-ai/headroom/commit/5e93a501e9213daa20976cba9969ccfc1abb1589))
> * **release:** define versioned policy contracts ([#3637](https://github.com/headroomlabs-ai/headroom/issues/3637)) ([234c233](https://github.com/headroomlabs-ai/headroom/commit/234c233cc439aedba53b242f02f695de5f90c877))
> **Bug Fixes**
> …

### [v0.45.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.45.0) — Release v0.45.0
<sub>2026-11-22 · 1mo ago</sub>

> **[0.45.0](https://github.com/headroomlabs-ai/headroom/compare/v0.44.0...v0.45.0) (2026-11-22)**
> **Features**
> * **opencode:** add repeatable --extra-model flag for custom wrap-time models ([#2364](https://github.com/headroomlabs-ai/headroom/issues/2364)) ([66e0086](https://github.com/headroomlabs-ai/headroom/commit/66e0086952d4b311c9fe9b489fbd12d1d270fcde))
> * **savings:** book modelled output savings per request, as a token and dollar range ([#4878](https://github.com/headroomlabs-ai/headroom/issues/4878)) ([00436a8](https://github.com/headroomlabs-ai/headroom/commit/00436a8b11b69f19e280ba0ce3f54f50094e4a5e))
> * **shaper:** let an extension replace a level's steering text; default to L3 ([#4877](https://github.com/headroomlabs-ai/headroom/issues/4877)) ([a3afd43](https://github.com/headroomlabs-ai/headroom/commit/a3afd43e0cbd3ed4b2186419bcc8ac447d110e39))
> * **telemetry:** split beacon sessions by harness, model and day ([#4881](https://github.com/headroomlabs-ai/headroom/issues/4881)) ([ac932eb](https://github.com/headroomlabs-ai/headroom/commit/ac932eb7c43156e94088d21e6c1edf3dc14b233b))
> …

### [v0.44.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.44.0) — Release v0.44.0
<sub>2026-11-10 · 1mo ago</sub>

> **[0.44.0](https://github.com/headroomlabs-ai/headroom/compare/v0.43.1...v0.44.0) (2026-11-09)**
> **⚠ BREAKING CHANGES**
> * **packaging:** keep PyTorch extras out of all ([#4067](https://github.com/headroomlabs-ai/headroom/issues/4067))
> **Features**
> * **pipeline:** say whose request an OutcomeSnapshot is ([#4698](https://github.com/headroomlabs-ai/headroom/issues/4698)) ([a2bcbd1](https://github.com/headroomlabs-ai/headroom/commit/a2bcbd101b1391debfd218ec8c63cb72d2bc240a))
> * **providers:** add Hermes agent wrap support ([#934](https://github.com/headroomlabs-ai/headroom/issues/934)) ([7877241](https://github.com/headroomlabs-ai/headroom/commit/7877241d84c93b3ec487e07324245838ddae85cc))
> …

### [v0.43.1](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.43.1) — Release v0.43.1
<sub>2026-11-05 · 1mo ago</sub>

> **[0.43.1](https://github.com/headroomlabs-ai/headroom/compare/v0.43.0...v0.43.1) (2026-11-05)**
> **Bug Fixes**
> * **ccr:** keep the in-memory order queue from evicting re-stored entries ([#4545](https://github.com/headroomlabs-ai/headroom/issues/4545)) ([c6f5bf9](https://github.com/headroomlabs-ai/headroom/commit/c6f5bf9549e9b357e9c2369d4e04bc437f5e180d))
> * **memory:** read the relation key the memory_save schema advertises ([#4647](https://github.com/headroomlabs-ai/headroom/issues/4647)) ([7592e68](https://github.com/headroomlabs-ai/headroom/commit/7592e681459f14a2041eb5f524a658cb6ad1dd92))
> * **memory:** replace the HNSW vector when a memory is re-indexed ([#4649](https://github.com/headroomlabs-ai/headroom/issues/4649)) ([ee638f9](https://github.com/headroomlabs-ai/headroom/commit/ee638f9532b3788bacd13ed8d26dd0faf0740baf))
> * **openclaw:** accept 12-character hashes in headroom_retrieve ([#4640](https://github.com/headroomlabs-ai/headroom/issues/4640)) ([8d3e9e5](https://github.com/headroomlabs-ai/headroom/commit/8d3e9e5ca7cd645eb73084b848edbea5fc796e1a))
> …

### [v0.43.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.43.0) — Release v0.43.0
<sub>2026-11-05 · 1mo ago</sub>

> **[0.43.0](https://github.com/headroomlabs-ai/headroom/compare/v0.42.0...v0.43.0) (2026-11-05)**
> **⚠ BREAKING CHANGES**
> * **mcp:** port MCP servers to SDK 2.x ([#4603](https://github.com/headroomlabs-ai/headroom/issues/4603))
> **Features**
> * **ccr:** answer headroom_retrieve on streaming chat completions ([#4631](https://github.com/headroomlabs-ai/headroom/issues/4631)) ([31dcaf4](https://github.com/headroomlabs-ai/headroom/commit/31dcaf41f7fafaebec0838a05ff328da456faef0))
> * **mcp:** port MCP servers to SDK 2.x ([#4603](https://github.com/headroomlabs-ai/headroom/issues/4603)) ([ee2252a](https://github.com/headroomlabs-ai/headroom/commit/ee2252a3155c87e948c8893b79af5824eb30e64c))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(security): load proxy extensions and compressors only when opted …](https://github.com/headroomlabs-ai/headroom/commit/1d6130143ffcdfee7f2ef28684eef99ee465949f) | chopratejas |
| 2026-12-30 | [fix(security): bound Rust simhash clustering and search-line scanning…](https://github.com/headroomlabs-ai/headroom/commit/013476a54e45a78c694ea8780a32ee1e72f90940) | chopratejas |
| 2026-12-30 | [fix(security): confine project memory/learn writes and reject symlink…](https://github.com/headroomlabs-ai/headroom/commit/ff9c40f918348474a3c0f885b60c3e3072bf8ae4) | chopratejas |
| 2026-12-30 | [feat(core): read per-turn features from a request body (#5118)](https://github.com/headroomlabs-ai/headroom/commit/dd17f1cae9984405321f4bed96e0d88b8cdd0fbd) | chopratejas |
| 2026-12-30 | [fix(ccr): answer headroom_retrieve on streaming chat, Responses and G…](https://github.com/headroomlabs-ai/headroom/commit/13b20b1a42efd1b294e1ba0a4ee585ab381eccdd) | chopratejas |
| 2026-12-30 | [fix(ci): keep branch scripts and the release token in separate jobs (…](https://github.com/headroomlabs-ai/headroom/commit/1956228c75075e8cea96badcd2e9f3db4ea86ad5) | chopratejas |
| 2026-12-30 | [fix(security): remove quadratic transform regex and read-lifecycle pa…](https://github.com/headroomlabs-ai/headroom/commit/b0b200dd8b85284f6b73489a75559263373691e6) | chopratejas |
| 2026-12-30 | [fix(router): read review requests sent as message parts (#5483)](https://github.com/headroomlabs-ai/headroom/commit/29bc0335ef4c7d5c6a5df0332e3de00ec4095728) | chopratejas |
| 2026-12-30 | [docker: Bump python from `e48f59c` to `8ecf205` (#5473)](https://github.com/headroomlabs-ai/headroom/commit/245dfb9f8e7e424155789ff8976132f8a9487c4b) | dependabot[bot] |
| 2026-12-30 | [docker: Bump pypa/manylinux_2_28_x86_64 from `d086f64` to `277f0f3` i…](https://github.com/headroomlabs-ai/headroom/commit/d4637b2a08fada9ceffe4a77274b41efd52f8ace) | dependabot[bot] |

[See all commits ↗](https://github.com/headroomlabs-ai/headroom/commits)

## ⬇️ Get it

```bash
git clone https://github.com/headroomlabs-ai/headroom.git
```
