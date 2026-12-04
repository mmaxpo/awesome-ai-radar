# cheaper-inference/OmniRoute

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/cheaper-inference/OmniRoute)

> OmniRoute is a free, open-source (MIT) AI gateway: one OpenAI-compatible endpoint for 375 providers and 1,400+ models, with smart routing, quota-aware fallback, caching and token compression. Works with Claude Code, Codex, Cursor, Cline and Copilot. Created by Diego Souza.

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
| ⭐ **Stars** | 92.1k |
| 🍴 **Forks** | 14.5k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/cheaper-inference/OmniRoute/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 8% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex` `copilot` `cursor` `deepseek` `free-ai` `gemini` `llm-gateway` `mcp` `openai` `openai-proxy` `qwen` `token-saver` `kimi` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v3.8.54](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.54) — 2026-11-17 |
| 🌿 **Default branch** | `release/v3.8.55` |
| 💾 **Size** | 3914.3 MB |
| 🌐 **Website** | https://omniroute.online |

## 📦 Recent releases

### [v3.8.54](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.54)
<sub>2026-11-17 · 16d ago</sub>

> **OmniRoute v3.8.54**
> - **Providers:** official "Sign in with ChatGPT" provider (`chatgpt`, PKCE + live model discovery); MiniMax Code (managed gateway + dashboard device-code sign-in); RenderHour (images, video, speech); MegaBrain (dual auth); EmpirioLabs, ParalonCloud, deAPI, Replicate chat, Cerebrium, Hetzner Inference and Grokified; native `opencode-server` executor; Microsoft 365 Copilot work/school sign-in; GitHub Copilot embeddings; Gemini Lyria 3 music models; custom JSON API provider nodes (request template + response path).
> - **Routing and combos:** endpoint-specific combo routes (chat, search/fetch, embeddings, rerank, images, video, music, OCR, audio) with capability-aware search/fetch combos; new `jev` and `expiry-first` strategies; preferred and reserve accounts for Auto combos; opt-in preferred-account response-start failover; opt-in deadline-failure sub-budget that ends a combo with a clean 504.
> - **Search:** Keenable web search and fetch provider (keyless by default) and `codex-search` through connected Codex accounts.
> - **API keys and usage:** `/v1/me/status` reports today's/this week's usage and every per-key limit; `/v1/me/sessions` self-service session listing; rolling 5-hour USD budget per key; reusable key policy templates; `POST /api/keys/import`; usage attributed to coding-agent sessions and projects; provider-reported cache-read and 5-minute/1-hour cache-write tiers carried through analytics.
> - **Agentic pipelines and streaming:** repeated-tool-round and consecutive-failure detection across native protocols; opt-in context compaction with per-model budgets; `STREAM_READINESS_TIMEOUT` now says which failure shape occurred; large request bodies to `api.anthropic.com` are gzip-compressed like Claude Code.
> …

### [v3.8.53](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.53)
<sub>2026-11-06 · 27d ago</sub>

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

### [v3.8.50](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.50)
<sub>2026-08-26 · 3mo ago</sub>

> **📊 Release by the numbers**
> | | |
> | --- | ---: |
> | 👥 People who contributed | **248** |
> | 📝 Commits in the cycle | **1,714** |
> | 🔀 Pull requests referenced | **1,666** |
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [Merge PR #22076: fix(deps): bump dompurify to 3.5.0 and mongoose to 9…](https://github.com/cheaper-inference/OmniRoute/commit/91822567e3d4ac990d9fe926d2ac405c6b378b1a) | diegosouzapw |
| 2026-12-04 | [Merge PR #22035: feat(radar): star unlock routes, and syncs that send…](https://github.com/cheaper-inference/OmniRoute/commit/0a0931f3e5f69289a2be3a0f27893f5fd2ba088a) | diegosouzapw |
| 2026-12-04 | [Merge PR #19691: fix(usage): separate provider-window API value from …](https://github.com/cheaper-inference/OmniRoute/commit/389fb9954aa1602d0f7f263b2a5315ef488eec77) | diegosouzapw |
| 2026-12-04 | [Merge PR #19664: fix(dashboard): use fresh quota observations and mar…](https://github.com/cheaper-inference/OmniRoute/commit/858ca71db7a1342cd834cf27cba522c2e865b523) | diegosouzapw |
| 2026-12-04 | [Merge PR #22059: test: give the catalog cold build room in the test p…](https://github.com/cheaper-inference/OmniRoute/commit/34be0d2802504d26e0345682f4b80f98fd319873) | diegosouzapw |
| 2026-12-04 | [Merge PR #22058: test(ui): wait for each round trip of the 401 lendin…](https://github.com/cheaper-inference/OmniRoute/commit/229c02d848e77566f8e4649f4d3f9b8b01b939da) | diegosouzapw |
| 2026-12-04 | [Merge PR #22056: test(qoder): wait for call-log saves before removing…](https://github.com/cheaper-inference/OmniRoute/commit/1881920b499d106cd09c3a2b6c4bee1ba6102048) | diegosouzapw |
| 2026-12-04 | [Merge PR #22054: test: build the remaining credential-shaped fixtures…](https://github.com/cheaper-inference/OmniRoute/commit/018eb1c66be399a99efc39480bd9a9e5d9d397c6) | diegosouzapw |
| 2026-12-04 | [Merge PR #21949: feat(providers): add five OpenAI-compatible provider…](https://github.com/cheaper-inference/OmniRoute/commit/2330f596071abee0ed8316390037e924f7aac233) | diegosouzapw |
| 2026-12-04 | [fix(deps): bump dompurify to 3.5.0 and mongoose to 9.13.2](https://github.com/cheaper-inference/OmniRoute/commit/7caf631344df6d9ebf10c48fe43a0f7540bfc7ae) | diegosouzapw |

[See all commits ↗](https://github.com/cheaper-inference/OmniRoute/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cheaper-inference/OmniRoute.git
```
