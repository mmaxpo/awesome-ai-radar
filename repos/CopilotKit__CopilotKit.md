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
| 🐞 **Open issues + PRs** | [487](https://github.com/CopilotKit/CopilotKit/issues) |
| 💻 **Languages** | TypeScript 80% · Python 6% · MDX 5% · JavaScript 2% · C# 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `nextjs` `open-source` `react` `reactjs` `ts` `typescript` `agent` `agents` `ai-agent` `ai-assistant` `assistant` `copilot` `copilot-chat` `agent-native` `agentic-ai` `assistant-chat-bots` `generative-ui` `js` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2023-06-19 |
| 📦 **Latest release** | [v1.92.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 929.2 MB |
| 🌐 **Website** | https://docs.copilotkit.ai |

## 📦 Recent releases

### [v1.92.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.0)
<sub>2026-12-09 · yesterday</sub>

> This release includes an important security fix for credentialed CORS handling, along with several reliability and layout fixes across the runtime and React packages. Upgrading is recommended.
> **Breaking Changes**
> **Credentialed CORS now requires an explicit origin (#8493)**
> Previously, configuring `cors: { credentials: true }` without a `cors.origin` caused the runtime to reflect each request's own origin back with `Access-Control-Allow-Credentials: true`. This has been corrected: that configuration now sends **no** CORS headers (for both preflight and actual responses) and logs a one-time warning.
> **Migration:** If you use credentialed CORS, set `cors.origin` to the intended origin (string, array, or function). This was already the documented requirement. An explicit `origin: "*"` is unchanged. An empty or `null` origin counts as unset, so a line such as `origin: process.env.CORS_ORIGIN || ""` with the variable unset also sends no CORS headers now.
> **Fixes**
> …

### [angular/v0.7.0](https://github.com/CopilotKit/CopilotKit/releases/tag/angular/v0.7.0)
<sub>2026-12-07 · 3d ago</sub>

> This release brings native generative UI to Angular, adds support for new MCP Apps display and model-context capabilities, and includes several accessibility and interrupt-handling fixes.
> **Features**
> - **Native generative UI for Angular** (#8105). Angular apps can now let the agent render its own Angular components in the chat or in named places on the page, using the same A2UI v1.0 operations as React. Enable it with `provideGenerativeUI({ ui })` and import `@copilotkit/angular/generative-ui`. Includes all 69 components of the standard catalog. Optional heavy libraries (chart.js, MapLibre, Lucide, highlight.js, KaTeX) load lazily through the `/chart`, `/map`, and `/icons` entries and the chat markdown transport.
> - **MCP Apps fullscreen display mode** (#7760). Widgets can request fullscreen through `ui/request-display-mode`. Fullscreen renders in a native `<dialog>` in the browser's top layer, so it fills the viewport, with an exit button, Escape support, and page scroll locked until fullscreen ends. Widget content stays mounted across mode changes, and the previous inline height is restored on return. Keep widgets inline with `provideMCPApps({ hostContext: { availableDisplayModes: ["inline"] } })`.
> - **MCP Apps model context sharing** (#7811). A widget can report its state (a selection, filters, a cart) with `ui/update-model-context`, and that state rides along with the next runs of the conversation. Off by default; enable it with `provideMCPApps({ modelContext: true })`. Enable it only for trusted MCP servers, since the widget's state is sent to the agent.
> - **Expose every frontend tool to WebMCP** (#8577). A new `defaultWebMCPTools` option on `provideCopilotKit` (default `false`) exposes every eligible frontend tool through WebMCP when enabled. A tool's own `webmcp` value always wins; render-only and human-in-the-loop tools are never exposed. WebMCP registrations now follow the owning injector's lifecycle and are released when it is destroyed.
> …

### [svelte/v0.1.1](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.1)
<sub>2026-12-03 · 6d ago</sub>

> This patch release fixes `@copilotkit/svelte` so it installs and runs correctly from npm, and makes `CopilotChat` share the same agent as the rest of your app.
> **Fixes**
> **`CopilotChat` now runs on the shared agent (#8637)**
> Previously, `CopilotChat` ran on a private per-thread clone of the agent, so a separate `createAgent({ agentId })` elsewhere in your app never saw the chat's conversation. The README's "Reactive agent state" example (reading `isRunning`, calling a custom `send()`) silently tracked a different conversation than the one the chat displayed.
> `CopilotChat` now binds to the shared agent and sets its thread directly, matching React's behavior. A standalone `createAgent({ agentId })` placed next to the chat now reflects the chat's messages and state. When the chat switches threads, the previous run is detached and that thread's messages and state are cleared so stale conversations don't carry over.
> The public `createAgent({ agentId, threadId })` per-thread clone API is unchanged.
> …

### [svelte/v0.1.0](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.0)
<sub>2026-12-03 · 7d ago</sub>

> This is the first release of `@copilotkit/svelte`, a community-maintained Svelte 5 integration for CopilotKit. It brings the same Copilot Runtime and AG-UI streaming model used across CopilotKit's other frontends to Svelte, with an API that follows Svelte 5 conventions.
> **Features**
> **Initial Svelte 5 SDK (#5905)**
> `@copilotkit/svelte` provides a reactive integration for building AI agent experiences in Svelte, including:
> - **Prebuilt chat UI** — inline `CopilotChat`, plus popup and sidebar surfaces that stay mounted while closed to preserve thread state. Includes streaming Markdown with syntax-highlighted code blocks, message controls, and keyboard/dialog accessibility.
> - **Frontend tools and agent context** — `registerFrontendTool` and `connectAgentContext`, with registrations that clean up alongside their components.
> …

### [v1.91.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.91.0)
<sub>2026-12-01 · 9d ago</sub>

> This release adds opt-in WebMCP exposure for frontend tools, brings pagination to thread message reads, and fixes reconnection and metadata-preservation bugs.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [chore(showcase): bump aimock base image to 1.50.3 (#8758)](https://github.com/CopilotKit/CopilotKit/commit/5cf45c249b01e39a3f5345fda45e47a72c2b2757) | contextablemark |
| 2026-12-10 | [chore(showcase): bump aimock base image to 1.50.3](https://github.com/CopilotKit/CopilotKit/commit/d553d8fd08e9ea71c06cf155eb86c837a0918560) | jpr5 |
| 2026-12-10 | [fix(showcase): select Omnara profiles per thread (#8751)](https://github.com/CopilotKit/CopilotKit/commit/2c925ba2ff938d5110890d7fb718eb3a3e137c45) | contextablemark |
| 2026-12-10 | [chore(showcase): register the private Omnara production instance (#8745)](https://github.com/CopilotKit/CopilotKit/commit/20f672604bbe0e15ee0ed4f3fef2e8a137b3778f) | contextablemark |
| 2026-12-10 | [Merge branch 'main' into fix/pni-771-fixture-probe-routing](https://github.com/CopilotKit/CopilotKit/commit/5fc90c4a7928ff20d31cc91f07807e32ab3a677a) | contextablemark |
| 2026-12-10 | [fix(runtime): validate non-Zod tool arguments in BuiltInAgent (#8072)](https://github.com/CopilotKit/CopilotKit/commit/bdba8a61d9beab5629b4eb60b8d928adb4ec18b6) | BenTaylorDev |
| 2026-12-10 | [fix(runtime): drop state-delta ops with prototype pointer segments (#…](https://github.com/CopilotKit/CopilotKit/commit/f5e1a4465f6ffee247488ea398773603d58dcd4e) | BenTaylorDev |
| 2026-12-10 | [fix(react-native): resolve 200 responses that only report readyState …](https://github.com/CopilotKit/CopilotKit/commit/c89d2fb09f203fb93b65a11955c96fbc4697470d) | BenTaylorDev |
| 2026-12-10 | [fix(intelligence-smoke): prove new Learning through its service-token…](https://github.com/CopilotKit/CopilotKit/commit/1a6bb3d51d98cc08c32cf661fd880b18dbae5ae4) | jpr5 |
| 2026-12-10 | [docs(showcase): clarify Omnara fixture probe wiring](https://github.com/CopilotKit/CopilotKit/commit/ec10005cc7c5f567326d4934926f5ac96327f396) | contextablemark |

[See all commits ↗](https://github.com/CopilotKit/CopilotKit/commits)

## ⬇️ Get it

```bash
git clone https://github.com/CopilotKit/CopilotKit.git
```
