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
| ⭐ **Stars** | 128.8k |
| 🍴 **Forks** | 16.7k |
| 🐞 **Open issues + PRs** | [340](https://github.com/earendil-works/pi/issues) |
| 💻 **Languages** | TypeScript 93% · Swift 2% · HTML 2% · C# 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2025-08-09 |
| 📦 **Latest release** | [v1.11.0](https://github.com/earendil-works/pi/releases/tag/v1.11.0) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 223.3 MB |

## 📦 Recent releases

### [v1.11.0](https://github.com/earendil-works/pi/releases/tag/v1.11.0)
<sub>2026-12-21 · yesterday</sub>

> **New Features**
> - **Decision and image models in `models.json`**: declare them with `"type": "classifier"` or `"type": "image"` on any provider, and adjust built-in ones with `classifierModelOverrides` and `imageModelOverrides`. See [Declare decision and image models](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/models.md#declare-decision-and-image-models) and [Use decision models](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/models.md#use-decision-models).
> - **New models**: Claude Opus 5.6 and Claude Sonnet 5.6 on the `anthropic` provider, and Gemini Helium, now the Google AI Ultra plan's default. See [Google AI Ultra plan](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan).
> - **Radius picks your default model and shows your billing**: without a session or saved model, Pi uses the model Radius recommends for your account; the footer shows `(sub)` or `(payg)` next to the session cost, and Pi warns when Radius switches to pay-as-you-go credits. See [Radius](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/providers.md#radius).
> - **`@` file completion inserts plain paths**: selected files and folders go into the prompt without the `@`, and file tools keep a leading `@` and Unicode spaces in paths (`@types/global.d.ts`, `会議　メモ.md`).
> - **Faster long transcripts and long prompts**: streaming frames are spaced by their cost so rendering takes at most about half a core, unchanged components cost no work per frame, and in a 1,000-line prompt Up takes 0.5 ms instead of 365 ms.
> …

### [v1.10.0](https://github.com/earendil-works/pi/releases/tag/v1.10.0)
<sub>2026-12-11 · 11d ago</sub>

> **New Features**
> - **GPT-6.3 Astra**: available on the `openai` and `openai-codex` providers. See [Providers](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/providers.md).
> - **llama.cpp thinking levels from the chat template**: models whose template reports effort levels offer exactly those in `/thinking` (Qwen3.8: `low`, `medium`, `xhigh`), and a level turns thinking on even where the server sets `reasoning = off`. See [Thinking levels](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/llama-cpp.md#thinking-levels).
> - **Faster rendering of long transcripts**: regular mode reuses unchanged rows above the screen, so a frame of a 50,000-line transcript takes about 8 ms instead of 57 ms, and wrapping non-ASCII text such as Cyrillic is about 8 times faster.
> **Breaking Changes**
> - The `codemode` tool's `reachesTools` returns no tools: its scripts wait for tools that are still coming through pending namespaces, so an extension that registers tools late from its `tool_call` handler no longer learns which tools a script names. Declare such tools' namespace with `pi.registerPendingNamespace()` instead
> …

### [v1.9.1](https://github.com/earendil-works/pi/releases/tag/v1.9.1)
<sub>2026-12-10 · 12d ago</sub>

> **New Features**
> - Shipped Radius memberships. Radius extends Pi, starting with Inference. Read more [here](https://earendil.com/posts/radius/).
> **Changed**
> - The system prompt now names the model it is sent to in a `model` section, which follows model switches. Without it, Qwen4 35B A3B skipped reasoning on about half of its agent turns.
> - Radius now defaults to `deepseek-v4.1-flash`; the `balanced` virtual model was retired.
> **Fixed**
> …

### [v1.9.0](https://github.com/earendil-works/pi/releases/tag/v1.9.0)
<sub>2026-12-09 · 13d ago</sub>

> **New Features**
> - **Google AI Ultra plan sign-in**: `/login google-ai-ultra` gives Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite on the plan's monthly allowance. See [Google AI Ultra plan](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan).
> - **Codemode `api()` lookup and a shorter description**: scripts look up namespaces and tools with `api()`, and the tools scripts can call, MCP servers included, are listed in a `codemode` system prompt section. See [Find tools](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/codemode.md#find-tools).
> - **Ranked and labelled models**: `/model` shows labels such as `preset`, `hf cache` and `draft for <preset>`, and lists llama.cpp's loaded models and presets above cache copies and draft models. See [Manage models](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/llama-cpp.md#manage-models) and [custom providers](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/custom-provider.md#supply-and-refresh-models).
> **Added**
> - Added Google AI Ultra plan sign-in: `/login google-ai-ultra` gives Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite on the plan's monthly allowance. See [subscriptions.md](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan) ([#12614](https://github.com/earendil-works/pi/pull/12614))
> …

### [v1.8.0](https://github.com/earendil-works/pi/releases/tag/v1.8.0)
<sub>2026-12-03 · 19d ago</sub>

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
| 2026-12-23 | [fix(roam): keep a late composer from taking terminal input](https://github.com/earendil-works/pi/commit/1442cacab7a4db4ebbcc7d450f5997e5a1c97de4) | badlogic |
| 2026-12-23 | [feat(pi-roam): list Radius and OpenRouter first (#13566)](https://github.com/earendil-works/pi/commit/58bdf0f7f0a31a2866e592a663c3410449fdbebe) | vegarsti |
| 2026-12-23 | [fix(durable): remove the fixed output limit from compaction summary r…](https://github.com/earendil-works/pi/commit/773096070b91e4218e9d767d0af71ea8a3a1b967) | mitsuhiko |
| 2026-12-23 | [feat(pi-roam): support interface sort keys (#13565)](https://github.com/earendil-works/pi/commit/ed849372f7d79ad5393d81ea4602ab71df7eb16d) | vegarsti |
| 2026-12-23 | [fix(pi-roam): invite page stays covered in the Radius shell while it …](https://github.com/earendil-works/pi/commit/88b7f215a47b360b85e628760f05df8e67b23d7b) | mitsuhiko |
| 2026-12-23 | [fix(roam): wait for the API key prompt before aiming at Rename](https://github.com/earendil-works/pi/commit/5bf9cb47137a09f03549c132a344ad44ac80e1c9) | badlogic |
| 2026-12-23 | [fix(roam): leave Chat in place after Back during a file tree link lookup](https://github.com/earendil-works/pi/commit/73adae172b385d438c9ebad879068ab352183cbf) | badlogic |
| 2026-12-23 | [fix: the pre-commit hook checks staged text over 1 MB and formats it …](https://github.com/earendil-works/pi/commit/bd890dc4b77f2e127ea9d2117742578c28848e69) | badlogic |
| 2026-12-23 | [fix(pi-roam): open a file lookup result only on the entry that asked](https://github.com/earendil-works/pi/commit/330294611827226d864de18235816519c0e28a8a) | badlogic |
| 2026-12-23 | [fix(chord): a contract's params make their refusal only when one is r…](https://github.com/earendil-works/pi/commit/47d23946e158de9b983627774f027b2cebd39bb3) | badlogic |

[See all commits ↗](https://github.com/earendil-works/pi/commits)

## ⬇️ Get it

```bash
git clone https://github.com/earendil-works/pi.git
```
