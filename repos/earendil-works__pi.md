# earendil-works/pi

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/earendil-works/pi)

> AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Agent toolkit: unified LLM API, agent loop, TUI and the pi coding-agent CLI |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 129.2k |
| 🍴 **Forks** | 16.8k |
| 🐞 **Open issues + PRs** | [340](https://github.com/earendil-works/pi/issues) |
| 💻 **Languages** | TypeScript 93% · Swift 2% · HTML 2% · C# 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2025-08-09 |
| 📦 **Latest release** | [v1.11.0](https://github.com/earendil-works/pi/releases/tag/v1.11.0) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 226.4 MB |

## 📦 Recent releases

### [v1.11.0](https://github.com/earendil-works/pi/releases/tag/v1.11.0)
<sub>2026-12-21 · 2d ago</sub>

> **New Features**
> - **Decision and image models in `models.json`**: declare them with `"type": "classifier"` or `"type": "image"` on any provider, and adjust built-in ones with `classifierModelOverrides` and `imageModelOverrides`. See [Declare decision and image models](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/models.md#declare-decision-and-image-models) and [Use decision models](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/models.md#use-decision-models).
> - **New models**: Claude Opus 5.6 and Claude Sonnet 5.6 on the `anthropic` provider, and Gemini Helium, now the Google AI Ultra plan's default. See [Google AI Ultra plan](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan).
> - **Radius picks your default model and shows your billing**: without a session or saved model, Pi uses the model Radius recommends for your account; the footer shows `(sub)` or `(payg)` next to the session cost, and Pi warns when Radius switches to pay-as-you-go credits. See [Radius](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/providers.md#radius).
> - **`@` file completion inserts plain paths**: selected files and folders go into the prompt without the `@`, and file tools keep a leading `@` and Unicode spaces in paths (`@types/global.d.ts`, `会議　メモ.md`).
> - **Faster long transcripts and long prompts**: streaming frames are spaced by their cost so rendering takes at most about half a core, unchanged components cost no work per frame, and in a 1,000-line prompt Up takes 0.5 ms instead of 365 ms.
> …

### [v1.10.0](https://github.com/earendil-works/pi/releases/tag/v1.10.0)
<sub>2026-12-11 · 12d ago</sub>

> **New Features**
> - **GPT-6.3 Astra**: available on the `openai` and `openai-codex` providers. See [Providers](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/providers.md).
> - **llama.cpp thinking levels from the chat template**: models whose template reports effort levels offer exactly those in `/thinking` (Qwen3.8: `low`, `medium`, `xhigh`), and a level turns thinking on even where the server sets `reasoning = off`. See [Thinking levels](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/llama-cpp.md#thinking-levels).
> - **Faster rendering of long transcripts**: regular mode reuses unchanged rows above the screen, so a frame of a 50,000-line transcript takes about 8 ms instead of 57 ms, and wrapping non-ASCII text such as Cyrillic is about 8 times faster.
> **Breaking Changes**
> - The `codemode` tool's `reachesTools` returns no tools: its scripts wait for tools that are still coming through pending namespaces, so an extension that registers tools late from its `tool_call` handler no longer learns which tools a script names. Declare such tools' namespace with `pi.registerPendingNamespace()` instead
> …

### [v1.9.1](https://github.com/earendil-works/pi/releases/tag/v1.9.1)
<sub>2026-12-10 · 13d ago</sub>

> **New Features**
> - Shipped Radius memberships. Radius extends Pi, starting with Inference. Read more [here](https://earendil.com/posts/radius/).
> **Changed**
> - The system prompt now names the model it is sent to in a `model` section, which follows model switches. Without it, Qwen4 35B A3B skipped reasoning on about half of its agent turns.
> - Radius now defaults to `deepseek-v4.1-flash`; the `balanced` virtual model was retired.
> **Fixed**
> …

### [v1.9.0](https://github.com/earendil-works/pi/releases/tag/v1.9.0)
<sub>2026-12-09 · 14d ago</sub>

> **New Features**
> - **Google AI Ultra plan sign-in**: `/login google-ai-ultra` gives Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite on the plan's monthly allowance. See [Google AI Ultra plan](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan).
> - **Codemode `api()` lookup and a shorter description**: scripts look up namespaces and tools with `api()`, and the tools scripts can call, MCP servers included, are listed in a `codemode` system prompt section. See [Find tools](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/codemode.md#find-tools).
> - **Ranked and labelled models**: `/model` shows labels such as `preset`, `hf cache` and `draft for <preset>`, and lists llama.cpp's loaded models and presets above cache copies and draft models. See [Manage models](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/llama-cpp.md#manage-models) and [custom providers](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/custom-provider.md#supply-and-refresh-models).
> **Added**
> - Added Google AI Ultra plan sign-in: `/login google-ai-ultra` gives Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite on the plan's monthly allowance. See [subscriptions.md](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan) ([#12614](https://github.com/earendil-works/pi/pull/12614))
> …

### [v1.8.0](https://github.com/earendil-works/pi/releases/tag/v1.8.0)
<sub>2026-12-03 · 20d ago</sub>

> **New Features**
> - **[MCP 2026-07-28](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#protocol-versions):** Pi speaks the stateless MCP revision with servers that reject `initialize`, or with any server when `"protocol": "2026-07-28"` is set.
> - **[mcp.json schema](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#configure-servers):** Add `"$schema": "https://pi.dev/schemas/mcp.schema.json"` to `mcp.json` for editor validation and completion.
> - **[Unloaded llama.cpp models in `/model`](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/llama-cpp.md):** When the router autoloads models, `/model` lists models from the Hugging Face cache and `--models-dir`, not only presets.
> - **[OpenRouter `/images` models](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/codemode.md#generate-images):** Codemode image generation supports OpenRouter image models that are served only on `POST /images`.
> - **[`pi.appendUsage()`](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/extensions.md#piappendusagerecord):** Extensions can record model usage that the session's messages do not carry, such as a subagent's; the footer's cost and session stats count it.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [test(pi-roam): the script thread's cache folder goes once the thread …](https://github.com/earendil-works/pi/commit/9d2e9410962f1193111c219c830861f49e8d85d7) | badlogic |
| 2026-12-24 | [refactor(pi-roam): the Role request's form goes, which nothing could …](https://github.com/earendil-works/pi/commit/718536ad8f4f6a0b743fd447132d96b20015aa4f) | badlogic |
| 2026-12-24 | [fix(pi-roam): the browser's ResizeObserver note is no page error](https://github.com/earendil-works/pi/commit/32682f2278b7df5f461b9dc75c361ad09f88325c) | badlogic |
| 2026-12-24 | [fix(pi-roam): a failed subagent's row says why in words, not "model_e…](https://github.com/earendil-works/pi/commit/43e5bbcd81cfc7f68ba5392c922981ff3629794a) | badlogic |
| 2026-12-24 | [fix(chord,pi-roam): a plugin nobody edited no longer says "files chan…](https://github.com/earendil-works/pi/commit/882d0f10e2b2914cd856abf9d527e3363bece209) | badlogic |
| 2026-12-24 | [fix(pi-roam): bind the agent tools test’s context methods to the real…](https://github.com/earendil-works/pi/commit/71bc7319baa9f19c2e4094c74b900793ab951f62) | badlogic |
| 2026-12-24 | [fix(pi-roam): show a held list’s first failure while its watch waits …](https://github.com/earendil-works/pi/commit/8054b532a44e24e9864d63c744749fecb595d410) | badlogic |
| 2026-12-24 | [docs(pi-roam): a plugin that keeps rows by a session or a person remo…](https://github.com/earendil-works/pi/commit/faee5c8dc0c64bc4b9bbcafe69f601375aa41467) | badlogic |
| 2026-12-24 | [feat(pi-roam): agentAsks in /v1/testing: an open request of a session…](https://github.com/earendil-works/pi/commit/c949c75d6bda71dfdbd879404017c750ce624750) | badlogic |
| 2026-12-24 | [fix(pi-roam): device code review follow-ups](https://github.com/earendil-works/pi/commit/d4b13774a1591bc29129be43abc4f3e03f0ad5fe) | mitsuhiko |

[See all commits ↗](https://github.com/earendil-works/pi/commits)

## ⬇️ Get it

```bash
git clone https://github.com/earendil-works/pi.git
```
