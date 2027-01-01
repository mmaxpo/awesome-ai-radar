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
| ⭐ **Stars** | 98.6k |
| 🍴 **Forks** | 15.8k |
| 🐞 **Open issues + PRs** | [435](https://github.com/cheaper-inference/OmniRoute/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 8% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `a2a` `ai-agents` `ai-gateway` `anthropic` `claude` `claude-code` `cline` `codex` `copilot` `cursor` `deepseek` `free-ai` `gemini` `llm-gateway` `mcp` `openai` `openai-proxy` `qwen` `token-saver` `kimi` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-02-13 |
| 📦 **Latest release** | [v3.8.57](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.57) — 2027-01-01 |
| 🌿 **Default branch** | `release/v3.8.58` |
| 💾 **Size** | 4794.6 MB |
| 🌐 **Website** | https://omniroute.online |

## 📦 Recent releases

### [v3.8.57](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.57)
<sub>2027-01-01 · today</sub>

> **OmniRoute v3.8.57**
> _Full per-change ledger: [`CHANGELOG.md` → `[3.8.57]`](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.57/CHANGELOG.md), also attached to this release as `CHANGELOG-v3.8.57.md`._
> **⚠️ Before you upgrade**
> - **Kubernetes with the Kustomize overlays:** the overlays no longer publish an Ingress, and a new NetworkPolicy blocks traffic from outside the namespace. Before you run `kubectl apply -k`, enable the `ingress-nginx` or `ingress-traefik` component in your overlay and set your host. If you use your own Ingress, gateway, LoadBalancer or NodePort, or monitor from another namespace, add a NetworkPolicy that allows it. Helm installs do not change. (#21640)
> - **Retired providers:** Clarifai, Lambda AI, Galadriel, CrofAI, PlayHT, `gitlawb-gmi`, MegaBrain and RenderHour are gone. Their connections are switched off, and a request that names one gets a 410; a combo moves on to the next model. Replace them in your apps and combos. Save a `gitlawb-gmi` key under `gitlawb`. A RenderHour model requested without a provider, such as `wan-3.0`, gets a 400 unless another provider serves it. (#24596, #24301, #24313)
> - **Custom providers and prefixes:** if your custom provider uses `clarifai`, `playht`, `crof`, `galadriel`, `lambda`, `lambda-ai`, `gitlawb-gmi`, `glb-gmi`, `mb`, `megabrain` or `renderhour` as its prefix, its requests now get a 410. A prefix equal to one of the new speech, transcription or rerank providers, such as `lemonfox`, `pinecone` or `tts-ai`, stops serving those requests. Change the prefix, then update combos and API key model lists, blocked models included. (#24580, #24598, #24596, #24301, #24313)
> …

### [v3.8.56](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.56)
<sub>2026-12-24 · 8d ago</sub>

> **OmniRoute v3.8.56**
> _Full per-change ledger: [`CHANGELOG.md` → `[3.8.56]`](https://github.com/cheaper-inference/OmniRoute/blob/v3.8.56/CHANGELOG.md), also attached to this release as `CHANGELOG-v3.8.56.md`._
> **⚠️ Before you upgrade**
> - **API keys in groups with model rules:** the rules now also apply to combos, web search (`/v1/search`), web fetch (`/v1/web/fetch`) and the other `/v1` routes, such as embeddings, images, video, audio, moderation and rerank, not only to direct chat. A request for a model that the key's groups do not allow is refused. For web search, allow the model name `search`; for web fetch, allow `web-fetch`. If the request names a combo in `model`, allow the combo's targets instead, such as `tavily-search/web`. A combo uses only the models they allow; a pipeline combo needs all of its models allowed, and a fusion combo needs its judge model allowed. Before you upgrade, check that each group allows the models its keys use on these routes. A group with only deny rules allows no model until you add an allow rule. A disabled group that still has rules allows no model either: enable it, or move the key to an active group that allows the models it needs. Groups with no model rules do not change.
> - **Budgets on API keys:** every daily, weekly and monthly limit above 0 now blocks requests in its own period. Until now, only the limit picked in **Reset Interval** did. The Production and Dev templates save a daily and a monthly limit together, so a key that uses them can start to answer 429 at its daily limit. Check your keys in **Costs > Budget**, and set to 0 any limit that should not block. (#22168)
> - **Login off, used from another machine or in Docker:** the routes that start processes (such as the CLI tools pages, plugins, skill installs, tunnels, automatic updates, MITM, embedded services and ACP agents) now need a dashboard session or an API key with the `manage` scope. The MCP endpoint accepts these too, or a key with `mcp:connect` plus the scopes of the tools it calls. In Docker with a published port this applies even on the same computer, because the container sees an address of the Docker network. Without Docker, `http://localhost:20128` on the machine that runs OmniRoute keeps working without login. If you have a password, turn on **Require login** in **Settings > Security**. If you have none, set `INITIAL_PASSWORD` to a strong password and restart OmniRoute: it saves the password and turns login on. (#23026)
> …

### [v3.8.55](https://github.com/cheaper-inference/OmniRoute/releases/tag/v3.8.55)
<sub>2026-12-06 · 25d ago</sub>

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
| 2027-01-01 | [Merge PR #25237: fix(routing): send each combo step with an account o…](https://github.com/cheaper-inference/OmniRoute/commit/cca4562deb8b2c8482bb867c4951cab4d94ea25e) | diegosouzapw |
| 2027-01-01 | [Merge PR #25214: fix(api): read the thinking of Ollama chat history a…](https://github.com/cheaper-inference/OmniRoute/commit/97eced894f76e9cdd4f3b80387df8316b97e2b76) | diegosouzapw |
| 2027-01-01 | [Merge PR #25213: fix(cli): name the file that holds the storage key a…](https://github.com/cheaper-inference/OmniRoute/commit/49f1deb4ae3b1cd14ee4135aca506901eec6087e) | diegosouzapw |
| 2027-01-01 | [Merge PR #25209: fix(compression): keep distinct system prompts and a…](https://github.com/cheaper-inference/OmniRoute/commit/b03324d47076c808ffca5cd6fd987a719a60d894) | diegosouzapw |
| 2027-01-01 | [Merge PR #25207: fix(api): list a huge limit or offset on keys, provi…](https://github.com/cheaper-inference/OmniRoute/commit/b4944bf584d261b715f71784afc3990b988e4f71) | diegosouzapw |
| 2027-01-01 | [Merge PR #22139: fix(a2a): honor returnImmediately in message/send an…](https://github.com/cheaper-inference/OmniRoute/commit/9e28d0024fa9e3e7e7a53d353aa33232228d62ed) | diegosouzapw |
| 2027-01-01 | [Merge branch 'release/v3.8.58' into fix/combo-step-account-provider-2](https://github.com/cheaper-inference/OmniRoute/commit/bc382fb44f2a0f2fed0bc478367d225c3e5900fa) | diegosouzapw |
| 2027-01-01 | [Merge pull request #25252 from cheaper-inference/chore/derived-bump-v…](https://github.com/cheaper-inference/OmniRoute/commit/419c7fb8efba20c0c7a07925dd5f8e9590ce70a7) | diegosouzapw |
| 2027-01-01 | [chore(docs): move the derived-facts version to 3.8.58](https://github.com/cheaper-inference/OmniRoute/commit/32b2fe0ff46da66802452b627a678b658a431ff5) | diegosouzapw |
| 2027-01-01 | [chore(release): open the v3.8.58 cycle](https://github.com/cheaper-inference/OmniRoute/commit/0aeaa468c72a05493bc63399181b1c153714e14c) | diegosouzapw |

[See all commits ↗](https://github.com/cheaper-inference/OmniRoute/commits)

## ⬇️ Get it

```bash
git clone https://github.com/cheaper-inference/OmniRoute.git
```
