# cheaper-inference/OmniRoute

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/cheaper-inference/OmniRoute)

> ~11.8B free tokens a month. 540 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Free AI gateway: one endpoint for many providers |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 95.1k |
| 🍴 **Forks** | 15.2k |
| 🐞 **Open issues + PRs** | [807](https://github.com/cheaper-inference/OmniRoute/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 8% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex` `copilot` `cursor` `deepseek` `free-ai` `gemini` `llm-gateway` `mcp` `openai` `openai-proxy` `qwen` `token-saver` `kimi` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55) — 2026-12-06 |
| 🌿 **Default branch** | `release/v3.8.56` |
| 💾 **Size** | 4267.1 MB |
| 🌐 **Website** | https://omniroute.online |

## 📦 Recent releases

### [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55)
<sub>2026-12-06 · 13d ago</sub>

> **OmniRoute v3.8.55**
> _Full per-change ledger: [`CHANGELOG.md` → `[3.8.55]`](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.55/CHANGELOG.md), also attached to this release as `CHANGELOG-v3.8.55.md`._
> **📊 Release by the numbers**
> | | |
> | --- | ---: |
> | 👥 People who contributed | **190** |
> …

### [v3.8.54](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.54)
<sub>2026-11-17 · 1mo ago</sub>

> **OmniRoute v3.8.54**
> - **Providers:** official "Sign in with ChatGPT" provider (`chatgpt`, PKCE + live model discovery); MiniMax Code (managed gateway + dashboard device-code sign-in); RenderHour (images, video, speech); MegaBrain (dual auth); EmpirioLabs, ParalonCloud, deAPI, Replicate chat, Cerebrium, Hetzner Inference and Grokified; native `opencode-server` executor; Microsoft 365 Copilot work/school sign-in; GitHub Copilot embeddings; Gemini Lyria 3 music models; custom JSON API provider nodes (request template + response path).
> - **Routing and combos:** endpoint-specific combo routes (chat, search/fetch, embeddings, rerank, images, video, music, OCR, audio) with capability-aware search/fetch combos; new `jev` and `expiry-first` strategies; preferred and reserve accounts for Auto combos; opt-in preferred-account response-start failover; opt-in deadline-failure sub-budget that ends a combo with a clean 504.
> - **Search:** Keenable web search and fetch provider (keyless by default) and `codex-search` through connected Codex accounts.
> - **API keys and usage:** `/v1/me/status` reports today's/this week's usage and every per-key limit; `/v1/me/sessions` self-service session listing; rolling 5-hour USD budget per key; reusable key policy templates; `POST /api/keys/import`; usage attributed to coding-agent sessions and projects; provider-reported cache-read and 5-minute/1-hour cache-write tiers carried through analytics.
> - **Agentic pipelines and streaming:** repeated-tool-round and consecutive-failure detection across native protocols; opt-in context compaction with per-model budgets; `STREAM_READINESS_TIMEOUT` now says which failure shape occurred; large request bodies to `api.anthropic.com` are gzip-compressed like Claude Code.
> …

### [v3.8.53](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.53)
<sub>2026-11-06 · 1mo ago</sub>

> **OmniRoute v3.8.53**
> **1,189 documented changes** from 1,162 commits in the cycle, with **222 people** contributing. Thank you all.
> 📄 **Complete release notes** (every entry, full description and credit): attached below as `CHANGELOG-v3.8.53.md`, and in [`CHANGELOG.md` → `[3.8.53]`](https://github.com/cheaper-inference/OmniRoute/blob/main/CHANGELOG.md).
> ⚠️ Known at release time: `providers.apiRegionLabel` (fi, ko, pl, pt, pt-BR, zh-CN, zh-TW) and `providers.apiRegionInternational` (fi) show their English text until they are retranslated in v3.8.54.
> **📊 Release by the numbers**
> | | |
> …

### [v3.8.52](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.52)
<sub>2026-10-19 · 2mo ago</sub>

> **OmniRoute v3.8.52**
> **1,442 documented changes** — 135 features, 1,112 fixes and 195 maintenance entries from 1,386 commits in the cycle, with **306 external contributors**. Thank you all.
> 📄 **Complete release notes** (every entry, full description and credit): attached below as `CHANGELOG-v3.8.52.md`, and in [`CHANGELOG.md` → `[3.8.52]`](https://github.com/diegosouzapw/OmniRoute/blob/v3.8.52/CHANGELOG.md).
> ⚠️ Known at release time: the i18n mirrors of `docs/reference/ENVIRONMENT.md`, `docs/architecture/RESILIENCE_GUIDE.md` and `docs/security/GUARDRAILS.md` (and 11 more sources) lag the English text; the re-translation wave lands in the next cycle (#15306).
> **📊 Release by the numbers**
> | | |
> …

### [v3.8.51](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.51)
<sub>2026-09-30 · 2mo ago</sub>

> **OmniRoute v3.8.51**
> **2,022 documented changes** — 235 features, 1,454 fixes and 333 maintenance entries from 1,973 commits in the cycle, with **301 external contributors**. Thank you all.
> 📄 **Complete release notes** (every entry, full description and credit): attached below as `CHANGELOG-v3.8.51.md`, and in [`CHANGELOG.md` → `[3.8.51]`](https://github.com/diegosouzapw/OmniRoute/blob/main/CHANGELOG.md). GitHub caps a release body at 125,000 characters, so the 1,454 fixes and 333 maintenance entries live there in full.
> **📊 Release by the numbers**
> | | |
> | --- | ---: |
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [Merge PR #22418: fix(sse): preserve Gemini Web Messages tool IDs on r…](https://github.com/cheaper-inference/OmniRoute/commit/b583fc0af8fcb3b641700c446460591bd0533d19) | diegosouzapw |
| 2026-12-20 | [Merge PR #21406: fix(oauth): retain Claude Fable weekly quota from re…](https://github.com/cheaper-inference/OmniRoute/commit/da8900aa165b509b7cc7c6839ad26ed5f2075b0a) | diegosouzapw |
| 2026-12-20 | [Merge PR #23659: fix(usage): page native SQLite rollup groups within …](https://github.com/cheaper-inference/OmniRoute/commit/93a8d2a7aa162fffa37e577fe1b028a26f79e35e) | diegosouzapw |
| 2026-12-20 | [Merge release/v3.8.56 into fix/gemini-web-messages-sse-replay](https://github.com/cheaper-inference/OmniRoute/commit/8e5f5b25d0651c093864df2219158068a7610ba7) | diegosouzapw |
| 2026-12-20 | [fix(usage): page native SQLite rollup groups within a UTC day](https://github.com/cheaper-inference/OmniRoute/commit/11af58481d5d0b72d14d6c0240e636d02183636c) | fabioKoruja00 |
| 2026-12-20 | [Merge PR #23653: fix(api): ignore malformed model catalog page limits…](https://github.com/cheaper-inference/OmniRoute/commit/7f25684d2a58f24623ef4fd1b9646b9d7e8f001b) | diegosouzapw |
| 2026-12-20 | [Merge PR #23652: fix(db): publish the pre-restore copy only when it i…](https://github.com/cheaper-inference/OmniRoute/commit/38931c4066be98eec8840aface498d2a0ad51316) | diegosouzapw |
| 2026-12-20 | [Merge PR #23303: fix(cache): key the semantic-cache write on a snapsh…](https://github.com/cheaper-inference/OmniRoute/commit/1f0d644f330d1826e63145acdab325ce7c07139d) | diegosouzapw |
| 2026-12-20 | [Merge PR #23302: fix(sse): release the pending-request row when handl…](https://github.com/cheaper-inference/OmniRoute/commit/73003d3d949574b85f9cca21ee095facd3b6d8d2) | diegosouzapw |
| 2026-12-20 | [Merge PR #22381: fix(api): honor Firecrawl search URL opt-ins by sour…](https://github.com/cheaper-inference/OmniRoute/commit/a8dfa6b493f9fc985d24624b21b7954cf1f13495) | diegosouzapw |

[See all commits ↗](https://github.com/cheaper-inference/OmniRoute/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cheaper-inference/OmniRoute.git
```
