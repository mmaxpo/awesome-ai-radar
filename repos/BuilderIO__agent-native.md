# BuilderIO/agent-native

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/BuilderIO/agent-native)

> A framework for building agentic apps

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧩 Low-code builders & chat UIs |
| **Project** | — |
| **Why it's worth a look** | Apps that mix agent chat with traditional UI |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 7.8k |
| 🍴 **Forks** | 732 |
| 🐞 **Open issues + PRs** | [224](https://github.com/BuilderIO/agent-native/issues) |
| 💻 **Languages** | TypeScript 87% · MDX 10% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `react` `agent-native` `typescript` `agent-framework` `agentic-ai` `ai-agents` `framework` `generative-ui` `mcp` `open-source` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-03-12 |
| 📦 **Latest release** | [@agent-native/toolkit@0.237.2](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/toolkit%400.237.2) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 661.6 MB |
| 🌐 **Website** | https://www.agent-native.com |

## 📦 Recent releases

### [v0.1.150-nightly.483](https://github.com/BuilderIO/agent-native/releases/tag/v0.1.150-nightly.483) — Agent-Native Nightly v0.1.150-nightly.483 _(pre-release)_
<sub>2026-12-04 · today</sub>

> Auto-updating Nightly build of the Agent-Native desktop app.

### [v0.1.150-nightly.482](https://github.com/BuilderIO/agent-native/releases/tag/v0.1.150-nightly.482) — Agent-Native Nightly v0.1.150-nightly.482 _(pre-release)_
<sub>2026-12-04 · today</sub>

> Auto-updating Nightly build of the Agent-Native desktop app.

### [clips-nightly-v0.1.552-0](https://github.com/BuilderIO/agent-native/releases/tag/clips-nightly-v0.1.552-0) — Clips Nightly v0.1.552-0 _(pre-release)_
<sub>2026-12-04 · today</sub>

> Auto-updating nightly build of the Clips menu-bar app.
> The in-app updater fetches its manifest from the `clips-nightly-latest`
> release — this versioned release is the immutable source of the
> signed bundles it downloads.

### [v0.1.150-nightly.481](https://github.com/BuilderIO/agent-native/releases/tag/v0.1.150-nightly.481) — Agent-Native Nightly v0.1.150-nightly.481 _(pre-release)_
<sub>2026-12-03 · today</sub>

> Auto-updating Nightly build of the Agent-Native desktop app.

### [@agent-native/toolkit@0.237.2](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/toolkit%400.237.2)
<sub>2026-12-02 · yesterday</sub>

> **Patch Changes**
> - c003319: The Builder.io model picker now offers the models the Builder gateway serves: GPT-6.2 Sol and Gemini 4 Hydrogen, Neon, Argon and Carbon. It no longer lists ids the gateway had retired and silently rerouted (Gemini 3.1 Pro ran Gemini 4 Argon, Gemini 3.8 Flash ran Gemini 4 Hydrogen, GPT-6.1 Sol, GPT-6 Sol, GPT-5.6 Terra and GPT-5.1 Codex Mini); saved selections of those ids move to the model the gateway was already running. Bring-your-own-key pickers add GPT-6.2 Sol and GPT-6.2 Astra (OpenAI and OpenRouter), Claude Fable 5.2 (Anthropic and OpenRouter) and Gemini 4 (OpenRouter).
>   Usage cost estimates now use the providers' rates for Gemini 4, GPT-6.2 Sol and Astra, GPT-6.1 Terra, GPT-6 Luna and Claude Fable 5.2, instead of the catch-all rate.
> - Release all public npm packages with a patch version bump.
> - 2452408: Workspace app links now resolve correctly on every deploy shape. The registry `url` is always the app's own address (never a Dispatch page), and one resolver (`@agent-native/core/shared/workspace-links`) builds app, MCP and Dispatch links from it. On a hosted workspace, Settings › Apps › Browse apps and the org switcher open the right page instead of `/dispatch/apps/dispatch/apps`, and org switcher app links open the app directly.
> - Updated dependencies
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [Keep cold imports out of the A2A dispatch timeout test (#10434)](https://github.com/BuilderIO/agent-native/commit/eea6b86f6b4410e5038da860a479991ebe5c9925) | steve8708 |
| 2026-12-04 | [Show one piece of an app in the chat, and keep new reads from opening…](https://github.com/BuilderIO/agent-native/commit/a657409272ca8ec721dc05e6e872e91b373ff2df) | 3mdistal |
| 2026-12-04 | [Let a Content collection nest rows as sub-items, behind a Lab (#10420)](https://github.com/BuilderIO/agent-native/commit/ac31592f18fe86909f0340411514b41202c55adc) | 3mdistal |
| 2026-12-04 | [Stop Suggesting mode keeping a stray empty line after another tab typ…](https://github.com/BuilderIO/agent-native/commit/f248dca53082ff4927e645e211b30834a598e9e6) | 3mdistal |
| 2026-12-04 | [Keep an unconfirmed Content comment through a reload (#10413)](https://github.com/BuilderIO/agent-native/commit/d5d9f0669b2f0e44cd0516c11d788be28299dee9) | 3mdistal |
| 2026-12-04 | [Keep Content's working copies on the device that opened them (#10375)](https://github.com/BuilderIO/agent-native/commit/9f319d3fdcb502506433bb8588dc42c3a6ebd060) | 3mdistal |
| 2026-12-04 | [Load the hero ocean renderer before its spec runs (#10429)](https://github.com/BuilderIO/agent-native/commit/170f1bc7effac5c38266fe42a2f59c5fc08327cd) | steve8708 |
| 2026-12-04 | [Let Desktop's built-in agent reach its computer bridge and app MCP se…](https://github.com/BuilderIO/agent-native/commit/2f92d737b3eabe0ba7be8c970b988cc79636936b) | 3mdistal |
| 2026-12-04 | [Build a Content table row's cell popovers only once the row nears vie…](https://github.com/BuilderIO/agent-native/commit/a20668214ca25f9ef1bd32628d94eba985753808) | 3mdistal |
| 2026-12-04 | [Let a Content person filter's Me show each reader their own rows (#10…](https://github.com/BuilderIO/agent-native/commit/f4ee2b0f3b6bbff2720fff32fe77545be292a6d4) | 3mdistal |

[See all commits ↗](https://github.com/BuilderIO/agent-native/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BuilderIO/agent-native.git
```
