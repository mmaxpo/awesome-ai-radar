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
| 🐞 **Open issues + PRs** | [408](https://github.com/CopilotKit/CopilotKit/issues) |
| 💻 **Languages** | TypeScript 80% · Python 6% · MDX 5% · JavaScript 2% · C# 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `nextjs` `open-source` `react` `reactjs` `ts` `typescript` `agent` `agents` `ai-agent` `ai-assistant` `assistant` `copilot` `copilot-chat` `agent-native` `agentic-ai` `assistant-chat-bots` `generative-ui` `js` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2023-06-19 |
| 📦 **Latest release** | [v1.92.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 929.7 MB |
| 🌐 **Website** | https://docs.copilotkit.ai |

## 📦 Recent releases

### [v1.92.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.0)
<sub>2026-12-09 · 2d ago</sub>

> This release includes an important security fix for credentialed CORS handling, along with several reliability and layout fixes across the runtime and React packages. Upgrading is recommended.
> **Breaking Changes**
> **Credentialed CORS now requires an explicit origin (#8493)**
> Previously, configuring `cors: { credentials: true }` without a `cors.origin` caused the runtime to reflect each request's own origin back with `Access-Control-Allow-Credentials: true`. This has been corrected: that configuration now sends **no** CORS headers (for both preflight and actual responses) and logs a one-time warning.
> **Migration:** If you use credentialed CORS, set `cors.origin` to the intended origin (string, array, or function). This was already the documented requirement. An explicit `origin: "*"` is unchanged. An empty or `null` origin counts as unset, so a line such as `origin: process.env.CORS_ORIGIN || ""` with the variable unset also sends no CORS headers now.
> **Fixes**
> …

### [angular/v0.7.0](https://github.com/CopilotKit/CopilotKit/releases/tag/angular/v0.7.0)
<sub>2026-12-07 · 4d ago</sub>

> This release brings native generative UI to Angular, adds support for new MCP Apps display and model-context capabilities, and includes several accessibility and interrupt-handling fixes.
> **Features**
> - **Native generative UI for Angular** (#8105). Angular apps can now let the agent render its own Angular components in the chat or in named places on the page, using the same A2UI v1.0 operations as React. Enable it with `provideGenerativeUI({ ui })` and import `@copilotkit/angular/generative-ui`. Includes all 69 components of the standard catalog. Optional heavy libraries (chart.js, MapLibre, Lucide, highlight.js, KaTeX) load lazily through the `/chart`, `/map`, and `/icons` entries and the chat markdown transport.
> - **MCP Apps fullscreen display mode** (#7760). Widgets can request fullscreen through `ui/request-display-mode`. Fullscreen renders in a native `<dialog>` in the browser's top layer, so it fills the viewport, with an exit button, Escape support, and page scroll locked until fullscreen ends. Widget content stays mounted across mode changes, and the previous inline height is restored on return. Keep widgets inline with `provideMCPApps({ hostContext: { availableDisplayModes: ["inline"] } })`.
> - **MCP Apps model context sharing** (#7811). A widget can report its state (a selection, filters, a cart) with `ui/update-model-context`, and that state rides along with the next runs of the conversation. Off by default; enable it with `provideMCPApps({ modelContext: true })`. Enable it only for trusted MCP servers, since the widget's state is sent to the agent.
> - **Expose every frontend tool to WebMCP** (#8577). A new `defaultWebMCPTools` option on `provideCopilotKit` (default `false`) exposes every eligible frontend tool through WebMCP when enabled. A tool's own `webmcp` value always wins; render-only and human-in-the-loop tools are never exposed. WebMCP registrations now follow the owning injector's lifecycle and are released when it is destroyed.
> …

### [svelte/v0.1.1](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.1)
<sub>2026-12-03 · 8d ago</sub>

> This patch release fixes `@copilotkit/svelte` so it installs and runs correctly from npm, and makes `CopilotChat` share the same agent as the rest of your app.
> **Fixes**
> **`CopilotChat` now runs on the shared agent (#8637)**
> Previously, `CopilotChat` ran on a private per-thread clone of the agent, so a separate `createAgent({ agentId })` elsewhere in your app never saw the chat's conversation. The README's "Reactive agent state" example (reading `isRunning`, calling a custom `send()`) silently tracked a different conversation than the one the chat displayed.
> `CopilotChat` now binds to the shared agent and sets its thread directly, matching React's behavior. A standalone `createAgent({ agentId })` placed next to the chat now reflects the chat's messages and state. When the chat switches threads, the previous run is detached and that thread's messages and state are cleared so stale conversations don't carry over.
> The public `createAgent({ agentId, threadId })` per-thread clone API is unchanged.
> …

### [svelte/v0.1.0](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.0)
<sub>2026-12-03 · 8d ago</sub>

> This is the first release of `@copilotkit/svelte`, a community-maintained Svelte 5 integration for CopilotKit. It brings the same Copilot Runtime and AG-UI streaming model used across CopilotKit's other frontends to Svelte, with an API that follows Svelte 5 conventions.
> **Features**
> **Initial Svelte 5 SDK (#5905)**
> `@copilotkit/svelte` provides a reactive integration for building AI agent experiences in Svelte, including:
> - **Prebuilt chat UI** — inline `CopilotChat`, plus popup and sidebar surfaces that stay mounted while closed to preserve thread state. Includes streaming Markdown with syntax-highlighted code blocks, message controls, and keyboard/dialog accessibility.
> - **Frontend tools and agent context** — `registerFrontendTool` and `connectAgentContext`, with registrations that clean up alongside their components.
> …

### [v1.91.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.91.0)
<sub>2026-12-01 · 10d ago</sub>

> This release adds opt-in WebMCP exposure for frontend tools, brings pagination to thread message reads, and fixes reconnection and metadata-preservation bugs.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [chore(showcase): remove the unused D5 fixture recorder script (#8770)](https://github.com/CopilotKit/CopilotKit/commit/8b7d5588b781353f5de90ce309e572663245cdae) | contextablemark |
| 2026-12-11 | [chore(showcase): remove the unused D5 fixture recorder script](https://github.com/CopilotKit/CopilotKit/commit/815ec74f138b62c90664ebe8b4bd457800a496f2) | contextablemark |
| 2026-12-11 | [ci(showcase): pilot Depot for staging redeploy (#8765)](https://github.com/CopilotKit/CopilotKit/commit/ccc878476c5afc71f0151342aceeded7cf9b49b0) | contextablemark |
| 2026-12-11 | [Merge branch 'main' into contextablemark/showcase-depot-staging-redeploy](https://github.com/CopilotKit/CopilotKit/commit/bfa7da8e4ace3012dc6e8aeec32e6123bff48dec) | contextablemark |
| 2026-12-11 | [fix(a2ui): expose the pressed state of a choice chip (#7744)](https://github.com/CopilotKit/CopilotKit/commit/7e98487702c445edc7109dd3b81bacc5a70bedb7) | BenTaylorDev |
| 2026-12-11 | [fix(runtime-client-gql): close the GraphQL stream after a handled err…](https://github.com/CopilotKit/CopilotKit/commit/761d473ec944173e4c532b3cab290601d0a5e1f2) | BenTaylorDev |
| 2026-12-11 | [Merge branch 'main' into fix/7393-choice-chip-pressed](https://github.com/CopilotKit/CopilotKit/commit/00b242486bba8a50ec8c0212e1b794e3f4c26100) | BenTaylorDev |
| 2026-12-11 | [Merge branch 'main' into fix/7623-graphql-stream-close](https://github.com/CopilotKit/CopilotKit/commit/4e087ce85a4ba52231fa569fcda27c313f181aeb) | BenTaylorDev |
| 2026-12-11 | [feat(shell-docs): show a progress bar during client navigations (#7824)](https://github.com/CopilotKit/CopilotKit/commit/a9318c14a8d1e716ec96601f47f99a22fe7beeb1) | BenTaylorDev |
| 2026-12-11 | [chore(showcase): make Omnara available in Showcase and Dojo (#8766)](https://github.com/CopilotKit/CopilotKit/commit/69e2de2942f7c8d70bc86cc13568e9b487907015) | contextablemark |

[See all commits ↗](https://github.com/CopilotKit/CopilotKit/commits)

## ⬇️ Get it

```bash
git clone https://github.com/CopilotKit/CopilotKit.git
```
