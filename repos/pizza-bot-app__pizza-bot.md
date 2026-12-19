# pizza-bot-app/pizza-bot

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/pizza-bot-app/pizza-bot)

> A local-first inbox for long-running AI work.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🛠 Apps & other |
| **Project** | — |
| **Why it's worth a look** | Local-first inbox for long-running AI agents (LangGraph) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 588 |
| 🍴 **Forks** | 71 |
| 🐞 **Open issues + PRs** | [38](https://github.com/pizza-bot-app/pizza-bot/issues) |
| 💻 **Languages** | TypeScript 92% · JavaScript 5% · CSS 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agentic-ai` `ai-agents` `amazon-bedrock` `deepagents` `electron` `human-in-the-loop` `langgraph` `local-first` `mcp` `typescript` `langchain` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-06-26 |
| 📦 **Latest release** | [v1.5.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.5.0) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 16.5 MB |
| 🌐 **Website** | https://github.com/pizza-bot-app/pizza-bot/releases |

## 📦 Recent releases

### [v1.5.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.5.0) — Pizza Bot OSS 1.5.0
<sub>2026-12-13 · 6d ago</sub>

> **Highlights**
> - **Four new model providers.** You can use [TrustedRouter](https://trustedrouter.com), [LLMTR](https://llmtr.com), Morse, and Atlara as model providers. TrustedRouter lists its privacy presets, like `trustedrouter/zdr`, as models, and **Advanced request JSON** can set a privacy floor such as `{"min_privacy": 2}`. Thanks to @jperla, @knowhycodata, @danruif, and @sachinkrgarg for their first contributions! (#261, #274, #285, #298)
> - **Gemini 4 on Vertex AI with no setup.** A Vertex AI Express key now reaches Gemini 4 models without a project ID. When Express can't serve a model, Pizza Bot retries once on the key's own project and keeps using it. Container deployments can set `GOOGLE_CLOUD_PROJECT` and `GOOGLE_CLOUD_LOCATION` instead. Settings shows which Vertex AI endpoint is in use and explains the project and location fields. (#264)
> - **Retrying a failed turn doesn't repeat your message.** Resending after a failure re-runs the turn instead of adding a second copy of your message. The error banner has a **Retry** button that uses the composer's current model. If two runs are already going, Retry waits its turn instead of slowing down the rest of the app. (#264, #266)
> - **Settings stays in step with the server.** Provider settings reload when you open Settings or come back to the window, so a change made in another client shows up without a full reload. That includes a provider's sign-in method. Fields you're editing keep your changes. (#264, #266)
> - **Cheaper subagent runs.** Subagent model calls now use Anthropic and Bedrock prompt caching, as the main agent's calls already do, so long delegated tasks don't re-read their whole context at the full price on every step. (#292)
> …

### [v1.4.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.4.0) — Pizza Bot OSS 1.4.0
<sub>2026-11-26 · 23d ago</sub>

> **Highlights**
> - **Three new model providers.** You can use [UberLLM](https://uberllm.dev), Cheaper Inference, and [LiteLLM](https://docs.litellm.ai/docs/simple_proxy) as model providers. LiteLLM works with your own self-hosted proxy. Thanks to @al-global-tech, @aiapienthusiast, and @prodmanpd for their first contributions! (#193, #173, #172)
> - **Advanced request JSON.** OpenAI, OpenRouter, and the OpenAI-compatible gateways have an optional **Advanced request JSON** setting that adds fields, like `service_tier`, to every request. It's checked when you save, and fields Pizza Bot controls are rejected. Thanks to @JacobJans for suggesting it in [discussion #95](https://github.com/pizza-bot-app/pizza-bot/discussions/95)! (#232)
> - **Gemini 4 on Vertex AI.** The Google provider has optional **Vertex AI project ID** and **location** settings. Set a project under Settings > Providers to reach Gemini 4 models, which Vertex AI Express can't serve. (#207, #252)
> - **Google Workspace on headless and container backends.** The Gmail and Calendar plugin can read its credentials from environment variables, and `npm run auth -- --print` and `--no-browser` help you get them on a host without a browser. See [the guide](https://github.com/pizza-bot-app/pizza-bot/blob/v1.4.0/docs/GOOGLE_WORKSPACE.md#run-the-backend-in-a-container-or-on-a-headless-host). (#197)
> - **Clearer resource screens.** Selecting an MCP server, skill, memory, schedule, webhook, or plugin opens a read-only view with one action to change it: **Edit**, **Customize**, or a link to the plugin that manages it. Thanks to @igorfil for starting this with the MCP server screen. (#110, #213)
> …

### [v1.3.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.3.0) — Pizza Bot OSS 1.3.0
<sub>2026-11-10 · 1mo ago</sub>

> **Highlights**
> - **Opper provider.** You can use [Opper](https://opper.ai/) as a model provider. Thanks to @Felixkw12 for their first contribution! (#155)
> - **Google Workspace plugin.** Pizza Bot can work with your Gmail and Google Calendar. It ships disabled and needs your own Google Cloud OAuth client, so follow the [setup guide](https://github.com/pizza-bot-app/pizza-bot/blob/v1.3.0/docs/GOOGLE_WORKSPACE.md) to turn it on. (#153)
> - **Markdown skill import.** You can import a skill from a single Markdown file as well as a ZIP bundle. (#161)
> - **arm64 backend image.** The container image is published for linux/arm64 as well as amd64. Thanks to @PatrickSun93 for their first contribution! (#149)
> - **Desktop PATH fix.** On macOS and Linux, the desktop app reads the PATH from your login shell. MCP servers that run through `npx` or Homebrew tools start when you open the app from the Dock or your launcher. (#157)
> …

### [v1.2.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.2.0) — Pizza Bot OSS 1.2.0
<sub>2026-10-02 · 2mo ago</sub>

> **What's Changed**
> * feat(providers): add Requesty as a model provider by @Thibaultjaigu in https://github.com/pizza-bot-app/pizza-bot/pull/127
> * feat: bridge the granted filesystem into the eval sandbox by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/113
> * Unify model selection with a shared searchable combobox by @igorfil in https://github.com/pizza-bot-app/pizza-bot/pull/118
> * Show a list of tools for MCP by @igorfil in https://github.com/pizza-bot-app/pizza-bot/pull/115
> * Allow pasting of JSON to configure MCP by @igorfil in https://github.com/pizza-bot-app/pizza-bot/pull/116
> …

### [v1.1.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.1.0) — Pizza Bot OSS 1.1.0
<sub>2026-09-19 · 3mo ago</sub>

> **What's Changed**
> * fix: stop unrelated advisories and a Windows flake from blocking merges by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/78
> * docs: point container users at building the image by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/79
> * docs: describe the published image as pullable by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/80
> * fix: reject unrecognized protocol commands instead of answering 204 by @quinnypig in https://github.com/pizza-bot-app/pizza-bot/pull/84
> * fix: stop killing the sidecar while it is still starting up by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/86
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Merge pull request #351 from pizza-bot-app/fix/longer-ui-screenshot-c…](https://github.com/pizza-bot-app/pizza-bot/commit/f9b9f4dd238465d1ebc0657d01a4ba590b07bd1a) | JoeDo-aws |
| 2026-12-19 | [ci: allow 500-character UI screenshot captions, truncated by character](https://github.com/pizza-bot-app/pizza-bot/commit/3bfa3ded84f8202409a20c4016f1acb1c8600d08) | JoeDo |
| 2026-12-19 | [Merge pull request #349 from pizza-bot-app/fix/inline-playwright-mcp-…](https://github.com/pizza-bot-app/pizza-bot/commit/1e1a86f9c416a13d43ae608cfbc0476bdbbdf060) | JoeDo-aws |
| 2026-12-19 | [ci: pass the Playwright MCP config inline so the review agent gets it](https://github.com/pizza-bot-app/pizza-bot/commit/6feda2d490979417dad3168d662725cca52e30b0) | JoeDo |
| 2026-12-19 | [Merge pull request #342 from pizza-bot-app/feat/next-branch-image](https://github.com/pizza-bot-app/pizza-bot/commit/8a07101203c595b81336200092fffb85e956c129) | JoeDo-aws |
| 2026-12-19 | [ci: publish multi-arch backend images for next branch](https://github.com/pizza-bot-app/pizza-bot/commit/bbeae15a99d92409670de94266e3650685860b47) | JoeDo |
| 2026-12-14 | [Merge pull request #307 from pizza-bot-app/fix/stable-prompt-timestamps](https://github.com/pizza-bot-app/pizza-bot/commit/0e3b98b87d5237ac5391bfa43ce501d7b07864c4) | JoeDo |
| 2026-12-14 | [fix(runtime): stamp each message's send time instead of the clock in …](https://github.com/pizza-bot-app/pizza-bot/commit/96b990d5ffe72eede461be2d22ccdc91e72c71d5) | JoeDo |
| 2026-12-14 | [Merge pull request #306 from pizza-bot-app/fix/security-hardening](https://github.com/pizza-bot-app/pizza-bot/commit/0e0e0b4cd3700e34d6303010db72da889fe3dfc8) | JoeDo |
| 2026-12-14 | [fix(plugin-sdk): bound the materializer wait when a grandchild holds …](https://github.com/pizza-bot-app/pizza-bot/commit/4bd642033254c9a51319391bc4e737370f65eac6) | JoeDo |

[See all commits ↗](https://github.com/pizza-bot-app/pizza-bot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pizza-bot-app/pizza-bot.git
```
