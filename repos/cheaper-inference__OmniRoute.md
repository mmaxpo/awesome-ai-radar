# cheaper-inference/OmniRoute

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/cheaper-inference/OmniRoute)

> ~11.8B free tokens a month. 516 providers, 78 with free access. 304 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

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
| ⭐ **Stars** | 94.4k |
| 🍴 **Forks** | 15.0k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/cheaper-inference/OmniRoute/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex` `copilot` `cursor` `deepseek` `free-ai` `gemini` `llm-gateway` `mcp` `openai` `openai-proxy` `qwen` `token-saver` `kimi` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55) — 2026-12-06 |
| 🌿 **Default branch** | `release/v3.8.56` |
| 💾 **Size** | 4160.8 MB |
| 🌐 **Website** | https://omniroute.online |

## 📦 Recent releases

### [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55)
<sub>2026-12-06 · 10d ago</sub>

> **OmniRoute v3.8.55**
> _Full per-change ledger: [`CHANGELOG.md` → `[3.8.55]`](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.55/CHANGELOG.md), also attached to this release as `CHANGELOG-v3.8.55.md`._
> **📊 Release by the numbers**
> | | |
> | --- | ---: |
> | 👥 People who contributed | **190** |
> …

### [v3.8.54](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.54)
<sub>2026-11-17 · 29d ago</sub>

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
<sub>2026-10-19 · 1mo ago</sub>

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
| 2026-12-16 | [Merge PR #23076: fix(cache): make semantic embedding dimension settab…](https://github.com/cheaper-inference/OmniRoute/commit/3f102770dc711a060d92a5da3e7e6c29e83b8a62) | diegosouzapw |
| 2026-12-16 | [Merge PR #20758: docs(src): translate non-English source comments to …](https://github.com/cheaper-inference/OmniRoute/commit/33b6c9395841e0846cfa6240ea73e63b2f714479) | diegosouzapw |
| 2026-12-16 | [Merge PR #22191: fix(sse): validate Claude framing in the shared SSE …](https://github.com/cheaper-inference/OmniRoute/commit/87f375799d06b2d5f1f2f15faa83c15cd045ed55) | diegosouzapw |
| 2026-12-16 | [Merge PR #22456: fix(plugin-v2): keep limit.output in mapped OpenCode…](https://github.com/cheaper-inference/OmniRoute/commit/1e8122af090509005ff282100c85da92bbd3318e) | diegosouzapw |
| 2026-12-16 | [Merge PR #23028: fix(resilience): opt-in one-sided p2c latency floor …](https://github.com/cheaper-inference/OmniRoute/commit/72b06d6e4f1f1933b3b190cafce22d66df75df3b) | diegosouzapw |
| 2026-12-16 | [Merge PR #22458: fix(providers): give each Bedrock stream its own chu…](https://github.com/cheaper-inference/OmniRoute/commit/84b168ecc1b5e5f19bc2994d48924193a4500e92) | diegosouzapw |
| 2026-12-16 | [Merge PR #22554: fix(routing): apply new-session admission to combo-e…](https://github.com/cheaper-inference/OmniRoute/commit/b1b164c7018cf1d15f50757cf6a43f2ae6c48dcd) | diegosouzapw |
| 2026-12-16 | [Merge PR #23075: fix(settings): stop PATCH /api/settings from accepti…](https://github.com/cheaper-inference/OmniRoute/commit/9ba1d17538b28310052076523bd1b0c8149b5450) | diegosouzapw |
| 2026-12-16 | [Merge PR #23045: fix(search): keep hosted web search inside the calle…](https://github.com/cheaper-inference/OmniRoute/commit/bf664f6e99523d968fec36e6116f02a595eb638d) | diegosouzapw |
| 2026-12-16 | [Merge PR #23009: fix(api): show an API key only its own routing event…](https://github.com/cheaper-inference/OmniRoute/commit/e5d313484a38cb74f248b05ca8eaa07d5aac4255) | diegosouzapw |

[See all commits ↗](https://github.com/cheaper-inference/OmniRoute/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cheaper-inference/OmniRoute.git
```
