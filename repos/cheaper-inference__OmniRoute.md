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
| ⭐ **Stars** | 94.9k |
| 🍴 **Forks** | 15.1k |
| 🐞 **Open issues + PRs** | [794](https://github.com/cheaper-inference/OmniRoute/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 9% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex` `copilot` `cursor` `deepseek` `free-ai` `gemini` `llm-gateway` `mcp` `openai` `openai-proxy` `qwen` `token-saver` `kimi` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55) — 2026-12-06 |
| 🌿 **Default branch** | `release/v3.8.56` |
| 💾 **Size** | 4248.2 MB |
| 🌐 **Website** | https://omniroute.online |

## 📦 Recent releases

### [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55)
<sub>2026-12-06 · 12d ago</sub>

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
| 2026-12-19 | [Merge PR #23367: chore(docs): refresh derived numbers on release/v3.8…](https://github.com/cheaper-inference/OmniRoute/commit/41ed20f229a7149e5456c67f0c8296ce6bc4acbb) | diegosouzapw |
| 2026-12-19 | [chore(docs): refresh derived numbers on release/v3.8.56](https://github.com/cheaper-inference/OmniRoute/commit/79503bcb1d1609af4475b31f51ec9c20a55cb92c) | github-actions[bot] |
| 2026-12-18 | [Merge PR #23343: fix(sse): edit copies of the client's Claude message…](https://github.com/cheaper-inference/OmniRoute/commit/f7d8dd159a39a271c39e3160f8d46ec65c9a75e7) | diegosouzapw |
| 2026-12-18 | [Merge PR #23339: fix(routing): release the provider slot of a respons…](https://github.com/cheaper-inference/OmniRoute/commit/7be34f97645f17f53dfe7c4a874f498ccb626dd6) | diegosouzapw |
| 2026-12-18 | [Merge PR #23338: perf(scripts): measure stream TTFT at the first sema…](https://github.com/cheaper-inference/OmniRoute/commit/5000b4b876979aa8ddfb5d9e4e469b32c2ca7205) | diegosouzapw |
| 2026-12-18 | [Merge PR #23342: chore(deps): bump electron to 45.8.2 (@diegosouzapw)](https://github.com/cheaper-inference/OmniRoute/commit/30a008b2a417282e9a5f81cd6bd192e044dc74c7) | diegosouzapw |
| 2026-12-18 | [Merge PR #23341: docs(agentbridge): record the Antigravity 2.25.0 lan…](https://github.com/cheaper-inference/OmniRoute/commit/758c64061d80ded37032e4550fecf56aa9327cfd) | diegosouzapw |
| 2026-12-18 | [Merge PR #23318: fix(docker): bump Node 26 base images and runtime fl…](https://github.com/cheaper-inference/OmniRoute/commit/07b137c81a4777aea5bf897a64bd537baa5070f1) | diegosouzapw |
| 2026-12-18 | [Merge PR #23324: fix(usage): skip banned accounts in the scheduled pr…](https://github.com/cheaper-inference/OmniRoute/commit/1ddd0bc4ef8770299a93e6bfd1512a831def3b58) | diegosouzapw |
| 2026-12-18 | [Merge PR #23323: fix(responses): keep max_output_tokens as max_tokens…](https://github.com/cheaper-inference/OmniRoute/commit/4166aa31ff620999f7efdbc004b0fda8f095d1a1) | diegosouzapw |

[See all commits ↗](https://github.com/cheaper-inference/OmniRoute/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cheaper-inference/OmniRoute.git
```
