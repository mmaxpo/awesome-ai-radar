# cheaper-inference/OmniRoute

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/cheaper-inference/OmniRoute)

> ~11.8B free tokens a month. 541 providers, 78 with free access. 311 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and open source (MIT). Works with Claude Code, Codex, Cursor, Cline and Copilot.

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
| ⭐ **Stars** | 96.6k |
| 🍴 **Forks** | 15.5k |
| 🐞 **Open issues + PRs** | [750](https://github.com/cheaper-inference/OmniRoute/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 8% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex` `copilot` `cursor` `deepseek` `free-ai` `gemini` `llm-gateway` `mcp` `openai` `openai-proxy` `qwen` `token-saver` `kimi` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v3.8.56](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.56) — 2026-12-24 |
| 🌿 **Default branch** | `release/v3.8.57` |
| 💾 **Size** | 4530.0 MB |
| 🌐 **Website** | https://omniroute.online |

## 📦 Recent releases

### [v3.8.56](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.56)
<sub>2026-12-24 · yesterday</sub>

> **OmniRoute v3.8.56**
> _Full per-change ledger: [`CHANGELOG.md` → `[3.8.56]`](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.56/CHANGELOG.md), also attached to this release as `CHANGELOG-v3.8.56.md`._
> **⚠️ Before you upgrade**
> - **API keys in groups with model rules:** the rules now also apply to combos, web search (`/v1/search`), web fetch (`/v1/web/fetch`) and the other `/v1` routes, such as embeddings, images, video, audio, moderation and rerank, not only to direct chat. A request for a model that the key's groups do not allow is refused. For web search, allow the model name `search`; for web fetch, allow `web-fetch`. If the request names a combo in `model`, allow the combo's targets instead, such as `tavily-search/web`. A combo uses only the models they allow; a pipeline combo needs all of its models allowed, and a fusion combo needs its judge model allowed. Before you upgrade, check that each group allows the models its keys use on these routes. A group with only deny rules allows no model until you add an allow rule. A disabled group that still has rules allows no model either: enable it, or move the key to an active group that allows the models it needs. Groups with no model rules do not change.
> - **Budgets on API keys:** every daily, weekly and monthly limit above 0 now blocks requests in its own period. Until now, only the limit picked in **Reset Interval** did. The Production and Dev templates save a daily and a monthly limit together, so a key that uses them can start to answer 429 at its daily limit. Check your keys in **Costs > Budget**, and set to 0 any limit that should not block. (#22168)
> - **Login off, used from another machine or in Docker:** the routes that start processes (such as the CLI tools pages, plugins, skill installs, tunnels, automatic updates, MITM, embedded services and ACP agents) now need a dashboard session or an API key with the `manage` scope. The MCP endpoint accepts these too, or a key with `mcp:connect` plus the scopes of the tools it calls. In Docker with a published port this applies even on the same computer, because the container sees an address of the Docker network. Without Docker, `http://localhost:20128` on the machine that runs OmniRoute keeps working without login. If you have a password, turn on **Require login** in **Settings > Security**. If you have none, set `INITIAL_PASSWORD` to a strong password and restart OmniRoute: it saves the password and turns login on. (#23026)
> …

### [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55)
<sub>2026-12-06 · 19d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [Merge PR #24184: fix(providers): keep the Hetzner connection when onl…](https://github.com/cheaper-inference/OmniRoute/commit/9954be33a7af7ca0b139fca4044253a8ab86e3a3) | diegosouzapw |
| 2026-12-26 | [Merge PR #24180: fix(dashboard): show the real MCP tool and scope cou…](https://github.com/cheaper-inference/OmniRoute/commit/2f8a7faac26bd0a16894afff3a7a5f2fe4910c1a) | diegosouzapw |
| 2026-12-26 | [Merge PR #24179: fix(proxy): honor a combo's proxy assignment when it…](https://github.com/cheaper-inference/OmniRoute/commit/8ca84ced792c1d3dc9db83f3957c465ca79af084) | diegosouzapw |
| 2026-12-26 | [Merge PR #24119: fix(dashboard): save the cooldown waits set in Setti…](https://github.com/cheaper-inference/OmniRoute/commit/d4b0bcd4b8f2cb236bea754813a86f0a0dd7a356) | diegosouzapw |
| 2026-12-26 | [Merge PR #24109: fix(dashboard): keep old spend out of the Costs fore…](https://github.com/cheaper-inference/OmniRoute/commit/2b2443ac03292c92e66aa2c039c1aa3c6383b8d7) | diegosouzapw |
| 2026-12-26 | [Merge PR #24111: fix(i18n): keep product names untranslated on the CL…](https://github.com/cheaper-inference/OmniRoute/commit/9a2d47d906677ed394d284249b36a4e4d222ea68) | diegosouzapw |
| 2026-12-26 | [Merge PR #24178: fix(embeddings): use the provider dispatch of chat f…](https://github.com/cheaper-inference/OmniRoute/commit/ab72be1bdaedc360dc7e2deaa1deca2e59578ea9) | diegosouzapw |
| 2026-12-26 | [Merge PR #24175: docs: match the roadmap table and pull request templ…](https://github.com/cheaper-inference/OmniRoute/commit/3c9b655d9738e4c6bd6caa9663f6b5c33957e9a1) | diegosouzapw |
| 2026-12-26 | [Merge PR #24177: fix(api): refuse a translator send to a provider wit…](https://github.com/cheaper-inference/OmniRoute/commit/478b45eafea3f130e007d8b46beda69bcc3dc2da) | diegosouzapw |
| 2026-12-26 | [Merge PR #24123: fix(auto-combo): answer 503 with the reason when nob…](https://github.com/cheaper-inference/OmniRoute/commit/d9dd9c0cdea823d5bd864864910f8cab4b78e51d) | diegosouzapw |

[See all commits ↗](https://github.com/cheaper-inference/OmniRoute/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cheaper-inference/OmniRoute.git
```
