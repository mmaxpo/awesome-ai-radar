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
| ⭐ **Stars** | 127.8k |
| 🍴 **Forks** | 16.6k |
| 🐞 **Open issues + PRs** | [330](https://github.com/earendil-works/pi/issues) |
| 💻 **Languages** | TypeScript 93% · Swift 2% · HTML 2% · C# 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2025-08-09 |
| 📦 **Latest release** | [v1.10.0](https://github.com/earendil-works/pi/releases/tag/v1.10.0) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 205.1 MB |

## 📦 Recent releases

### [v1.10.0](https://github.com/earendil-works/pi/releases/tag/v1.10.0)
<sub>2026-12-11 · 8d ago</sub>

> **New Features**
> - **GPT-6.3 Astra**: available on the `openai` and `openai-codex` providers. See [Providers](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/providers.md).
> - **llama.cpp thinking levels from the chat template**: models whose template reports effort levels offer exactly those in `/thinking` (Qwen3.8: `low`, `medium`, `xhigh`), and a level turns thinking on even where the server sets `reasoning = off`. See [Thinking levels](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/llama-cpp.md#thinking-levels).
> - **Faster rendering of long transcripts**: regular mode reuses unchanged rows above the screen, so a frame of a 50,000-line transcript takes about 8 ms instead of 57 ms, and wrapping non-ASCII text such as Cyrillic is about 8 times faster.
> **Breaking Changes**
> - The `codemode` tool's `reachesTools` returns no tools: its scripts wait for tools that are still coming through pending namespaces, so an extension that registers tools late from its `tool_call` handler no longer learns which tools a script names. Declare such tools' namespace with `pi.registerPendingNamespace()` instead
> …

### [v1.9.1](https://github.com/earendil-works/pi/releases/tag/v1.9.1)
<sub>2026-12-10 · 9d ago</sub>

> **New Features**
> - Shipped Radius memberships. Radius extends Pi, starting with Inference. Read more [here](https://earendil.com/posts/radius/).
> **Changed**
> - The system prompt now names the model it is sent to in a `model` section, which follows model switches. Without it, Qwen4 35B A3B skipped reasoning on about half of its agent turns.
> - Radius now defaults to `deepseek-v4.1-flash`; the `balanced` virtual model was retired.
> **Fixed**
> …

### [v1.9.0](https://github.com/earendil-works/pi/releases/tag/v1.9.0)
<sub>2026-12-09 · 10d ago</sub>

> **New Features**
> - **Google AI Ultra plan sign-in**: `/login google-ai-ultra` gives Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite on the plan's monthly allowance. See [Google AI Ultra plan](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan).
> - **Codemode `api()` lookup and a shorter description**: scripts look up namespaces and tools with `api()`, and the tools scripts can call, MCP servers included, are listed in a `codemode` system prompt section. See [Find tools](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/codemode.md#find-tools).
> - **Ranked and labelled models**: `/model` shows labels such as `preset`, `hf cache` and `draft for <preset>`, and lists llama.cpp's loaded models and presets above cache copies and draft models. See [Manage models](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/llama-cpp.md#manage-models) and [custom providers](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/custom-provider.md#supply-and-refresh-models).
> **Added**
> - Added Google AI Ultra plan sign-in: `/login google-ai-ultra` gives Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite on the plan's monthly allowance. See [subscriptions.md](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan) ([#12614](https://github.com/earendil-works/pi/pull/12614))
> …

### [v1.8.0](https://github.com/earendil-works/pi/releases/tag/v1.8.0)
<sub>2026-12-03 · 16d ago</sub>

> **New Features**
> - **[MCP 2026-07-28](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#protocol-versions):** Pi speaks the stateless MCP revision with servers that reject `initialize`, or with any server when `"protocol": "2026-07-28"` is set.
> - **[mcp.json schema](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#configure-servers):** Add `"$schema": "https://pi.dev/schemas/mcp.schema.json"` to `mcp.json` for editor validation and completion.
> - **[Unloaded llama.cpp models in `/model`](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/llama-cpp.md):** When the router autoloads models, `/model` lists models from the Hugging Face cache and `--models-dir`, not only presets.
> - **[OpenRouter `/images` models](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/codemode.md#generate-images):** Codemode image generation supports OpenRouter image models that are served only on `POST /images`.
> - **[`pi.appendUsage()`](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/extensions.md#piappendusagerecord):** Extensions can record model usage that the session's messages do not carry, such as a subagent's; the footer's cost and session stats count it.
> …

### [v1.7.0](https://github.com/earendil-works/pi/releases/tag/v1.7.0)
<sub>2026-11-27 · 22d ago</sub>

> **New Features**
> - **[Terminal session resume](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/terminal-setup.md#program-resume):** Compatible terminals can reopen the current pi session after a restart with its original profile, tool restrictions, and instructions.
> - **[Image generation in codemode](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/codemode.md#generate-images):** Generate images with Radius, or set the aspect ratio and size when using OpenRouter image models.
> - **GitHub Copilot prompt caching:** Changing the thinking level preserves the prompt cache on supported Claude 5.x and GPT-6 models. Supported Claude 5.x models also keep the cache when tools change, and Copilot Claude models support [cache warming](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/settings.md#model-and-thinking).
> **Breaking Changes**
> - Removed telemetry reporting from pi for new installs and updates (`/api/report-install`), the `enableInstallTelemetry` setting (`SettingsManager.getEnableInstallTelemetry()` / `setEnableInstallTelemetry()`), and `PI_TELEMETRY`
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [fix(pi-roam): the title bar's Pi mark to Home is left out in every ho…](https://github.com/earendil-works/pi/commit/43ea3c5f45fb5d223c3e6f9577150848a3475ad4) | mitsuhiko |
| 2026-12-20 | [feat(p4): a + pick outside the chat's group opens as a tab of that group](https://github.com/earendil-works/pi/commit/0d3807b86c1c1a1f2fd97c91e79192ce8fe3a327) | mitsuhiko |
| 2026-12-20 | [fix(pi-roam): dismiss the session request sheet after a reply (ERNDL-…](https://github.com/earendil-works/pi/commit/51c98db77b1f2376248cbe1a8bdb90be592b6ac3) | carenthomas |
| 2026-12-20 | [fix(pi-roam): leave room for the folder path in the phone command menu](https://github.com/earendil-works/pi/commit/1a801c34731f57d06804f96fa60d439bf7795b07) | carenthomas |
| 2026-12-20 | [fix(pi-roam): return to the empty Inbox after the last request clears…](https://github.com/earendil-works/pi/commit/efba227a981f091526bbe450ae2c85eeac17e81a) | carenthomas |
| 2026-12-20 | [fix(pi-roam): use the sidebar row sheet for Model on phones](https://github.com/earendil-works/pi/commit/ce1f693dcecf4aa61f33a546314de068d87da416) | carenthomas |
| 2026-12-20 | [fix(pi-roam): tests follow Share's sizes and canvas, drawers without …](https://github.com/earendil-works/pi/commit/9b3cac55b693868e0c2455b5c15af9d9780f4373) | badlogic |
| 2026-12-20 | [fix(pi-roam): Read on a machine, second review: Use never waits on fo…](https://github.com/earendil-works/pi/commit/52a67dd51869873fbdc5784ddf929f57cad9c6b6) | badlogic |
| 2026-12-20 | [refactor(pi-roam): open points settled: PublicBase, no ProfileValueRo…](https://github.com/earendil-works/pi/commit/2a6ba50c95c1ece473cf89c3d66e87d1597526a8) | badlogic |
| 2026-12-20 | [feat(pi-roam): the title bar starts with the Pi mark, a link Home, fo…](https://github.com/earendil-works/pi/commit/d3930652743c1b3c40fd7478662c58fef7dc12dd) | badlogic |

[See all commits ↗](https://github.com/earendil-works/pi/commits)

## ⬇️ Get it

```bash
git clone https://github.com/earendil-works/pi.git
```
