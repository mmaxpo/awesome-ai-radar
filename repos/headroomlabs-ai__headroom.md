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
| ⭐ **Stars** | 82.0k |
| 🍴 **Forks** | 6.5k |
| 🐞 **Open issues + PRs** | [368](https://github.com/headroomlabs-ai/headroom/issues) |
| 💻 **Languages** | Python 81% · Rust 12% · JavaScript 3% · TypeScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `ai` `anthropic` `compression` `context-engineering` `context-window` `fastapi` `langchain` `llm` `mcp` `openai` `proxy` `python` `rag` `token-optimization` `claude-code` `cursor` `prompt-engineering` `tokens` `typescript` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2026-01-07 |
| 📦 **Latest release** | [v0.46.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.46.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 112.1 MB |
| 🌐 **Website** | https://docs.headroomlabs.ai/docs |

## 📦 Recent releases

### [v0.46.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.46.0) — Release v0.46.0
<sub>2026-12-09 · 3d ago</sub>

> **[0.46.0](https://github.com/headroomlabs-ai/headroom/compare/v0.45.0...v0.46.0) (2026-12-09)**
> **Features**
> * **core:** add lossless reformats and verify csv-schema compaction ([#5094](https://github.com/headroomlabs-ai/headroom/issues/5094)) ([3c9bffd](https://github.com/headroomlabs-ai/headroom/commit/3c9bffd67c932e41f280b37b745024aba66ec43e))
> * **mcp:** add HEADROOM_MCP_STATS=off to hide headroom_stats ([#4954](https://github.com/headroomlabs-ai/headroom/issues/4954)) ([5e93a50](https://github.com/headroomlabs-ai/headroom/commit/5e93a501e9213daa20976cba9969ccfc1abb1589))
> * **release:** define versioned policy contracts ([#3637](https://github.com/headroomlabs-ai/headroom/issues/3637)) ([234c233](https://github.com/headroomlabs-ai/headroom/commit/234c233cc439aedba53b242f02f695de5f90c877))
> **Bug Fixes**
> …

### [v0.45.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.45.0) — Release v0.45.0
<sub>2026-11-22 · 20d ago</sub>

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
| 2026-12-12 | [docs: add openSUSE install command to C++ build troubleshooting (#5160)](https://github.com/headroomlabs-ai/headroom/commit/2557fee94988c48e4ef0629599841373e63f2e53) | Avinesh |
| 2026-12-12 | [fix(log-compressor): keep unclassified failure lines when no ERROR/WA…](https://github.com/headroomlabs-ai/headroom/commit/e058a0615534870af167a9284ca739bb8b798e7f) | ngadminq |
| 2026-12-12 | [fix(proxy): keep Claude Code's attribution block out of the session i…](https://github.com/headroomlabs-ai/headroom/commit/a41d46c3273122d6046116f165fee9c466e57d46) | PhilflowIO |
| 2026-12-12 | [fix(proxy): compress against the model window the client declares (#5…](https://github.com/headroomlabs-ai/headroom/commit/da5d50d8913ba54510c2ea53ff66f4710ff87985) | connectsudhindra |
| 2026-12-12 | [fix(ccr): stop re-injecting proactive expansions from many turns back…](https://github.com/headroomlabs-ai/headroom/commit/cd76c62d1a3a3af37908ad8cbe08b24c1aebc0f1) | connectsudhindra |
| 2026-12-12 | [feat(kompress): pause Kompress while it keeps saving almost nothing (…](https://github.com/headroomlabs-ai/headroom/commit/53a6a79bb3408b380cf3185ee5d87f6aba0044d2) | connectsudhindra |
| 2026-12-11 | [fix(security): drop unpatched orjson from [proxy] and bump e2e css-wh…](https://github.com/headroomlabs-ai/headroom/commit/9b28a8a1397ab2cf8a82b3449c0b3f4fe1a2b13d) | devin-ai-integration[bot] |
| 2026-12-11 | [feat(memory): add opt-in trust score to memory search results (#5090)](https://github.com/headroomlabs-ai/headroom/commit/b3efcc954d55287763bdae3a826624ae883e7d95) | Parideboy |
| 2026-12-11 | [fix(learn): close an unclosed code fence before the managed block end…](https://github.com/headroomlabs-ai/headroom/commit/345db93e5d393d09f67e5cfb70bcbea6b84290a4) | HetCreep |
| 2026-12-11 | [fix(install): reject trailing-dot deployment profile names (#5156)](https://github.com/headroomlabs-ai/headroom/commit/ccddccbb248e0485a4a4120e72efdb4467505265) | HetCreep |

[See all commits ↗](https://github.com/headroomlabs-ai/headroom/commits)

## ⬇️ Get it

```bash
git clone https://github.com/headroomlabs-ai/headroom.git
```
