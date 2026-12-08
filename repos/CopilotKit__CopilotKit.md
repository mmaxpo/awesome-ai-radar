# CopilotKit/CopilotKit

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/CopilotKit/CopilotKit)

> The Frontend Stack for Agents & Generative UI. React, Angular, Mobile, Slack, and more.  Makers of the AG-UI Protocol

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧩 Low-code builders & chat UIs |
| **Project** | — |
| **Why it's worth a look** | Add in-app AI copilots/agents to React apps |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 39.2k |
| 🍴 **Forks** | 4.9k |
| 🐞 **Open issues + PRs** | [521](https://github.com/CopilotKit/CopilotKit/issues) |
| 💻 **Languages** | TypeScript 80% · Python 6% · MDX 5% · JavaScript 2% · C# 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `nextjs` `open-source` `react` `reactjs` `ts` `typescript` `agent` `agents` `ai-agent` `ai-assistant` `assistant` `copilot` `copilot-chat` `agent-native` `agentic-ai` `assistant-chat-bots` `generative-ui` `js` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2023-06-19 |
| 📦 **Latest release** | [angular/v0.7.0](https://github.com/CopilotKit/CopilotKit/releases/tag/angular/v0.7.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 922.8 MB |
| 🌐 **Website** | https://docs.copilotkit.ai |

## 📦 Recent releases

### [angular/v0.7.0](https://github.com/CopilotKit/CopilotKit/releases/tag/angular/v0.7.0)
<sub>2026-12-07 · yesterday</sub>

> This release brings native generative UI to Angular, adds support for new MCP Apps display and model-context capabilities, and includes several accessibility and interrupt-handling fixes.
> **Features**
> - **Native generative UI for Angular** (#8105). Angular apps can now let the agent render its own Angular components in the chat or in named places on the page, using the same A2UI v1.0 operations as React. Enable it with `provideGenerativeUI({ ui })` and import `@copilotkit/angular/generative-ui`. Includes all 69 components of the standard catalog. Optional heavy libraries (chart.js, MapLibre, Lucide, highlight.js, KaTeX) load lazily through the `/chart`, `/map`, and `/icons` entries and the chat markdown transport.
> - **MCP Apps fullscreen display mode** (#7760). Widgets can request fullscreen through `ui/request-display-mode`. Fullscreen renders in a native `<dialog>` in the browser's top layer, so it fills the viewport, with an exit button, Escape support, and page scroll locked until fullscreen ends. Widget content stays mounted across mode changes, and the previous inline height is restored on return. Keep widgets inline with `provideMCPApps({ hostContext: { availableDisplayModes: ["inline"] } })`.
> - **MCP Apps model context sharing** (#7811). A widget can report its state (a selection, filters, a cart) with `ui/update-model-context`, and that state rides along with the next runs of the conversation. Off by default; enable it with `provideMCPApps({ modelContext: true })`. Enable it only for trusted MCP servers, since the widget's state is sent to the agent.
> - **Expose every frontend tool to WebMCP** (#8577). A new `defaultWebMCPTools` option on `provideCopilotKit` (default `false`) exposes every eligible frontend tool through WebMCP when enabled. A tool's own `webmcp` value always wins; render-only and human-in-the-loop tools are never exposed. WebMCP registrations now follow the owning injector's lifecycle and are released when it is destroyed.
> …

### [svelte/v0.1.1](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.1)
<sub>2026-12-03 · 4d ago</sub>

> This patch release fixes `@copilotkit/svelte` so it installs and runs correctly from npm, and makes `CopilotChat` share the same agent as the rest of your app.
> **Fixes**
> **`CopilotChat` now runs on the shared agent (#8637)**
> Previously, `CopilotChat` ran on a private per-thread clone of the agent, so a separate `createAgent({ agentId })` elsewhere in your app never saw the chat's conversation. The README's "Reactive agent state" example (reading `isRunning`, calling a custom `send()`) silently tracked a different conversation than the one the chat displayed.
> `CopilotChat` now binds to the shared agent and sets its thread directly, matching React's behavior. A standalone `createAgent({ agentId })` placed next to the chat now reflects the chat's messages and state. When the chat switches threads, the previous run is detached and that thread's messages and state are cleared so stale conversations don't carry over.
> The public `createAgent({ agentId, threadId })` per-thread clone API is unchanged.
> …

### [svelte/v0.1.0](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.0)
<sub>2026-12-03 · 4d ago</sub>

> This is the first release of `@copilotkit/svelte`, a community-maintained Svelte 5 integration for CopilotKit. It brings the same Copilot Runtime and AG-UI streaming model used across CopilotKit's other frontends to Svelte, with an API that follows Svelte 5 conventions.
> **Features**
> **Initial Svelte 5 SDK (#5905)**
> `@copilotkit/svelte` provides a reactive integration for building AI agent experiences in Svelte, including:
> - **Prebuilt chat UI** — inline `CopilotChat`, plus popup and sidebar surfaces that stay mounted while closed to preserve thread state. Includes streaming Markdown with syntax-highlighted code blocks, message controls, and keyboard/dialog accessibility.
> - **Frontend tools and agent context** — `registerFrontendTool` and `connectAgentContext`, with registrations that clean up alongside their components.
> …

### [v1.91.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.91.0)
<sub>2026-12-01 · 7d ago</sub>

> This release adds opt-in WebMCP exposure for frontend tools, brings pagination to thread message reads, and fixes reconnection and metadata-preservation bugs.

### [v1.90.2](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.90.2)
<sub>2026-11-23 · 14d ago</sub>

> This is a maintenance release that keeps all `monorepo` lane packages in sync at version `1.90.2`. There are no functional changes since the previous release.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [docs(shell-docs): add ADK JS as a docs-only framework (#8647)](https://github.com/CopilotKit/CopilotKit/commit/9c5a90ade9205eb02f0b2e7a6ad2b7682aa7787f) | mme |
| 2026-12-08 | [docs(shell-docs): address ADK JS review feedback](https://github.com/CopilotKit/CopilotKit/commit/94c622b7167d9486c68103922930deca663161bc) | mme |
| 2026-12-08 | [fix(react-core): keep unmeasured chat rows' estimates when a message …](https://github.com/CopilotKit/CopilotKit/commit/75d5105e6ce9b35cc608157431d93d13aef6c77a) | tylerslaton |
| 2026-12-08 | [docs(shell-docs): simplify the WebMCP page around the one-line setup …](https://github.com/CopilotKit/CopilotKit/commit/50d5c6e419dbe3b8769775bd5ad8e8b6443b1e04) | tylerslaton |
| 2026-12-07 | [fix(react-core): keep the last mean row height when a width change fi…](https://github.com/CopilotKit/CopilotKit/commit/c5435c239b4cc32cc9643517e630d71670ed4236) | tylerslaton |
| 2026-12-07 | [fix(runtime): continue id-less chunks in afterRequestMiddleware messa…](https://github.com/CopilotKit/CopilotKit/commit/3e521eaa3f75f27e17ab09dc91b4da0f1a960293) | BenTaylorDev |
| 2026-12-07 | [fix(examples): align cloudflare-agents next version with parity manif…](https://github.com/CopilotKit/CopilotKit/commit/f4cd5d3cb6c940181237386aab3879533c4fb2ff) | jpr5 |
| 2026-12-07 | [fix(runtime)!: require an explicit origin for credentialed CORS (#8493)](https://github.com/CopilotKit/CopilotKit/commit/7da8332d70c2d6d3f8483f3627c817c9378a6b6a) | BenTaylorDev |
| 2026-12-07 | [fix(showcase): restore Agno startup and cover it in CI (#8658)](https://github.com/CopilotKit/CopilotKit/commit/25edc9f3049498e670c50da1993bc941f68789f4) | contextablemark |
| 2026-12-07 | [fix(examples): align cloudflare-agents next version with parity manifest](https://github.com/CopilotKit/CopilotKit/commit/c0e624bf15a34c6e6fe7c64e3dc4f2f1a4913add) | jpr5 |

[See all commits ↗](https://github.com/CopilotKit/CopilotKit/commits)

## ⬇️ Get it

```bash
git clone https://github.com/CopilotKit/CopilotKit.git
```
