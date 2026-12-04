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
| ⭐ **Stars** | 581 |
| 🍴 **Forks** | 69 |
| 🐞 **Open issues + PRs** | [32](https://github.com/pizza-bot-app/pizza-bot/issues) |
| 💻 **Languages** | TypeScript 92% · JavaScript 5% · CSS 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agentic-ai` `ai-agents` `amazon-bedrock` `deepagents` `electron` `human-in-the-loop` `langgraph` `local-first` `mcp` `typescript` `langchain` |
| 🕒 **Last activity** | 2026-12-02 (yesterday) |
| 📅 **Created** | 2026-06-26 |
| 📦 **Latest release** | [v1.4.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.4.0) — 2026-11-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 17.0 MB |
| 🌐 **Website** | https://github.com/pizza-bot-app/pizza-bot/releases |

## 📦 Recent releases

### [v1.4.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.4.0) — Pizza Bot OSS 1.4.0
<sub>2026-11-26 · 7d ago</sub>

> **Highlights**
> - **Three new model providers.** You can use [UberLLM](https://uberllm.dev), Cheaper Inference, and [LiteLLM](https://docs.litellm.ai/docs/simple_proxy) as model providers. LiteLLM works with your own self-hosted proxy. Thanks to @al-global-tech, @aiapienthusiast, and @prodmanpd for their first contributions! (#193, #173, #172)
> - **Advanced request JSON.** OpenAI, OpenRouter, and the OpenAI-compatible gateways have an optional **Advanced request JSON** setting that adds fields, like `service_tier`, to every request. It's checked when you save, and fields Pizza Bot controls are rejected. Thanks to @JacobJans for suggesting it in [discussion #95](https://github.com/pizza-bot-app/pizza-bot/discussions/95)! (#232)
> - **Gemini 4 on Vertex AI.** The Google provider has optional **Vertex AI project ID** and **location** settings. Set a project under Settings > Providers to reach Gemini 4 models, which Vertex AI Express can't serve. (#207, #252)
> - **Google Workspace on headless and container backends.** The Gmail and Calendar plugin can read its credentials from environment variables, and `npm run auth -- --print` and `--no-browser` help you get them on a host without a browser. See [the guide](https://github.com/pizza-bot-app/pizza-bot/blob/v1.4.0/docs/GOOGLE_WORKSPACE.md#run-the-backend-in-a-container-or-on-a-headless-host). (#197)
> - **Clearer resource screens.** Selecting an MCP server, skill, memory, schedule, webhook, or plugin opens a read-only view with one action to change it: **Edit**, **Customize**, or a link to the plugin that manages it. Thanks to @igorfil for starting this with the MCP server screen. (#110, #213)
> …

### [v1.3.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.3.0) — Pizza Bot OSS 1.3.0
<sub>2026-11-10 · 23d ago</sub>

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
<sub>2026-09-19 · 2mo ago</sub>

> **What's Changed**
> * fix: stop unrelated advisories and a Windows flake from blocking merges by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/78
> * docs: point container users at building the image by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/79
> * docs: describe the published image as pullable by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/80
> * fix: reject unrecognized protocol commands instead of answering 204 by @quinnypig in https://github.com/pizza-bot-app/pizza-bot/pull/84
> * fix: stop killing the sidecar while it is still starting up by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/86
> …

### [v1.0.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.0.0) — Pizza Bot OSS 1.0.0
<sub>2026-09-08 · 2mo ago</sub>

> **What's Changed**
> * Fix parallel subagent run limits by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/3
> * Leave an empty inbox unselected until New by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/5
> * docs: recognize Pizza Bot contributors by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/7
> * docs: update Pizza Bot contributors by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/8
> * fix: deny better-sqlite3 install script so npm ci works on Windows without MSVC by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/10
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [Merge pull request #294 from pizza-bot-app/docs/model-providers-table](https://github.com/pizza-bot-app/pizza-bot/commit/3d0922bcc14e8d863b9c6c8f26e183a7f0b6b549) | JoeDo |
| 2026-12-02 | [docs: sort the provider table alphabetically](https://github.com/pizza-bot-app/pizza-bot/commit/ac8be33e8483ded599be697a82d8817559787d2d) | JoeDo |
| 2026-12-02 | [docs: turn the Model providers section into a table](https://github.com/pizza-bot-app/pizza-bot/commit/84bd4d5bf128816183af09bd4ee680052cbf584b) | JoeDo |
| 2026-12-02 | [Merge pull request #293 from pizza-bot-app/test/streamdown-plugins-te…](https://github.com/pizza-bot-app/pizza-bot/commit/eee2924c1e1b015a82048cd64d3d3f377f185fd0) | JoeDo |
| 2026-12-02 | [test(web): give the real Streamdown bundle test a 20s timeout](https://github.com/pizza-bot-app/pizza-bot/commit/85b9e61b80103426e1629c8f292e0513cab707ba) | JoeDo |
| 2026-12-02 | [Merge pull request #292 from pizza-bot-app/fix/subagent-prompt-caching](https://github.com/pizza-bot-app/pizza-bot/commit/301d4d5e4d04c60fb7b5b2e2d815d103ce0b73b5) | JoeDo |
| 2026-12-02 | [fix(runtime): add prompt caching to subagent model calls](https://github.com/pizza-bot-app/pizza-bot/commit/ee1e7bbb93b78cdbe37844cf972eac41e0e4830c) | JoeDo |
| 2026-12-02 | [Merge pull request #290 from pizza-bot-app/fix/catalog-driven-bedrock…](https://github.com/pizza-bot-app/pizza-bot/commit/b21363dfe984c21673a01972e323369f3d9a36a9) | JoeDo |
| 2026-12-02 | [fix(bedrock): drive reasoning summaries from the models.dev catalog](https://github.com/pizza-bot-app/pizza-bot/commit/f865fb16d3f9e8515ac6726bac255e4cb6b2572b) | JoeDo |
| 2026-12-02 | [Merge pull request #287 from pizza-bot-app/dependabot/npm_and_yarn/mu…](https://github.com/pizza-bot-app/pizza-bot/commit/5337b3351ec19948db24b50b020e3dd04ea735af) | JoeDo |

[See all commits ↗](https://github.com/pizza-bot-app/pizza-bot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pizza-bot-app/pizza-bot.git
```
