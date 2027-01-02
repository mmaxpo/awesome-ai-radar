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
| ⭐ **Stars** | 83.0k |
| 🍴 **Forks** | 6.6k |
| 🐞 **Open issues + PRs** | [380](https://github.com/headroomlabs-ai/headroom/issues) |
| 💻 **Languages** | Python 82% · Rust 12% · JavaScript 2% · TypeScript 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `ai` `anthropic` `compression` `context-engineering` `context-window` `fastapi` `langchain` `llm` `mcp` `openai` `proxy` `python` `rag` `token-optimization` `claude-code` `cursor` `prompt-engineering` `tokens` `typescript` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-01-07 |
| 📦 **Latest release** | [v0.47.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.47.0) — 2026-12-31 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 119.9 MB |
| 🌐 **Website** | https://docs.headroomlabs.ai/docs |

## 📦 Recent releases

### [v0.47.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.47.0) — Release v0.47.0
<sub>2026-12-31 · yesterday</sub>

> **[0.47.0](https://github.com/headroomlabs-ai/headroom/compare/v0.46.0...v0.47.0) (2026-12-31)**
> **Features**
> * **beacon:** accept a turns section in the worker allowlist ([#5119](https://github.com/headroomlabs-ai/headroom/issues/5119)) ([64d29ce](https://github.com/headroomlabs-ai/headroom/commit/64d29ce47690ac030315b6cf22ca718b367d12c2))
> * **beacon:** add a per-turn section to the session event ([#5120](https://github.com/headroomlabs-ai/headroom/issues/5120)) ([634d92b](https://github.com/headroomlabs-ai/headroom/commit/634d92be842eb3806cb4024d5427bdac84f58db1))
> * **ccr:** let agents read saved tool output from local files ([#5305](https://github.com/headroomlabs-ai/headroom/issues/5305)) ([8d60d5a](https://github.com/headroomlabs-ai/headroom/commit/8d60d5a3cc137f76916c6c0033523f10208ea649))
> * **ccr:** serve retrieval from the request's own history when the store misses ([#5321](https://github.com/headroomlabs-ai/headroom/issues/5321)) ([a9cd2f6](https://github.com/headroomlabs-ai/headroom/commit/a9cd2f65b9f353d3abc620f98c016f476dd807d5))
> …

### [v0.46.0](https://github.com/headroomlabs-ai/headroom/releases/tag/v0.46.0) — Release v0.46.0
<sub>2026-12-09 · 23d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [fix(ccr): keep the closing bracket off a saved file path (#5499)](https://github.com/headroomlabs-ai/headroom/commit/a372d808982263956525b5efb3dc0a56aa676548) | chopratejas |
| 2027-01-02 | [fix(router): stop losing savings on agent tool output (#5547)](https://github.com/headroomlabs-ai/headroom/commit/7bb8844fe17559ba4e8d9b8d1df385a1f2d6d048) | chopratejas |
| 2027-01-01 | [feat(ccr): add an opt-in context mode that keeps nothing for retrieva…](https://github.com/headroomlabs-ai/headroom/commit/e4a07469291dca78cd9ab50650b18367e17d6f81) | chopratejas |
| 2027-01-01 | [fix(ccr): find offloaded strings in request history and rehash only n…](https://github.com/headroomlabs-ai/headroom/commit/349ee01c478b1f13fe09e2061f280db4df74e926) | chopratejas |
| 2027-01-01 | [feat(transforms): name long repeated strings once in tool output (#5538)](https://github.com/headroomlabs-ai/headroom/commit/c03416ff9a43890c33fb2f37a20344c5a59f9a9e) | chopratejas |
| 2027-01-01 | [fix(install): resolve docker via _docker_command in runtime_alive (#5…](https://github.com/headroomlabs-ai/headroom/commit/2d0fb057b7fdd7367197bf9ee972603c181d06a9) | devin-ai-integration[bot] |
| 2027-01-01 | [fix(cache): attribute prompt-cache misses across the whole cache key …](https://github.com/headroomlabs-ai/headroom/commit/c47e3d7e634ff12cfefda50259e5e0c7210de679) | mosatch |
| 2027-01-01 | [fix(cache): honour a top-level cache_control TTL (#5391)](https://github.com/headroomlabs-ai/headroom/commit/684b1b07dc7936237d07e07226f0f0057b6d2600) | mosatch |
| 2027-01-01 | [refactor(config): make HEADROOM_STATELESS and HEADROOM_BEACON depreca…](https://github.com/headroomlabs-ai/headroom/commit/01d1c47455a63a04c9198e180cae9a09eb05bf26) | krishna-bairagi |
| 2027-01-01 | [fix(install): keep waiting for a first start that is still downloadin…](https://github.com/headroomlabs-ai/headroom/commit/791272b5be71d109125122e4cbd76fcad6e37932) | Ayushraj06-bit |

[See all commits ↗](https://github.com/headroomlabs-ai/headroom/commits)

## ⬇️ Get it

```bash
git clone https://github.com/headroomlabs-ai/headroom.git
```
