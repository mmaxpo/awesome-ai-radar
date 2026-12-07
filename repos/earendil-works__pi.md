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
| ⭐ **Stars** | 126.1k |
| 🍴 **Forks** | 16.3k |
| 🐞 **Open issues + PRs** | [333](https://github.com/earendil-works/pi/issues) |
| 💻 **Languages** | TypeScript 92% · HTML 3% · Swift 2% · C# 1% · JavaScript 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2025-08-09 |
| 📦 **Latest release** | [v1.8.0](https://github.com/earendil-works/pi/releases/tag/v1.8.0) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 150.2 MB |

## 📦 Recent releases

### [v1.8.0](https://github.com/earendil-works/pi/releases/tag/v1.8.0)
<sub>2026-12-03 · 4d ago</sub>

> **New Features**
> - **[MCP 2026-07-28](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#protocol-versions):** Pi speaks the stateless MCP revision with servers that reject `initialize`, or with any server when `"protocol": "2026-07-28"` is set.
> - **[mcp.json schema](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#configure-servers):** Add `"$schema": "https://pi.dev/schemas/mcp.schema.json"` to `mcp.json` for editor validation and completion.
> - **[Unloaded llama.cpp models in `/model`](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/llama-cpp.md):** When the router autoloads models, `/model` lists models from the Hugging Face cache and `--models-dir`, not only presets.
> - **[OpenRouter `/images` models](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/codemode.md#generate-images):** Codemode image generation supports OpenRouter image models that are served only on `POST /images`.
> - **[`pi.appendUsage()`](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/extensions.md#piappendusagerecord):** Extensions can record model usage that the session's messages do not carry, such as a subagent's; the footer's cost and session stats count it.
> …

### [v1.7.0](https://github.com/earendil-works/pi/releases/tag/v1.7.0)
<sub>2026-11-27 · 10d ago</sub>

> **New Features**
> - **[Terminal session resume](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/terminal-setup.md#program-resume):** Compatible terminals can reopen the current pi session after a restart with its original profile, tool restrictions, and instructions.
> - **[Image generation in codemode](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/codemode.md#generate-images):** Generate images with Radius, or set the aspect ratio and size when using OpenRouter image models.
> - **GitHub Copilot prompt caching:** Changing the thinking level preserves the prompt cache on supported Claude 5.x and GPT-6 models. Supported Claude 5.x models also keep the cache when tools change, and Copilot Claude models support [cache warming](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/settings.md#model-and-thinking).
> **Breaking Changes**
> - Removed telemetry reporting from pi for new installs and updates (`/api/report-install`), the `enableInstallTelemetry` setting (`SettingsManager.getEnableInstallTelemetry()` / `setEnableInstallTelemetry()`), and `PI_TELEMETRY`
> …

### [v1.6.1](https://github.com/earendil-works/pi/releases/tag/v1.6.1)
<sub>2026-11-25 · 12d ago</sub>

> **New Features**
> - **Decision models in codemode**: GitHub Copilot's `gpt-6-luna-decisions` and Radius decision models can be called from codemode `models.classify()`, and results include the provider's `responseId`. See [Classify](https://github.com/earendil-works/pi/blob/v1.6.1/packages/coding-agent/docs/codemode.md#classify).
> - **One setting per transcript notice**: cache misses, cache warming, compaction costs, and reasoning drops each have their own setting under Notices in `/settings`. See [Model and thinking](https://github.com/earendil-works/pi/blob/v1.6.1/packages/coding-agent/docs/settings.md#model-and-thinking).
> - **Dialog status kind for extensions**: `ctx.ui.select()`, `ctx.ui.confirm()`, and `ctx.ui.input()` accept `blockedKind`, so terminals with program status can show a dialog as a permission request, question, or login. See [Program Status Kind](https://github.com/earendil-works/pi/blob/v1.6.1/packages/coding-agent/docs/extensions.md#program-status-kind).
> **Breaking Changes**
> - Replaced the `showCacheMissNotices` setting with one setting per transcript notice: `notices.cacheMisses`, `notices.cacheWarming`, `notices.compactionCosts`, and `notices.reasoningDrops`, configured under Notices in `/settings`. An existing `showCacheMissNotices` value is migrated to all four. `SettingsManager.getShowCacheMissNotices()` and `setShowCacheMissNotices()` are removed; use `getNotices()` and `setNotice()` instead
> …

### [v1.6.0](https://github.com/earendil-works/pi/releases/tag/v1.6.0)
<sub>2026-11-20 · 17d ago</sub>

> **New Features**
> - **GPT-6.2 Astra and GPT-6.2 Sol**: both models are available on the `openai`, `azure`, and `openai-codex` providers, and GPT-6.2 Sol is now the default model for all three. See [Providers](https://github.com/earendil-works/pi/blob/v1.6.0/packages/coding-agent/docs/providers.md).
> **Breaking Changes**
> - Extension components: `render()` now returns `readonly string[]`, and `Container` returns the same cached array while its children are unchanged. Extensions that modify render output in place, including `super.render()` in a `Container` subclass or an embedded component's output, must copy it first ([#9549](https://github.com/earendil-works/pi/issues/9549))
> **Added**
> - Added GPT-6.2 Astra and GPT-6.2 Sol to the `openai`, `azure`, and `openai-codex` providers. Both reject reasoning effort `none` and `minimal`, so thinking level `off` is unavailable. Azure serves them with a 1.05M context window; Codex serves GPT-6.2 Sol with 500K and GPT-6.2 Astra with 272K
> …

### [v1.5.2](https://github.com/earendil-works/pi/releases/tag/v1.5.2)
<sub>2026-11-10 · 27d ago</sub>

> **New Features**
> - **Fork sessions whose folder is gone**: when a session's original folder was moved or deleted, you can now fork it into the current folder instead of only continuing, so later resumes no longer ask. See [Continue or switch sessions](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/docs/sessions.md#continue-or-switch-sessions).
> **Changed**
> - When a session's working directory no longer exists, for example after the project folder was renamed, interactive mode now offers `Continue`, `Fork`, or `Cancel` instead of only continuing. `Continue` runs the session in the current directory without storing the choice, as before; `Fork` copies it into the current directory as a new session with a new ID, like `--fork`, so the next resume no longer asks. This applies at startup (`--session`, `--resume`), to `/resume`, to `/import`, and to `ctx.switchSession()` from extensions ([#11975](https://github.com/earendil-works/pi/pull/11975) by [@petrroll](https://github.com/petrroll), fixes [#11060](https://github.com/earendil-works/pi/issues/11060))
> **Fixed**
> - Fixed `/import` of a session whose working directory no longer exists leaving a copy in the session directory, and continuing it leaving a second copy with the same ID (`s.jsonl` and `s-1.jsonl`); the failed copy is now removed ([#11975](https://github.com/earendil-works/pi/pull/11975) by [@petrroll](https://github.com/petrroll), fixes [#11060](https://github.com/earendil-works/pi/issues/11060))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [fix(p4): Super Admin's tree level scrolls inside the app on a phone, …](https://github.com/earendil-works/pi/commit/ba1fcafef360976d642c266f287b426cd83726a1) | davidbrai |
| 2026-12-07 | [feat(p4): AGENTS.md files: the files from the session's machine in th…](https://github.com/earendil-works/pi/commit/e063c3e80209daa33dd2ce6e36b04f695e188c21) | davidbrai |
| 2026-12-07 | [fix(p4): pin marked 18.3.0 for linear emphasis parsing](https://github.com/earendil-works/pi/commit/046b6e9d59b940bf6f880ac4db9e660ee128081e) | rwachtler |
| 2026-12-07 | [feat(p4): restore a new Pi from a backup through the onboarding (ERND…](https://github.com/earendil-works/pi/commit/ebfb0d9d1df7cb3f899aaafaf5c12487372abc76) | cristinaponcela |
| 2026-12-07 | [fix(p4): a page test's window holds the emulated viewport, so a wheel…](https://github.com/earendil-works/pi/commit/c429592e32be2d16c589347e9e976a2fb2e9f81c) | badlogic |
| 2026-12-07 | [docs(p4): fix the useOptimistic guidance in page.md](https://github.com/earendil-works/pi/commit/df6717e91c697e2f262b4f0d4c429193270f902b) | rwachtler |
| 2026-12-07 | [feat(ai): enforce supportsTemperature across chat APIs and gateways](https://github.com/earendil-works/pi/commit/1174d0a0469da799fae5ebb24bd175bdb35acb37) | vegarsti |
| 2026-12-07 | [fix(p2): keep composer drafts per conversation, stop late navigations…](https://github.com/earendil-works/pi/commit/e5314829f168fd87bb28b25b074ec9a68f3c331c) | mitsuhiko |
| 2026-12-07 | [feat(evals): lab presentations of directly offered tools in scripts](https://github.com/earendil-works/pi/commit/e7138f14768d8a723159c82db3930944581775f2) | mitsuhiko |
| 2026-12-07 | [feat(codemode): say what offered tools resolve to in scripts, resolve…](https://github.com/earendil-works/pi/commit/3b308631dd1ff8b35e99d9f1d8115a8480c1e7b3) | mitsuhiko |

[See all commits ↗](https://github.com/earendil-works/pi/commits)

## ⬇️ Get it

```bash
git clone https://github.com/earendil-works/pi.git
```
