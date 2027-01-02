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
| ⭐ **Stars** | 131.2k |
| 🍴 **Forks** | 17.1k |
| 🐞 **Open issues + PRs** | [335](https://github.com/earendil-works/pi/issues) |
| 💻 **Languages** | TypeScript 93% · Swift 2% · HTML 1% · C# 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2025-08-09 |
| 📦 **Latest release** | [v1.12.0](https://github.com/earendil-works/pi/releases/tag/v1.12.0) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 241.2 MB |

## 📦 Recent releases

### [v1.12.0](https://github.com/earendil-works/pi/releases/tag/v1.12.0)
<sub>2026-12-25 · 7d ago</sub>

> **Changed**
> - Changed the Radius MCP install description
> - Changed the Google AI Ultra plan's expired sign-in and sign-in errors to say "Please sign in again" instead of "Run /login to sign in again"
> **Fixed**
> - Fixed a moderate ReDoS in version range parsing by updating `semver` to 7.8.6 ([GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6))
> - Fixed the `bash` tool's timeout message for a shell that had already exited counting the shell's run time from after the setup that follows `spawn()` instead of from when `spawn()` returned, so slow setup made a shell that ran `sleep 0.2` report "exited with code 3 after 0 seconds" ([#11613](https://github.com/earendil-works/pi/issues/11613))

### [v1.11.0](https://github.com/earendil-works/pi/releases/tag/v1.11.0)
<sub>2026-12-21 · 11d ago</sub>

> **New Features**
> - **Decision and image models in `models.json`**: declare them with `"type": "classifier"` or `"type": "image"` on any provider, and adjust built-in ones with `classifierModelOverrides` and `imageModelOverrides`. See [Declare decision and image models](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/models.md#declare-decision-and-image-models) and [Use decision models](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/models.md#use-decision-models).
> - **New models**: Claude Opus 5.6 and Claude Sonnet 5.6 on the `anthropic` provider, and Gemini Helium, now the Google AI Ultra plan's default. See [Google AI Ultra plan](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan).
> - **Radius picks your default model and shows your billing**: without a session or saved model, Pi uses the model Radius recommends for your account; the footer shows `(sub)` or `(payg)` next to the session cost, and Pi warns when Radius switches to pay-as-you-go credits. See [Radius](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/providers.md#radius).
> - **`@` file completion inserts plain paths**: selected files and folders go into the prompt without the `@`, and file tools keep a leading `@` and Unicode spaces in paths (`@types/global.d.ts`, `会議　メモ.md`).
> - **Faster long transcripts and long prompts**: streaming frames are spaced by their cost so rendering takes at most about half a core, unchanged components cost no work per frame, and in a 1,000-line prompt Up takes 0.5 ms instead of 365 ms.
> …

### [v1.10.0](https://github.com/earendil-works/pi/releases/tag/v1.10.0)
<sub>2026-12-11 · 21d ago</sub>

> **New Features**
> - **GPT-6.3 Astra**: available on the `openai` and `openai-codex` providers. See [Providers](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/providers.md).
> - **llama.cpp thinking levels from the chat template**: models whose template reports effort levels offer exactly those in `/thinking` (Qwen3.8: `low`, `medium`, `xhigh`), and a level turns thinking on even where the server sets `reasoning = off`. See [Thinking levels](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/llama-cpp.md#thinking-levels).
> - **Faster rendering of long transcripts**: regular mode reuses unchanged rows above the screen, so a frame of a 50,000-line transcript takes about 8 ms instead of 57 ms, and wrapping non-ASCII text such as Cyrillic is about 8 times faster.
> **Breaking Changes**
> - The `codemode` tool's `reachesTools` returns no tools: its scripts wait for tools that are still coming through pending namespaces, so an extension that registers tools late from its `tool_call` handler no longer learns which tools a script names. Declare such tools' namespace with `pi.registerPendingNamespace()` instead
> …

### [v1.9.1](https://github.com/earendil-works/pi/releases/tag/v1.9.1)
<sub>2026-12-10 · 22d ago</sub>

> **New Features**
> - Shipped Radius memberships. Radius extends Pi, starting with Inference. Read more [here](https://earendil.com/posts/radius/).
> **Changed**
> - The system prompt now names the model it is sent to in a `model` section, which follows model switches. Without it, Qwen4 35B A3B skipped reasoning on about half of its agent turns.
> - Radius now defaults to `deepseek-v4.1-flash`; the `balanced` virtual model was retired.
> **Fixed**
> …

### [v1.9.0](https://github.com/earendil-works/pi/releases/tag/v1.9.0)
<sub>2026-12-09 · 23d ago</sub>

> **New Features**
> - **Google AI Ultra plan sign-in**: `/login google-ai-ultra` gives Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite on the plan's monthly allowance. See [Google AI Ultra plan](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan).
> - **Codemode `api()` lookup and a shorter description**: scripts look up namespaces and tools with `api()`, and the tools scripts can call, MCP servers included, are listed in a `codemode` system prompt section. See [Find tools](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/codemode.md#find-tools).
> - **Ranked and labelled models**: `/model` shows labels such as `preset`, `hf cache` and `draft for <preset>`, and lists llama.cpp's loaded models and presets above cache copies and draft models. See [Manage models](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/llama-cpp.md#manage-models) and [custom providers](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/custom-provider.md#supply-and-refresh-models).
> **Added**
> - Added Google AI Ultra plan sign-in: `/login google-ai-ultra` gives Gemini 4 Hydrogen, Neon, Carbon and Gemini 3.5 Flash-Lite on the plan's monthly allowance. See [subscriptions.md](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan) ([#12614](https://github.com/earendil-works/pi/pull/12614))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [fix(pi-roam): a key typed in a session no longer has WebKit check the…](https://github.com/earendil-works/pi/commit/fb582c9f461a7b5711aff99d59de29aff4d0be96) | badlogic |
| 2027-01-01 | [fix(pi-roam): in Safari the transcript no longer throws the reader up…](https://github.com/earendil-works/pi/commit/eb65d38f403e192b38d9c95067271debf7d9150a) | badlogic |
| 2027-01-01 | [fix(pi-roam): two :has() rules no longer restyle the whole page](https://github.com/earendil-works/pi/commit/4df9a1d28cd78964be661cc884185f870082bec8) | HazAT |
| 2027-01-01 | [fix(roam): the home screen steps stay beside Safari's Share sheet on …](https://github.com/earendil-works/pi/commit/7f6ff5ec86e8a5df8a989e59a64b4da80963526b) | badlogic |
| 2027-01-01 | [fix(roam): an iPhone's home screen steps stay readable above Safari's…](https://github.com/earendil-works/pi/commit/248ae6fc7e8d60450bca8108e3f821e29de9c0bd) | badlogic |
| 2027-01-01 | [test(pi-roam): the command menu's Share of a kind whose interface dec…](https://github.com/earendil-works/pi/commit/728a344256d56d6b9c5e2751d1d05565d2496d26) | badlogic |
| 2027-01-01 | [fix(pi-roam): opening a document no longer waits for every kind to de…](https://github.com/earendil-works/pi/commit/7bf594b9cb0e578f94dfec1ef7e3070da8135344) | badlogic |
| 2027-01-01 | [feat(pi-roam): a thing or place shown by itself has its menu in the t…](https://github.com/earendil-works/pi/commit/e85ebee6846b1c6726ced33f3fb45cbd1a377f72) | badlogic |
| 2027-01-01 | [feat(pi-roam): the command menu's Copy invite link follows the rule o…](https://github.com/earendil-works/pi/commit/a75d923651a4919ec59123195a2a936cef9ea6e3) | badlogic |
| 2027-01-01 | [feat(pi-roam): the command menu offers Share only to who may share wh…](https://github.com/earendil-works/pi/commit/9ab7576cc002988ca9d1d9f5dfa7c96ebca1a9cb) | badlogic |

[See all commits ↗](https://github.com/earendil-works/pi/commits)

## ⬇️ Get it

```bash
git clone https://github.com/earendil-works/pi.git
```
