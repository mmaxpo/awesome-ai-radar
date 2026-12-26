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
| ⭐ **Stars** | 129.8k |
| 🍴 **Forks** | 16.9k |
| 🐞 **Open issues + PRs** | [345](https://github.com/earendil-works/pi/issues) |
| 💻 **Languages** | TypeScript 93% · Swift 2% · HTML 1% · C# 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2025-08-09 |
| 📦 **Latest release** | [v1.12.0](https://github.com/earendil-works/pi/releases/tag/v1.12.0) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 237.3 MB |

## 📦 Recent releases

### [v1.12.0](https://github.com/earendil-works/pi/releases/tag/v1.12.0)
<sub>2026-12-25 · today</sub>

> **Changed**
> - Changed the Radius MCP install description
> - Changed the Google AI Ultra plan's expired sign-in and sign-in errors to say "Please sign in again" instead of "Run /login to sign in again"
> **Fixed**
> - Fixed a moderate ReDoS in version range parsing by updating `semver` to 7.8.6 ([GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6))
> - Fixed the `bash` tool's timeout message for a shell that had already exited counting the shell's run time from after the setup that follows `spawn()` instead of from when `spawn()` returned, so slow setup made a shell that ran `sleep 0.2` report "exited with code 3 after 0 seconds" ([#11613](https://github.com/earendil-works/pi/issues/11613))

### [v1.11.0](https://github.com/earendil-works/pi/releases/tag/v1.11.0)
<sub>2026-12-21 · 4d ago</sub>

> **New Features**
> - **Decision and image models in `models.json`**: declare them with `"type": "classifier"` or `"type": "image"` on any provider, and adjust built-in ones with `classifierModelOverrides` and `imageModelOverrides`. See [Declare decision and image models](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/models.md#declare-decision-and-image-models) and [Use decision models](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/models.md#use-decision-models).
> - **New models**: Claude Opus 5.6 and Claude Sonnet 5.6 on the `anthropic` provider, and Gemini Helium, now the Google AI Ultra plan's default. See [Google AI Ultra plan](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan).
> - **Radius picks your default model and shows your billing**: without a session or saved model, Pi uses the model Radius recommends for your account; the footer shows `(sub)` or `(payg)` next to the session cost, and Pi warns when Radius switches to pay-as-you-go credits. See [Radius](https://github.com/earendil-works/pi/blob/v1.11.0/packages/coding-agent/docs/providers.md#radius).
> - **`@` file completion inserts plain paths**: selected files and folders go into the prompt without the `@`, and file tools keep a leading `@` and Unicode spaces in paths (`@types/global.d.ts`, `会議　メモ.md`).
> - **Faster long transcripts and long prompts**: streaming frames are spaced by their cost so rendering takes at most about half a core, unchanged components cost no work per frame, and in a 1,000-line prompt Up takes 0.5 ms instead of 365 ms.
> …

### [v1.10.0](https://github.com/earendil-works/pi/releases/tag/v1.10.0)
<sub>2026-12-11 · 14d ago</sub>

> **New Features**
> - **GPT-6.3 Astra**: available on the `openai` and `openai-codex` providers. See [Providers](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/providers.md).
> - **llama.cpp thinking levels from the chat template**: models whose template reports effort levels offer exactly those in `/thinking` (Qwen3.8: `low`, `medium`, `xhigh`), and a level turns thinking on even where the server sets `reasoning = off`. See [Thinking levels](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/llama-cpp.md#thinking-levels).
> - **Faster rendering of long transcripts**: regular mode reuses unchanged rows above the screen, so a frame of a 50,000-line transcript takes about 8 ms instead of 57 ms, and wrapping non-ASCII text such as Cyrillic is about 8 times faster.
> **Breaking Changes**
> - The `codemode` tool's `reachesTools` returns no tools: its scripts wait for tools that are still coming through pending namespaces, so an extension that registers tools late from its `tool_call` handler no longer learns which tools a script names. Declare such tools' namespace with `pi.registerPendingNamespace()` instead
> …

### [v1.9.1](https://github.com/earendil-works/pi/releases/tag/v1.9.1)
<sub>2026-12-10 · 15d ago</sub>

> **New Features**
> - Shipped Radius memberships. Radius extends Pi, starting with Inference. Read more [here](https://earendil.com/posts/radius/).
> **Changed**
> - The system prompt now names the model it is sent to in a `model` section, which follows model switches. Without it, Qwen4 35B A3B skipped reasoning on about half of its agent turns.
> - Radius now defaults to `deepseek-v4.1-flash`; the `balanced` virtual model was retired.
> **Fixed**
> …

### [v1.9.0](https://github.com/earendil-works/pi/releases/tag/v1.9.0)
<sub>2026-12-09 · 16d ago</sub>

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
| 2026-12-26 | [docs(pi-roam): an apply loads the new page code by itself, nobody rel…](https://github.com/earendil-works/pi/commit/32ce1851c8520a089e300bfad3570d29b02f0fe4) | badlogic |
| 2026-12-26 | [feat(pi-roam): a widget fills its pane, without the bar of versions](https://github.com/earendil-works/pi/commit/99807607b652a36197568751315ed14405b5c9d4) | badlogic |
| 2026-12-26 | [feat(pi-roam): a machine's port forwards are people's to see and clos…](https://github.com/earendil-works/pi/commit/09062d6db9f4ba47febe4885626e47c4ee970a6a) | badlogic |
| 2026-12-26 | [feat(pi-roam): Port forward tools hold only the agents' switches; a m…](https://github.com/earendil-works/pi/commit/0899ff70521d902e5a9915ff2dfd1aeaa12b9d1c) | badlogic |
| 2026-12-26 | [feat(pi-roam): a tool whose name its set has, or named by its verb al…](https://github.com/earendil-works/pi/commit/84b488e7f260173b2e6678a556642b27e8ef410c) | badlogic |
| 2026-12-26 | [feat(pi-roam): every tool set is named as one, its make says it makes…](https://github.com/earendil-works/pi/commit/86c399e04aa972c16193549674edd3830a7e25f4) | badlogic |
| 2026-12-26 | [docs(pi-roam): an agent's tools come from a set: the rule, a recipe w…](https://github.com/earendil-works/pi/commit/cf5bf3b9ed2209732cc17a057b8325682a22aa5a) | badlogic |
| 2026-12-26 | [feat(pi-roam): "Agents in here can change this", in every tool set an…](https://github.com/earendil-works/pi/commit/9280f69becdcf8ddf036bb58796d53a034db08fe) | badlogic |
| 2026-12-26 | [feat(pi-roam): where a tool set is missing, its own make, config and …](https://github.com/earendil-works/pi/commit/a0cba069c4dd9dc13e30197b1f27d7d2ebd781b9) | badlogic |
| 2026-12-26 | [feat(pi-roam): the agents' session, project, instructions and MCP ser…](https://github.com/earendil-works/pi/commit/84c2e9fee50dd836ec2c39256fb4fe9bd343d01b) | badlogic |

[See all commits ↗](https://github.com/earendil-works/pi/commits)

## ⬇️ Get it

```bash
git clone https://github.com/earendil-works/pi.git
```
