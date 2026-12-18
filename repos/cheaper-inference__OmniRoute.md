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
| ⭐ **Stars** | 94.8k |
| 🍴 **Forks** | 15.1k |
| 🐞 **Open issues + PRs** | [673](https://github.com/cheaper-inference/OmniRoute/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex` `copilot` `cursor` `deepseek` `free-ai` `gemini` `llm-gateway` `mcp` `openai` `openai-proxy` `qwen` `token-saver` `kimi` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55) — 2026-12-06 |
| 🌿 **Default branch** | `release/v3.8.56` |
| 💾 **Size** | 4228.1 MB |
| 🌐 **Website** | https://omniroute.online |

## 📦 Recent releases

### [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55)
<sub>2026-12-06 · 11d ago</sub>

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
| 2026-12-18 | [Merge PR #23315: docs(check): translate duplication ratchet comments …](https://github.com/cheaper-inference/OmniRoute/commit/dec10ad4cfa5b2b2e75901c14822fa33461b8806) | diegosouzapw |
| 2026-12-18 | [docs(check): translate duplication ratchet comments into English](https://github.com/cheaper-inference/OmniRoute/commit/c0a2aecc84f08e7ad34021b52199bc8846a8390f) | ywt-helloworld |
| 2026-12-18 | [Merge PR #23306: docs(dev): translate the new-worktree.sh header into…](https://github.com/cheaper-inference/OmniRoute/commit/949d497f33a7186f4b93e7044f41fbee0e037ac9) | diegosouzapw |
| 2026-12-18 | [Merge PR #23301: fix(sse): log the failures that were swallowed witho…](https://github.com/cheaper-inference/OmniRoute/commit/70660b4d97bb048e28bba067914c962cc9c51bff) | diegosouzapw |
| 2026-12-18 | [docs(dev): translate the new-worktree.sh header into English](https://github.com/cheaper-inference/OmniRoute/commit/7eea8bcef016057e4f71fbe0e728b98fccc2e8af) | ywt-helloworld |
| 2026-12-18 | [Merge PR #23289: fix(api): restore split PII surrogates when finish_r…](https://github.com/cheaper-inference/OmniRoute/commit/d50638f7366fceb030924000d4184bcea5bef10d) | diegosouzapw |
| 2026-12-18 | [Merge PR #23288: fix(token-limits): prune old token-limit counter win…](https://github.com/cheaper-inference/OmniRoute/commit/ab3d607bd394c93097211f268e6846134fc38f4c) | diegosouzapw |
| 2026-12-18 | [Merge PR #23291: fix(image): accept only catalog models on the KIE pe…](https://github.com/cheaper-inference/OmniRoute/commit/2d94b4fdeef05bc775476caf3386ab44e8589eff) | diegosouzapw |
| 2026-12-18 | [docs(changelog): number the fragment (#23301)](https://github.com/cheaper-inference/OmniRoute/commit/f4f1969d47abde49356f0760ba7e51c3adac1144) | serenity-X |
| 2026-12-18 | [Merge PR #23290: test(dashboard): give the request.failed redaction p…](https://github.com/cheaper-inference/OmniRoute/commit/b2e4e68ecf56e2a0eea89825f0b6c87afdee660b) | diegosouzapw |

[See all commits ↗](https://github.com/cheaper-inference/OmniRoute/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cheaper-inference/OmniRoute.git
```
