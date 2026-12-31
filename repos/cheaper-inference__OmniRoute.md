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
| ⭐ **Stars** | 98.3k |
| 🍴 **Forks** | 15.8k |
| 🐞 **Open issues + PRs** | [340](https://github.com/cheaper-inference/OmniRoute/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 8% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex` `copilot` `cursor` `deepseek` `free-ai` `gemini` `llm-gateway` `mcp` `openai` `openai-proxy` `qwen` `token-saver` `kimi` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v3.8.56](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.56) — 2026-12-24 |
| 🌿 **Default branch** | `release/v3.8.57` |
| 💾 **Size** | 4768.1 MB |
| 🌐 **Website** | https://omniroute.online |

## 📦 Recent releases

### [v3.8.56](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.56)
<sub>2026-12-24 · 7d ago</sub>

> **OmniRoute v3.8.56**
> _Full per-change ledger: [`CHANGELOG.md` → `[3.8.56]`](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.56/CHANGELOG.md), also attached to this release as `CHANGELOG-v3.8.56.md`._
> **⚠️ Before you upgrade**
> - **API keys in groups with model rules:** the rules now also apply to combos, web search (`/v1/search`), web fetch (`/v1/web/fetch`) and the other `/v1` routes, such as embeddings, images, video, audio, moderation and rerank, not only to direct chat. A request for a model that the key's groups do not allow is refused. For web search, allow the model name `search`; for web fetch, allow `web-fetch`. If the request names a combo in `model`, allow the combo's targets instead, such as `tavily-search/web`. A combo uses only the models they allow; a pipeline combo needs all of its models allowed, and a fusion combo needs its judge model allowed. Before you upgrade, check that each group allows the models its keys use on these routes. A group with only deny rules allows no model until you add an allow rule. A disabled group that still has rules allows no model either: enable it, or move the key to an active group that allows the models it needs. Groups with no model rules do not change.
> - **Budgets on API keys:** every daily, weekly and monthly limit above 0 now blocks requests in its own period. Until now, only the limit picked in **Reset Interval** did. The Production and Dev templates save a daily and a monthly limit together, so a key that uses them can start to answer 429 at its daily limit. Check your keys in **Costs > Budget**, and set to 0 any limit that should not block. (#22168)
> - **Login off, used from another machine or in Docker:** the routes that start processes (such as the CLI tools pages, plugins, skill installs, tunnels, automatic updates, MITM, embedded services and ACP agents) now need a dashboard session or an API key with the `manage` scope. The MCP endpoint accepts these too, or a key with `mcp:connect` plus the scopes of the tools it calls. In Docker with a published port this applies even on the same computer, because the container sees an address of the Docker network. Without Docker, `http://localhost:20128` on the machine that runs OmniRoute keeps working without login. If you have a password, turn on **Require login** in **Settings > Security**. If you have none, set `INITIAL_PASSWORD` to a strong password and restart OmniRoute: it saves the password and turns login on. (#23026)
> …

### [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55)
<sub>2026-12-06 · 24d ago</sub>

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
| 2026-12-31 | [Merge PR #25153: fix(usage): keep cache_write_tokens in streamed Chat…](https://github.com/cheaper-inference/OmniRoute/commit/a81addfff7b9b5e54a7085d2b62119c0c6b60750) | diegosouzapw |
| 2026-12-31 | [Merge PR #25154: fix(usage): price summed usage rows without the long…](https://github.com/cheaper-inference/OmniRoute/commit/d8d0c8d88cfd25d2e3150b68bffaeb87f20e5c2b) | diegosouzapw |
| 2026-12-31 | [Merge PR #24997: refactor: preserve account types across selection st…](https://github.com/cheaper-inference/OmniRoute/commit/ae73a406e23ebf381128a67532bedf1a310d6df4) | diegosouzapw |
| 2026-12-31 | [Merge PR #24995: refactor: type accessibility violations and contrast…](https://github.com/cheaper-inference/OmniRoute/commit/80b46e15cc7d005ba19d0ad7649a6a389662f449) | diegosouzapw |
| 2026-12-31 | [Merge PR #24958: refactor: narrow text parts when hoisting system mes…](https://github.com/cheaper-inference/OmniRoute/commit/befdf30eb4d92f003d918ef36df0a48a97937779) | diegosouzapw |
| 2026-12-31 | [Merge PR #24950: refactor: validate provider availability windows and…](https://github.com/cheaper-inference/OmniRoute/commit/91171469d4ff944a4b0978c60e6f1da2c23086e3) | diegosouzapw |
| 2026-12-31 | [Merge PR #25083: test: validate runtime and package metadata in the T…](https://github.com/cheaper-inference/OmniRoute/commit/7397bc33166f30dd7d8a1ab9f13b78c9b1b621b5) | diegosouzapw |
| 2026-12-31 | [Merge PR #25005: test: type custom endpoint path fixtures (@JxnLexn)](https://github.com/cheaper-inference/OmniRoute/commit/003f84a78f1a59293e30ea2b02f5b73d7e066c3b) | diegosouzapw |
| 2026-12-31 | [Merge PR #25134: fix(quota): parallel Grok Web quota reads send the l…](https://github.com/cheaper-inference/OmniRoute/commit/cf14b94f249c4e0079d528bfd2c784d831171938) | diegosouzapw |
| 2026-12-31 | [Merge PR #25129: fix(providers): send source photos to KIE in the fie…](https://github.com/cheaper-inference/OmniRoute/commit/46ee1d72fcf9491c122f4f6e7ca8458d39cf076b) | diegosouzapw |

[See all commits ↗](https://github.com/cheaper-inference/OmniRoute/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cheaper-inference/OmniRoute.git
```
