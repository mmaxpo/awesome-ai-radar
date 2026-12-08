# cheaper-inference/OmniRoute

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/cheaper-inference/OmniRoute)

> ~11.8B free tokens a month. 423 providers, 66 with free access. 284 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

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
| ⭐ **Stars** | 93.0k |
| 🍴 **Forks** | 14.7k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/cheaper-inference/OmniRoute/issues) |
| 💻 **Languages** | TypeScript 90% · JavaScript 9% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex` `copilot` `cursor` `deepseek` `free-ai` `gemini` `llm-gateway` `mcp` `openai` `openai-proxy` `qwen` `token-saver` `kimi` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55) — 2026-12-06 |
| 🌿 **Default branch** | `release/v3.8.56` |
| 💾 **Size** | 4082.7 MB |
| 🌐 **Website** | https://omniroute.online |

## 📦 Recent releases

### [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55)
<sub>2026-12-06 · 2d ago</sub>

> **OmniRoute v3.8.55**
> _Full per-change ledger: [`CHANGELOG.md` → `[3.8.55]`](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.55/CHANGELOG.md), also attached to this release as `CHANGELOG-v3.8.55.md`._
> **📊 Release by the numbers**
> | | |
> | --- | ---: |
> | 👥 People who contributed | **190** |
> …

### [v3.8.54](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.54)
<sub>2026-11-17 · 21d ago</sub>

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
| 2026-12-08 | [Merge PR #22509: fix(quality): add the two new tar getDirs DoS adviso…](https://github.com/cheaper-inference/OmniRoute/commit/2ab0ef3bdeae90f4f21a180e3f3230ef27198394) | diegosouzapw |
| 2026-12-08 | [fix(quality): add the two new tar getDirs DoS advisories to the dev-o…](https://github.com/cheaper-inference/OmniRoute/commit/d9160ada62859b377e84cb2d4ca684642261488c) | diegosouzapw |
| 2026-12-08 | [Merge PR #22083: fix(sse): strip obfuscation joiners on native Claude…](https://github.com/cheaper-inference/OmniRoute/commit/a7bd957367d9cd0b344155c788e11e05af996c91) | diegosouzapw |
| 2026-12-08 | [Merge PR #21820: fix(resilience): stop a waiter on a full account fro…](https://github.com/cheaper-inference/OmniRoute/commit/bab29b955986221c1ceeab643930200314e1dc85) | diegosouzapw |
| 2026-12-08 | [Merge PR #21783: fix(routing): exclude text-only duckduckgo-web/ddgw …](https://github.com/cheaper-inference/OmniRoute/commit/a96cdbdcc3825a56aba8fbfe75e377b8a12b070a) | diegosouzapw |
| 2026-12-08 | [Merge PR #21006: refactor(db): move model aliases, discovery results …](https://github.com/cheaper-inference/OmniRoute/commit/8b3e0bc85af24dec837a3be07afb36ede529ff87) | diegosouzapw |
| 2026-12-08 | [Merge PR #22292: fix(cli): preserve equals signs in OpenAPI try value…](https://github.com/cheaper-inference/OmniRoute/commit/06d8149602b6857ae0623fe1ee749b3bf2b2e9d1) | diegosouzapw |
| 2026-12-08 | [Merge PR #22163: fix(sse): size the Claude thinking budget against th…](https://github.com/cheaper-inference/OmniRoute/commit/e06cf58ce8707de2e3528510f181268bf9193c81) | diegosouzapw |
| 2026-12-08 | [Merge PR #21335: fix(usage): preserve Responses stream receipt totals…](https://github.com/cheaper-inference/OmniRoute/commit/0e2b0584c71ba5c836ba3c9f9910e4fdff657b00) | diegosouzapw |
| 2026-12-08 | [Merge PR #22260: fix(cli): process each log snapshot entry separately…](https://github.com/cheaper-inference/OmniRoute/commit/794066758187954ff931bb65ca413900f7aab7d1) | diegosouzapw |

[See all commits ↗](https://github.com/cheaper-inference/OmniRoute/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cheaper-inference/OmniRoute.git
```
