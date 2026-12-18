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
| ⭐ **Stars** | 39.3k |
| 🍴 **Forks** | 4.9k |
| 🐞 **Open issues + PRs** | [464](https://github.com/CopilotKit/CopilotKit/issues) |
| 💻 **Languages** | TypeScript 80% · Python 6% · MDX 5% · JavaScript 2% · C# 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `nextjs` `open-source` `react` `reactjs` `ts` `typescript` `agent` `agents` `ai-agent` `ai-assistant` `assistant` `copilot` `copilot-chat` `agent-native` `agentic-ai` `assistant-chat-bots` `generative-ui` `js` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2023-06-19 |
| 📦 **Latest release** | [v1.93.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 930.2 MB |
| 🌐 **Website** | https://docs.copilotkit.ai |

## 📦 Recent releases

### [v1.93.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.0)
<sub>2026-12-16 · 2d ago</sub>

> This release updates the MCP Apps widget sandbox in `@copilotkit/mcp-apps-renderer` ([#8830](https://github.com/CopilotKit/CopilotKit/pull/8830)). We recommend upgrading.
> **Breaking Changes**
> If your widget makes requests, embeds frames, or loads remote assets, update `_meta.ui.csp` on the UI resource your MCP server returns.
> - List the origins your widget contacts through `fetch`, XHR, or WebSocket in `connectDomains`. Include your page's own origin if the widget makes requests to it. Without a list, the browser blocks these connections.
> - List origins for nested iframes in `frameDomains`. Without a list, the browser blocks nested frames.
> - List additional origins for images, styles, fonts, media, and scripts in `resourceDomains`. The page's origin, `data:`, and `blob:` remain available. Inline styles and scripts still work. Scripts can still load from `localhost` on any port.
> …

### [v1.92.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.1)
<sub>2026-12-13 · 5d ago</sub>

> This release improves streaming reliability and run handling in the runtime, adds accessibility and production polish to the A2UI and Inspector surfaces, and fixes several chat input and message-queueing issues in React. It also includes a security fix — upgrading is recommended.
> **Features**
> **Runtime**
> - `/connect` requests now forward `lastSeenEventId` to `AgentRunner.connect`, allowing compatible self-hosted runtimes to resume a stream from the last event a client received. Explicitly empty and omitted cursors are handled distinctly. (#8581)
> - Added `connectReplayRunLimit` to cap how much history a cursorless `/connect` replays. (#8781)
> **Fixes**
> …

### [v1.92.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.0)
<sub>2026-12-09 · 9d ago</sub>

> This release includes an important security fix for credentialed CORS handling, along with several reliability and layout fixes across the runtime and React packages. Upgrading is recommended.
> **Breaking Changes**
> **Credentialed CORS now requires an explicit origin (#8493)**
> Previously, configuring `cors: { credentials: true }` without a `cors.origin` caused the runtime to reflect each request's own origin back with `Access-Control-Allow-Credentials: true`. This has been corrected: that configuration now sends **no** CORS headers (for both preflight and actual responses) and logs a one-time warning.
> **Migration:** If you use credentialed CORS, set `cors.origin` to the intended origin (string, array, or function). This was already the documented requirement. An explicit `origin: "*"` is unchanged. An empty or `null` origin counts as unset, so a line such as `origin: process.env.CORS_ORIGIN || ""` with the variable unset also sends no CORS headers now.
> **Fixes**
> …

### [angular/v0.7.0](https://github.com/CopilotKit/CopilotKit/releases/tag/angular/v0.7.0)
<sub>2026-12-07 · 10d ago</sub>

> This release brings native generative UI to Angular, adds support for new MCP Apps display and model-context capabilities, and includes several accessibility and interrupt-handling fixes.
> **Features**
> - **Native generative UI for Angular** (#8105). Angular apps can now let the agent render its own Angular components in the chat or in named places on the page, using the same A2UI v1.0 operations as React. Enable it with `provideGenerativeUI({ ui })` and import `@copilotkit/angular/generative-ui`. Includes all 69 components of the standard catalog. Optional heavy libraries (chart.js, MapLibre, Lucide, highlight.js, KaTeX) load lazily through the `/chart`, `/map`, and `/icons` entries and the chat markdown transport.
> - **MCP Apps fullscreen display mode** (#7760). Widgets can request fullscreen through `ui/request-display-mode`. Fullscreen renders in a native `<dialog>` in the browser's top layer, so it fills the viewport, with an exit button, Escape support, and page scroll locked until fullscreen ends. Widget content stays mounted across mode changes, and the previous inline height is restored on return. Keep widgets inline with `provideMCPApps({ hostContext: { availableDisplayModes: ["inline"] } })`.
> - **MCP Apps model context sharing** (#7811). A widget can report its state (a selection, filters, a cart) with `ui/update-model-context`, and that state rides along with the next runs of the conversation. Off by default; enable it with `provideMCPApps({ modelContext: true })`. Enable it only for trusted MCP servers, since the widget's state is sent to the agent.
> - **Expose every frontend tool to WebMCP** (#8577). A new `defaultWebMCPTools` option on `provideCopilotKit` (default `false`) exposes every eligible frontend tool through WebMCP when enabled. A tool's own `webmcp` value always wins; render-only and human-in-the-loop tools are never exposed. WebMCP registrations now follow the owning injector's lifecycle and are released when it is destroyed.
> …

### [svelte/v0.1.1](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.1)
<sub>2026-12-03 · 14d ago</sub>

> This patch release fixes `@copilotkit/svelte` so it installs and runs correctly from npm, and makes `CopilotChat` share the same agent as the rest of your app.
> **Fixes**
> **`CopilotChat` now runs on the shared agent (#8637)**
> Previously, `CopilotChat` ran on a private per-thread clone of the agent, so a separate `createAgent({ agentId })` elsewhere in your app never saw the chat's conversation. The README's "Reactive agent state" example (reading `isRunning`, calling a custom `send()`) silently tracked a different conversation than the one the chat displayed.
> `CopilotChat` now binds to the shared agent and sets its thread directly, matching React's behavior. A standalone `createAgent({ agentId })` placed next to the chat now reflects the chat's messages and state. When the chat switches threads, the previous run is detached and that thread's messages and state are cleared so stale conversations don't carry over.
> The public `createAgent({ agentId, threadId })` per-thread clone API is unchanged.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [feat(examples): link the A2UI Canvas demo from the playground header …](https://github.com/CopilotKit/CopilotKit/commit/5ea7f88319ec496f4f0ba6b80993740d9f938a7d) | samjulien |
| 2026-12-16 | [fix(showcase): verify frontend tools through public theme buttons (#8…](https://github.com/CopilotKit/CopilotKit/commit/bbc3702f284b1fbb1d26274c444071d035e5c49f) | contextablemark |
| 2026-12-16 | [feat(examples): link the A2UI Canvas demo from the playground header](https://github.com/CopilotKit/CopilotKit/commit/6e907a7c64992cc0522bb19d83d75efb6d3da24d) | jerelvelarde |
| 2026-12-16 | [fix(shell-docs): add Flutter to the search nav's surface table (#8836)](https://github.com/CopilotKit/CopilotKit/commit/e5d8fd70e0888e1be444ebc5ad8011945c4f8a1d) | BenTaylorDev |
| 2026-12-16 | [fix(templates): use the published Flutter SDK in the Claude Managed A…](https://github.com/CopilotKit/CopilotKit/commit/4e3e6726c0242c0d35d72641e280e4b12f27dd77) | contextablemark |
| 2026-12-16 | [fix(templates): use the published Flutter SDK in the Claude Managed A…](https://github.com/CopilotKit/CopilotKit/commit/94f9f2d39aa412910774fb1bcf325004dfc66a5a) | contextablemark |
| 2026-12-16 | [fix(shell-docs): add Flutter to the search nav's surface table](https://github.com/CopilotKit/CopilotKit/commit/e1ce74f3810f06621d13578f617e3eb0003a06d3) | contextablemark |
| 2026-12-16 | [docs: add Flutter quick-start guide (#8636)](https://github.com/CopilotKit/CopilotKit/commit/a26d05deef4526a7865a49928232abd194794258) | contextablemark |
| 2026-12-16 | [chore: release monorepo v1.93.0 (#8831)](https://github.com/CopilotKit/CopilotKit/commit/af15bc50fb509d86c96a48b8bf59e7a2f3cb9d61) | contextablemark |
| 2026-12-16 | [docs(release): clarify MCP Apps migration steps for 1.93.0](https://github.com/CopilotKit/CopilotKit/commit/1804217cbf981a0de881d6c59b4f8586f4746d29) | contextablemark |

[See all commits ↗](https://github.com/CopilotKit/CopilotKit/commits)

## ⬇️ Get it

```bash
git clone https://github.com/CopilotKit/CopilotKit.git
```
