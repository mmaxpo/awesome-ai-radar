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
| ⭐ **Stars** | 99.0k |
| 🍴 **Forks** | 15.9k |
| 🐞 **Open issues + PRs** | [400](https://github.com/cheaper-inference/OmniRoute/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 8% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex` `copilot` `cursor` `deepseek` `free-ai` `gemini` `llm-gateway` `mcp` `openai` `openai-proxy` `qwen` `token-saver` `kimi` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v3.8.57](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.57) — 2027-01-01 |
| 🌿 **Default branch** | `release/v3.8.58` |
| 💾 **Size** | 4803.5 MB |
| 🌐 **Website** | https://omniroute.online |

## 📦 Recent releases

### [v3.8.57](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.57)
<sub>2027-01-01 · yesterday</sub>

> **Please update to OmniRoute v3.8.57**
> Version 3.8.57 fixes serious security problems in v3.8.56 and earlier. Please update now. **At least one of them has already been used against servers open to the internet.**
> **How to update**
> - npm: `npm install -g omniroute@latest`, then restart OmniRoute.
> - Docker: pull the image with the tag `3.8.57` and recreate the container. If you build the image from the repository, update your copy to v3.8.57 and build again.
> - Desktop app: install v3.8.57 from the release page on GitHub.
> …

### [v3.8.56](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.56)
<sub>2026-12-24 · 9d ago</sub>

> **OmniRoute v3.8.56**
> _Full per-change ledger: [`CHANGELOG.md` → `[3.8.56]`](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.56/CHANGELOG.md), also attached to this release as `CHANGELOG-v3.8.56.md`._
> **⚠️ Before you upgrade**
> - **API keys in groups with model rules:** the rules now also apply to combos, web search (`/v1/search`), web fetch (`/v1/web/fetch`) and the other `/v1` routes, such as embeddings, images, video, audio, moderation and rerank, not only to direct chat. A request for a model that the key's groups do not allow is refused. For web search, allow the model name `search`; for web fetch, allow `web-fetch`. If the request names a combo in `model`, allow the combo's targets instead, such as `tavily-search/web`. A combo uses only the models they allow; a pipeline combo needs all of its models allowed, and a fusion combo needs its judge model allowed. Before you upgrade, check that each group allows the models its keys use on these routes. A group with only deny rules allows no model until you add an allow rule. A disabled group that still has rules allows no model either: enable it, or move the key to an active group that allows the models it needs. Groups with no model rules do not change.
> - **Budgets on API keys:** every daily, weekly and monthly limit above 0 now blocks requests in its own period. Until now, only the limit picked in **Reset Interval** did. The Production and Dev templates save a daily and a monthly limit together, so a key that uses them can start to answer 429 at its daily limit. Check your keys in **Costs > Budget**, and set to 0 any limit that should not block. (#22168)
> - **Login off, used from another machine or in Docker:** the routes that start processes (such as the CLI tools pages, plugins, skill installs, tunnels, automatic updates, MITM, embedded services and ACP agents) now need a dashboard session or an API key with the `manage` scope. The MCP endpoint accepts these too, or a key with `mcp:connect` plus the scopes of the tools it calls. In Docker with a published port this applies even on the same computer, because the container sees an address of the Docker network. Without Docker, `http://localhost:20128` on the machine that runs OmniRoute keeps working without login. If you have a password, turn on **Require login** in **Settings > Security**. If you have none, set `INITIAL_PASSWORD` to a strong password and restart OmniRoute: it saves the password and turns login on. (#23026)
> …

### [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55)
<sub>2026-12-06 · 26d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [Merge PR #25678: fix(db): store the password of an account proxy like…](https://github.com/cheaper-inference/OmniRoute/commit/fad9261e20d1a79e4db01241c2182219adca4061) | diegosouzapw |
| 2027-01-02 | [Merge PR #25595: fix(proxy): show a proxy the way the proxy list does…](https://github.com/cheaper-inference/OmniRoute/commit/531a2f5daefd7981523fba6dd16e1e2e532ee018) | diegosouzapw |
| 2027-01-02 | [Merge PR #25648: fix(obsidian): copying through the WebDAV server kee…](https://github.com/cheaper-inference/OmniRoute/commit/b17bfbfcca1d6d204256d23aaade5fd344845923) | diegosouzapw |
| 2027-01-02 | [Merge PR #25547: fix(authz): make the origin of a request explicit at…](https://github.com/cheaper-inference/OmniRoute/commit/5f7000aa856e19ff4482ba5a06d1a3df2e3c63cf) | diegosouzapw |
| 2027-01-02 | [Merge PR #25684: fix(i18n): keep product names and identifiers out of…](https://github.com/cheaper-inference/OmniRoute/commit/12deb3c8784e6c6e72dada872cb7123fbbcb62b8) | diegosouzapw |
| 2027-01-02 | [Merge PR #25698: fix(mcp): describe the answer format of omniroute_cc…](https://github.com/cheaper-inference/OmniRoute/commit/33d543515f776ee29960bf1b932ced3fad5abe05) | diegosouzapw |
| 2027-01-02 | [Merge PR #25326: docs(docker): correct the shared SQLite and health c…](https://github.com/cheaper-inference/OmniRoute/commit/0b81313dc0bff7370cd1e18e4106042b6dbe5a31) | diegosouzapw |
| 2027-01-02 | [docs(changelog): number the note for #25698](https://github.com/cheaper-inference/OmniRoute/commit/924b0ea7235efdd0bd937b452289b7becc1ea364) | diegosouzapw |
| 2027-01-02 | [Merge PR #25683: test: keep temporary files out of tests/ (@diegosouz…](https://github.com/cheaper-inference/OmniRoute/commit/f5eb2dedc8c6c9a2e2e72e18c50e6edd79569a74) | diegosouzapw |
| 2027-01-02 | [docs(docker): keep only the shared SQLite and health check corrections](https://github.com/cheaper-inference/OmniRoute/commit/a4aa2a093a04ac5181729fab186153901e617932) | xiaoyaner0201 |

[See all commits ↗](https://github.com/cheaper-inference/OmniRoute/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cheaper-inference/OmniRoute.git
```
