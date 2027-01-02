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
| ⭐ **Stars** | 595 |
| 🍴 **Forks** | 85 |
| 🐞 **Open issues + PRs** | [45](https://github.com/pizza-bot-app/pizza-bot/issues) |
| 💻 **Languages** | TypeScript 93% · JavaScript 3% · CSS 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agentic-ai` `ai-agents` `amazon-bedrock` `deepagents` `electron` `human-in-the-loop` `langgraph` `local-first` `mcp` `typescript` `langchain` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-06-26 |
| 📦 **Latest release** | [v2.0.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v2.0.0) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 31.4 MB |
| 🌐 **Website** | https://github.com/pizza-bot-app/pizza-bot/releases |

## 📦 Recent releases

### [v2.0.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v2.0.0) — Pizza Bot OSS 2.0.0
<sub>2026-12-27 · 5d ago</sub>

> **Upgrading from 1.x?** Read [Upgrading from 1.x](https://github.com/pizza-bot-app/pizza-bot#upgrading-from-1x) first. Automations were off by default in 1.x. Unless you had turned them on, any schedule or webhook that is still enabled starts firing after the upgrade. To keep one paused, disable it under **Routines**. Upgrade the backend and every client together.
> **Highlights**
> - **Agents you design.** Give each agent its own instructions, model, tools, skills, and approvals. Pizza Bot delegates to agents, or you can message one directly. Each keeps its own notes, which you can read and edit. (#223, #257, #321)
> - **Todos that agents work on.** Assign a Todo to an agent and it works in background check-ins, posts updates, and asks you questions on the Todo itself. (#257, #328, #331)
> - **Graphs.** Describe a workflow and Pizza Bot drafts a graph of tool, model, agent, decision, and human steps. You review it, edit it, and watch it run live. Plugins can ship graphs too. (#222, #247, #346, #381)
> - **Routines.** Automations are now called Routines, and there is no longer one switch that turns them all off. You can still disable any schedule or webhook individually. A schedule or webhook can start a conversation with any agent, or run a graph. (#334, #356, #367)
> …

### [v1.5.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.5.0) — Pizza Bot OSS 1.5.0
<sub>2026-12-13 · 20d ago</sub>

> **Highlights**
> - **Four new model providers.** You can use [TrustedRouter](https://trustedrouter.com), [LLMTR](https://llmtr.com), Morse, and Atlara as model providers. TrustedRouter lists its privacy presets, like `trustedrouter/zdr`, as models, and **Advanced request JSON** can set a privacy floor such as `{"min_privacy": 2}`. Thanks to @jperla, @knowhycodata, @danruif, and @sachinkrgarg for their first contributions! (#261, #274, #285, #298)
> - **Gemini 4 on Vertex AI with no setup.** A Vertex AI Express key now reaches Gemini 4 models without a project ID. When Express can't serve a model, Pizza Bot retries once on the key's own project and keeps using it. Container deployments can set `GOOGLE_CLOUD_PROJECT` and `GOOGLE_CLOUD_LOCATION` instead. Settings shows which Vertex AI endpoint is in use and explains the project and location fields. (#264)
> - **Retrying a failed turn doesn't repeat your message.** Resending after a failure re-runs the turn instead of adding a second copy of your message. The error banner has a **Retry** button that uses the composer's current model. If two runs are already going, Retry waits its turn instead of slowing down the rest of the app. (#264, #266)
> - **Settings stays in step with the server.** Provider settings reload when you open Settings or come back to the window, so a change made in another client shows up without a full reload. That includes a provider's sign-in method. Fields you're editing keep your changes. (#264, #266)
> - **Cheaper subagent runs.** Subagent model calls now use Anthropic and Bedrock prompt caching, as the main agent's calls already do, so long delegated tasks don't re-read their whole context at the full price on every step. (#292)
> …

### [v1.4.0](https://github.com/pizza-bot-app/pizza-bot/releases/tag/v1.4.0) — Pizza Bot OSS 1.4.0
<sub>2026-11-26 · 1mo ago</sub>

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
<sub>2026-10-02 · 3mo ago</sub>

> **What's Changed**
> * feat(providers): add Requesty as a model provider by @Thibaultjaigu in https://github.com/pizza-bot-app/pizza-bot/pull/127
> * feat: bridge the granted filesystem into the eval sandbox by @JoeDo in https://github.com/pizza-bot-app/pizza-bot/pull/113
> * Unify model selection with a shared searchable combobox by @igorfil in https://github.com/pizza-bot-app/pizza-bot/pull/118
> * Show a list of tools for MCP by @igorfil in https://github.com/pizza-bot-app/pizza-bot/pull/115
> * Allow pasting of JSON to configure MCP by @igorfil in https://github.com/pizza-bot-app/pizza-bot/pull/116
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [Merge pull request #445 from pizza-bot-app/refactor/inline-google-wor…](https://github.com/pizza-bot-app/pizza-bot/commit/edfaa6b51d978e5bcfb353fe49e06bc0ceb89ad1) | JoeDo-aws |
| 2027-01-01 | [refactor(plugins): inline email and calendar instructions into google…](https://github.com/pizza-bot-app/pizza-bot/commit/1a969a90cf27716ca4533d99b8d3430a3eebabbe) | JoeDo |
| 2027-01-01 | [Merge pull request #442 from pizza-bot-app/refactor/chat-component-cl…](https://github.com/pizza-bot-app/pizza-bot/commit/c77559039e98f2851781fe81f81a2de93d3efffe) | JoeDo |
| 2027-01-01 | [fix(scripts): match Windows paths in the vendored UI check](https://github.com/pizza-bot-app/pizza-bot/commit/51e091bb534a7a31415b78d152ec517b22274b1a) | JoeDo |
| 2027-01-01 | [fix(web): don't time thinking that began before the chat was open](https://github.com/pizza-bot-app/pizza-bot/commit/660d091085206a32615ed92287c33e3f814ddd9c) | JoeDo |
| 2027-01-01 | [refactor(web): share chat Markdown setup, use one cn helper, and chec…](https://github.com/pizza-bot-app/pizza-bot/commit/3a515c2f42ff8d27bb7794f565aef1f4dc2f44c9) | JoeDo |
| 2027-01-01 | [Merge pull request #441 from pizza-bot-app/refactor/app-owned-chat-co…](https://github.com/pizza-bot-app/pizza-bot/commit/5aad65c6a89eae795c5d07550f0e538f8116c0dd) | JoeDo |
| 2027-01-01 | [fix(web): show live progress in the chat thinking section](https://github.com/pizza-bot-app/pizza-bot/commit/59e82b79ccc856806a0dd7a23a7c0b18b095784e) | JoeDo |
| 2027-01-01 | [refactor(web): move AI Elements-derived components to components/chat](https://github.com/pizza-bot-app/pizza-bot/commit/7baa445b22d8ca5332907f4606d9860002ff9da2) | JoeDo |
| 2027-01-01 | [Merge pull request #439 from pizza-bot-app/chore/electron-44-13](https://github.com/pizza-bot-app/pizza-bot/commit/e05988669ba1a60378c842d85fcd430894df5561) | JoeDo |

[See all commits ↗](https://github.com/pizza-bot-app/pizza-bot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pizza-bot-app/pizza-bot.git
```
