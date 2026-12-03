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
| 🍴 **Forks** | 731 |
| 🐞 **Open issues + PRs** | [221](https://github.com/BuilderIO/agent-native/issues) |
| 💻 **Languages** | TypeScript 87% · MDX 10% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `agents` `ai` `react` `agent-native` `typescript` `agent-framework` `agentic-ai` `ai-agents` `framework` `generative-ui` `mcp` `open-source` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-03-12 |
| 📦 **Latest release** | [@agent-native/toolkit@0.237.2](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/toolkit%400.237.2) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 656.4 MB |
| 🌐 **Website** | https://www.agent-native.com |

## 📦 Recent releases

### [@agent-native/toolkit@0.237.2](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/toolkit%400.237.2)
<sub>2026-12-02 · today</sub>

> **Patch Changes**
> - c003319: The Builder.io model picker now offers the models the Builder gateway serves: GPT-6.2 Sol and Gemini 4 Hydrogen, Neon, Argon and Carbon. It no longer lists ids the gateway had retired and silently rerouted (Gemini 3.1 Pro ran Gemini 4 Argon, Gemini 3.8 Flash ran Gemini 4 Hydrogen, GPT-6.1 Sol, GPT-6 Sol, GPT-5.6 Terra and GPT-5.1 Codex Mini); saved selections of those ids move to the model the gateway was already running. Bring-your-own-key pickers add GPT-6.2 Sol and GPT-6.2 Astra (OpenAI and OpenRouter), Claude Fable 5.2 (Anthropic and OpenRouter) and Gemini 4 (OpenRouter).
>   Usage cost estimates now use the providers' rates for Gemini 4, GPT-6.2 Sol and Astra, GPT-6.1 Terra, GPT-6 Luna and Claude Fable 5.2, instead of the catch-all rate.
> - Release all public npm packages with a patch version bump.
> - 2452408: Workspace app links now resolve correctly on every deploy shape. The registry `url` is always the app's own address (never a Dispatch page), and one resolver (`@agent-native/core/shared/workspace-links`) builds app, MCP and Dispatch links from it. On a hosted workspace, Settings › Apps › Browse apps and the org switcher open the right page instead of `/dispatch/apps/dispatch/apps`, and org switcher app links open the app directly.
> - Updated dependencies
> …

### [@agent-native/agentkit@0.237.2](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/agentkit%400.237.2)
<sub>2026-12-02 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.

### [@agent-native/scheduling@0.4.8](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/scheduling%400.4.8)
<sub>2026-12-02 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [c003319]
> - Updated dependencies
> - Updated dependencies [2452408]
>   - @agent-native/toolkit@0.237.2

### [@agent-native/creative-context@0.8.84](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/creative-context%400.8.84)
<sub>2026-12-02 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.

### [@agent-native/skills@0.4.19](https://github.com/BuilderIO/agent-native/releases/tag/%40agent-native/skills%400.4.19)
<sub>2026-12-02 · today</sub>

> **Patch Changes**
> - Release all public npm packages with a patch version bump.
> - Updated dependencies [533f6ed]
> - Updated dependencies [c003319]
> - Updated dependencies
> - Updated dependencies [2452408]
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [Connect greyed wiki links when their page arrives (#10236)](https://github.com/BuilderIO/agent-native/commit/6fdcdd10d45a79746314e83e092ef89055557493) | 3mdistal |
| 2026-12-03 | [Decide MCP access for Content's own actions (#10249)](https://github.com/BuilderIO/agent-native/commit/a0d2d2b7fc40ad618803b5057bf4601b525cb4c8) | 3mdistal |
| 2026-12-03 | [Page long Content bodies in get-document for agents, headings first (…](https://github.com/BuilderIO/agent-native/commit/9ed72db69be290131458d3dcfeaca654c33bbf6e) | 3mdistal |
| 2026-12-03 | [Ask Clips users to connect Builder.io when meeting notes can't be wri…](https://github.com/BuilderIO/agent-native/commit/b9fefec444cd3d7727031ecdaf731ff97aed31f3) | 3mdistal |
| 2026-12-03 | [Store list numbers in order when Content accepts a suggestion (#10014)](https://github.com/BuilderIO/agent-native/commit/0aa4842ecb60d3614fb1dbfb7d01576d5e544a94) | 3mdistal |
| 2026-12-03 | [Don't name a row's collection to the agent when the pages above are l…](https://github.com/BuilderIO/agent-native/commit/2e2fa8f5552eed2911af5316e26d8fa4ea14e010) | 3mdistal |
| 2026-12-03 | [Stop Clips marking live meetings failed two minutes into recording (#…](https://github.com/BuilderIO/agent-native/commit/4605798cf421d35ea40cce65ec83681533d55b79) | 3mdistal |
| 2026-12-03 | [Let Content's row patches pause for approval in MCP scripts (#10376)](https://github.com/BuilderIO/agent-native/commit/21d0e4472fd10a28c6be2825d149bacdccb35510) | 3mdistal |
| 2026-12-03 | [Let a Content chat leave out the pages above, your instructions or yo…](https://github.com/BuilderIO/agent-native/commit/97fc66dc26648188842d5760a157e25e21ce647f) | 3mdistal |
| 2026-12-03 | [Let MCP scripts pause for approval of their row changes (#10291)](https://github.com/BuilderIO/agent-native/commit/21437af30fc0dc8bd572eb1e11bd47cab936e575) | 3mdistal |

[See all commits ↗](https://github.com/BuilderIO/agent-native/commits)

## ⬇️ Get it

```bash
git clone https://github.com/BuilderIO/agent-native.git
```
