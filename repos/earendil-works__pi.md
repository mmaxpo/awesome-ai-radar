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
| ⭐ **Stars** | 128.0k |
| 🍴 **Forks** | 16.7k |
| 🐞 **Open issues + PRs** | [329](https://github.com/earendil-works/pi/issues) |
| 💻 **Languages** | TypeScript 93% · Swift 2% · HTML 2% · C# 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2025-08-09 |
| 📦 **Latest release** | [v1.10.0](https://github.com/earendil-works/pi/releases/tag/v1.10.0) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 216.6 MB |

## 📦 Recent releases

### [v1.10.0](https://github.com/earendil-works/pi/releases/tag/v1.10.0)
<sub>2026-12-11 · 9d ago</sub>

> **New Features**
> - **GPT-6.3 Astra**: available on the `openai` and `openai-codex` providers. See [Providers](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/providers.md).
> - **llama.cpp thinking levels from the chat template**: models whose template reports effort levels offer exactly those in `/thinking` (Qwen3.8: `low`, `medium`, `xhigh`), and a level turns thinking on even where the server sets `reasoning = off`. See [Thinking levels](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/llama-cpp.md#thinking-levels).
> - **Faster rendering of long transcripts**: regular mode reuses unchanged rows above the screen, so a frame of a 50,000-line transcript takes about 8 ms instead of 57 ms, and wrapping non-ASCII text such as Cyrillic is about 8 times faster.
> **Breaking Changes**
> - The `codemode` tool's `reachesTools` returns no tools: its scripts wait for tools that are still coming through pending namespaces, so an extension that registers tools late from its `tool_call` handler no longer learns which tools a script names. Declare such tools' namespace with `pi.registerPendingNamespace()` instead
> …

### [v1.9.1](https://github.com/earendil-works/pi/releases/tag/v1.9.1)
<sub>2026-12-10 · 10d ago</sub>

> **New Features**
> - Shipped Radius memberships. Radius extends Pi, starting with Inference. Read more [here](https://earendil.com/posts/radius/).
> **Changed**
> - The system prompt now names the model it is sent to in a `model` section, which follows model switches. Without it, Qwen4 35B A3B skipped reasoning on about half of its agent turns.
> - Radius now defaults to `deepseek-v4.1-flash`; the `balanced` virtual model was retired.
> **Fixed**
> …

### [v1.9.0](https://github.com/earendil-works/pi/releases/tag/v1.9.0)
<sub>2026-12-09 · 11d ago</sub>

> **New Features**
> - **Google AI Ultra plan sign-in**: `/login google-ai-ultra` gives Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite on the plan's monthly allowance. See [Google AI Ultra plan](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan).
> - **Codemode `api()` lookup and a shorter description**: scripts look up namespaces and tools with `api()`, and the tools scripts can call, MCP servers included, are listed in a `codemode` system prompt section. See [Find tools](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/codemode.md#find-tools).
> - **Ranked and labelled models**: `/model` shows labels such as `preset`, `hf cache` and `draft for <preset>`, and lists llama.cpp's loaded models and presets above cache copies and draft models. See [Manage models](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/llama-cpp.md#manage-models) and [custom providers](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/custom-provider.md#supply-and-refresh-models).
> **Added**
> - Added Google AI Ultra plan sign-in: `/login google-ai-ultra` gives Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite on the plan's monthly allowance. See [subscriptions.md](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan) ([#12614](https://github.com/earendil-works/pi/pull/12614))
> …

### [v1.8.0](https://github.com/earendil-works/pi/releases/tag/v1.8.0)
<sub>2026-12-03 · 18d ago</sub>

> **New Features**
> - **[MCP 2026-07-28](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#protocol-versions):** Pi speaks the stateless MCP revision with servers that reject `initialize`, or with any server when `"protocol": "2026-07-28"` is set.
> - **[mcp.json schema](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#configure-servers):** Add `"$schema": "https://pi.dev/schemas/mcp.schema.json"` to `mcp.json` for editor validation and completion.
> - **[Unloaded llama.cpp models in `/model`](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/llama-cpp.md):** When the router autoloads models, `/model` lists models from the Hugging Face cache and `--models-dir`, not only presets.
> - **[OpenRouter `/images` models](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/codemode.md#generate-images):** Codemode image generation supports OpenRouter image models that are served only on `POST /images`.
> - **[`pi.appendUsage()`](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/extensions.md#piappendusagerecord):** Extensions can record model usage that the session's messages do not carry, such as a subagent's; the footer's cost and session stats count it.
> …

### [v1.7.0](https://github.com/earendil-works/pi/releases/tag/v1.7.0)
<sub>2026-11-27 · 23d ago</sub>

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
| 2026-12-21 | [fix(pi-roam): the base's old-prefix comments name no relay (radius-bo…](https://github.com/earendil-works/pi/commit/a48e3bd9583cabb001cdd41931571033be1d1f7c) | badlogic |
| 2026-12-21 | [feat(pi-roam): every base route under /_pi-roam/ and the old /_p4/ ag…](https://github.com/earendil-works/pi/commit/3f5ab4750def27ff2a2f0a28451a4ade8b925bbf) | badlogic |
| 2026-12-21 | [Merge remote-tracking branch 'origin/main' into mario/pi-roam-rename](https://github.com/earendil-works/pi/commit/0e6a09f177a20f0c43e1b5bd99e411ee503aeaa8) | badlogic |
| 2026-12-21 | [fix(p4): Radius connection and models are both named "Radius", their …](https://github.com/earendil-works/pi/commit/fff9c0621a431511fe4aff4dc1fd6ea6c68904c2) | mitsuhiko |
| 2026-12-21 | [fix(pi-roam): Chinese after a native reviewer: Agent and Context kept…](https://github.com/earendil-works/pi/commit/fe9055713c7321a86f648a035d1ce60fd91f605a) | badlogic |
| 2026-12-21 | [fix(pi-roam): keep folder results visible while the next search runs](https://github.com/earendil-works/pi/commit/d7a19e8a28b67813ca01f02364aa39e4cc3d6bcf) | rwachtler |
| 2026-12-21 | [Merge remote-tracking branch 'origin/main' into mario/pi-roam-rename](https://github.com/earendil-works/pi/commit/11fce44ce9dea1a4fb024782e66ffbaf9d6e3121) | badlogic |
| 2026-12-21 | [fix(p4): show other ways first in Sign in another device without a ho…](https://github.com/earendil-works/pi/commit/76fa27cec5eca0cf3e514d126476c47de3907308) | mitsuhiko |
| 2026-12-21 | [fix(chord): give each stack test its own script so a source map's ent…](https://github.com/earendil-works/pi/commit/24f1cb0387416810282e2f0ba845bf4d1e0d3fed) | davidbrai |
| 2026-12-21 | [feat(pi-roam): the Changes pane opens on uncommitted changes, a switc…](https://github.com/earendil-works/pi/commit/bd6ea5c9b130b7841b03bc9ea4a8b1ab2247d9ba) | mitsuhiko |

[See all commits ↗](https://github.com/earendil-works/pi/commits)

## ⬇️ Get it

```bash
git clone https://github.com/earendil-works/pi.git
```
