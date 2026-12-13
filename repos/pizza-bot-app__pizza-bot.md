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
| ⭐ **Stars** | 583 |
| 🍴 **Forks** | 70 |
| 🐞 **Open issues + PRs** | [32](https://github.com/pizza-bot-app/pizza-bot/issues) |
| 💻 **Languages** | TypeScript 92% · JavaScript 5% · CSS 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agentic-ai` `ai-agents` `amazon-bedrock` `deepagents` `electron` `human-in-the-loop` `langgraph` `local-first` `mcp` `typescript` `langchain` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2026-06-26 |
| 📦 **Latest release** | [v1.5.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.5.0) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 16.6 MB |
| 🌐 **Website** | https://github.com/pizza-bot-app/pizza-bot/releases |

## 📦 Recent releases

### [v1.5.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.5.0) — Pizza Bot OSS 1.5.0
<sub>2026-12-13 · today</sub>

> **Highlights**
> - **Four new model providers.** You can use [TrustedRouter](https://trustedrouter.com), [LLMTR](https://llmtr.com), Morse, and Atlara as model providers. TrustedRouter lists its privacy presets, like `trustedrouter/zdr`, as models, and **Advanced request JSON** can set a privacy floor such as `{"min_privacy": 2}`. Thanks to @jperla, @knowhycodata, @danruif, and @sachinkrgarg for their first contributions! (#261, #274, #285, #298)
> - **Gemini 4 on Vertex AI with no setup.** A Vertex AI Express key now reaches Gemini 4 models without a project ID. When Express can't serve a model, Pizza Bot retries once on the key's own project and keeps using it. Container deployments can set `GOOGLE_CLOUD_PROJECT` and `GOOGLE_CLOUD_LOCATION` instead. Settings shows which Vertex AI endpoint is in use and explains the project and location fields. (#264)
> - **Retrying a failed turn doesn't repeat your message.** Resending after a failure re-runs the turn instead of adding a second copy of your message. The error banner has a **Retry** button that uses the composer's current model. If two runs are already going, Retry waits its turn instead of slowing down the rest of the app. (#264, #266)
> - **Settings stays in step with the server.** Provider settings reload when you open Settings or come back to the window, so a change made in another client shows up without a full reload. That includes a provider's sign-in method. Fields you're editing keep your changes. (#264, #266)
> - **Cheaper subagent runs.** Subagent model calls now use Anthropic and Bedrock prompt caching, as the main agent's calls already do, so long delegated tasks don't re-read their whole context at the full price on every step. (#292)
> …

### [v1.4.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.4.0) — Pizza Bot OSS 1.4.0
<sub>2026-11-26 · 17d ago</sub>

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
<sub>2026-09-19 · 2mo ago</sub>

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
| 2026-12-13 | [Merge pull request #301 from pizza-bot-app/docs/pin-backend-image-1-5-0](https://github.com/pizza-bot-app/pizza-bot/commit/04dd85b01eccca4a424dd5613e4a641b49faa5b6) | JoeDo |
| 2026-12-13 | [docs: pin the standalone backend example to the 1.5.0 image](https://github.com/pizza-bot-app/pizza-bot/commit/f22c3aa1706c7abed73a030bb24363135ca80d84) | JoeDo |
| 2026-12-13 | [Merge pull request #300 from pizza-bot-app/release/v1.5.0](https://github.com/pizza-bot-app/pizza-bot/commit/5defece0763b94ab9c00ee90c6b4d132363f22bc) | JoeDo |
| 2026-12-13 | [chore: release v1.5.0](https://github.com/pizza-bot-app/pizza-bot/commit/fc6c2a5319aea56c1032266b478463f84687a07c) | JoeDo |
| 2026-12-13 | [Merge pull request #299 from pizza-bot-app/fix/security-dependency-bumps](https://github.com/pizza-bot-app/pizza-bot/commit/80d4e054520ae3492fac0b4cc1de4be6fc8e536d) | JoeDo |
| 2026-12-13 | [fix(providers): drop the Anthropic refusal shim now upstream ships it](https://github.com/pizza-bot-app/pizza-bot/commit/1ba1ba20c844622a5456223311a526677518dd95) | JoeDo |
| 2026-12-13 | [fix(deps): bump @streamdown/math to 1.1.0 for patched KaTeX](https://github.com/pizza-bot-app/pizza-bot/commit/16563dfb3427c1d36c14b79f61ed1d15b5ca85e2) | JoeDo |
| 2026-12-13 | [Merge pull request #298 from sachinkrgarg/feat/atlara-provider](https://github.com/pizza-bot-app/pizza-bot/commit/0d9f0879c79b4edbbcde721626975872431f4d69) | JoeDo |
| 2026-12-13 | [feat(providers): add Atlara as a model provider](https://github.com/pizza-bot-app/pizza-bot/commit/6b01e4bd3d2f9e24ab96ee24ad58d456fb1d16dd) | sachinkrgarg |
| 2026-12-06 | [fix(deps): bump transitive tar to 7.5.24 (#296)](https://github.com/pizza-bot-app/pizza-bot/commit/36693a0d8c95c29f7af5107f30e16a0a4f70d057) | JoeDo |

[See all commits ↗](https://github.com/pizza-bot-app/pizza-bot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pizza-bot-app/pizza-bot.git
```
