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
| 🐞 **Open issues + PRs** | [516](https://github.com/CopilotKit/CopilotKit/issues) |
| 💻 **Languages** | TypeScript 80% · Python 6% · MDX 5% · JavaScript 2% · C# 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `nextjs` `open-source` `react` `reactjs` `ts` `typescript` `agent` `agents` `ai-agent` `ai-assistant` `assistant` `copilot` `copilot-chat` `agent-native` `agentic-ai` `assistant-chat-bots` `generative-ui` `js` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2023-06-19 |
| 📦 **Latest release** | [angular/v0.7.0](https://github.com/CopilotKit/CopilotKit/releases/tag/angular/v0.7.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 921.5 MB |
| 🌐 **Website** | https://docs.copilotkit.ai |

## 📦 Recent releases

### [angular/v0.7.0](https://github.com/CopilotKit/CopilotKit/releases/tag/angular/v0.7.0)
<sub>2026-12-07 · today</sub>

> This release brings native generative UI to Angular, adds support for new MCP Apps display and model-context capabilities, and includes several accessibility and interrupt-handling fixes.
> **Features**
> - **Native generative UI for Angular** (#8105). Angular apps can now let the agent render its own Angular components in the chat or in named places on the page, using the same A2UI v1.0 operations as React. Enable it with `provideGenerativeUI({ ui })` and import `@copilotkit/angular/generative-ui`. Includes all 69 components of the standard catalog. Optional heavy libraries (chart.js, MapLibre, Lucide, highlight.js, KaTeX) load lazily through the `/chart`, `/map`, and `/icons` entries and the chat markdown transport.
> - **MCP Apps fullscreen display mode** (#7760). Widgets can request fullscreen through `ui/request-display-mode`. Fullscreen renders in a native `<dialog>` in the browser's top layer, so it fills the viewport, with an exit button, Escape support, and page scroll locked until fullscreen ends. Widget content stays mounted across mode changes, and the previous inline height is restored on return. Keep widgets inline with `provideMCPApps({ hostContext: { availableDisplayModes: ["inline"] } })`.
> - **MCP Apps model context sharing** (#7811). A widget can report its state (a selection, filters, a cart) with `ui/update-model-context`, and that state rides along with the next runs of the conversation. Off by default; enable it with `provideMCPApps({ modelContext: true })`. Enable it only for trusted MCP servers, since the widget's state is sent to the agent.
> - **Expose every frontend tool to WebMCP** (#8577). A new `defaultWebMCPTools` option on `provideCopilotKit` (default `false`) exposes every eligible frontend tool through WebMCP when enabled. A tool's own `webmcp` value always wins; render-only and human-in-the-loop tools are never exposed. WebMCP registrations now follow the owning injector's lifecycle and are released when it is destroyed.
> …

### [svelte/v0.1.1](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.1)
<sub>2026-12-03 · 3d ago</sub>

> This patch release fixes `@copilotkit/svelte` so it installs and runs correctly from npm, and makes `CopilotChat` share the same agent as the rest of your app.
> **Fixes**
> **`CopilotChat` now runs on the shared agent (#8637)**
> Previously, `CopilotChat` ran on a private per-thread clone of the agent, so a separate `createAgent({ agentId })` elsewhere in your app never saw the chat's conversation. The README's "Reactive agent state" example (reading `isRunning`, calling a custom `send()`) silently tracked a different conversation than the one the chat displayed.
> `CopilotChat` now binds to the shared agent and sets its thread directly, matching React's behavior. A standalone `createAgent({ agentId })` placed next to the chat now reflects the chat's messages and state. When the chat switches threads, the previous run is detached and that thread's messages and state are cleared so stale conversations don't carry over.
> The public `createAgent({ agentId, threadId })` per-thread clone API is unchanged.
> …

### [svelte/v0.1.0](https://github.com/CopilotKit/CopilotKit/releases/tag/svelte/v0.1.0)
<sub>2026-12-03 · 3d ago</sub>

> This is the first release of `@copilotkit/svelte`, a community-maintained Svelte 5 integration for CopilotKit. It brings the same Copilot Runtime and AG-UI streaming model used across CopilotKit's other frontends to Svelte, with an API that follows Svelte 5 conventions.
> **Features**
> **Initial Svelte 5 SDK (#5905)**
> `@copilotkit/svelte` provides a reactive integration for building AI agent experiences in Svelte, including:
> - **Prebuilt chat UI** — inline `CopilotChat`, plus popup and sidebar surfaces that stay mounted while closed to preserve thread state. Includes streaming Markdown with syntax-highlighted code blocks, message controls, and keyboard/dialog accessibility.
> - **Frontend tools and agent context** — `registerFrontendTool` and `connectAgentContext`, with registrations that clean up alongside their components.
> …

### [v1.91.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.91.0)
<sub>2026-12-01 · 6d ago</sub>

> This release adds opt-in WebMCP exposure for frontend tools, brings pagination to thread message reads, and fixes reconnection and metadata-preservation bugs.

### [v1.90.2](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.90.2)
<sub>2026-11-23 · 13d ago</sub>

> This is a maintenance release that keeps all `monorepo` lane packages in sync at version `1.90.2`. There are no functional changes since the previous release.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [feat(examples): add the Cloudflare Agents starter (#8586)](https://github.com/CopilotKit/CopilotKit/commit/80dca05673b75fdbe2bc372c8ba6758e22b97129) | mme |
| 2026-12-07 | [chore: release angular v0.7.0 (#8690)](https://github.com/CopilotKit/CopilotKit/commit/93c8c7286a45c91ceaf20d40b0f91f464be9dd12) | AlemTuzlak |
| 2026-12-07 | [chore: release angular v0.7.0](https://github.com/CopilotKit/CopilotKit/commit/33d2e7949404241c82b6d49c9a8d1acc292ad53f) | AlemTuzlak |
| 2026-12-04 | [fix(deps): bump starlette to 1.10 and httpx2/httpcore2 to 2.14 (#8657)](https://github.com/CopilotKit/CopilotKit/commit/bd8b22b29fddae1132198838da577115eac9cfbc) | dustywusty |
| 2026-12-04 | [fix(deps): bump starlette to 1.10 and httpx2/httpcore2 to 2.14](https://github.com/CopilotKit/CopilotKit/commit/a151584aec0b2cc963aa612697b2900f3f2ffa76) | dustywusty |
| 2026-12-04 | [fix(deps): bump vulnerable Python packages in example lockfiles (#8652)](https://github.com/CopilotKit/CopilotKit/commit/0df3c34d81e4db48a06f4270e0000bd0d04cc4f1) | dustywusty |
| 2026-12-04 | [fix(deps): bump Next.js to 15.5.29 and 16.4.6, dompurify to 3.5, tiny…](https://github.com/CopilotKit/CopilotKit/commit/e1310267508583db86b39aa4627be0eaa85358bb) | dustywusty |
| 2026-12-04 | [fix(ci): use the workspace root uv.lock in starter clean-install](https://github.com/CopilotKit/CopilotKit/commit/3bf6e2ea86fb97584d0360c4164483417c6adca8) | dustywusty |
| 2026-12-04 | [fix(deps): bump vulnerable Python packages in example lockfiles](https://github.com/CopilotKit/CopilotKit/commit/c06b40c5b9bfa93c3a6e5570f7758da224b902bf) | dustywusty |
| 2026-12-04 | [fix(deps): bump dompurify to 3.5 and tinyexec to 1.4](https://github.com/CopilotKit/CopilotKit/commit/b66c0ff87aedcdcaf97586cc2e630d2214c142ff) | dustywusty |

[See all commits ↗](https://github.com/CopilotKit/CopilotKit/commits)

## ⬇️ Get it

```bash
git clone https://github.com/CopilotKit/CopilotKit.git
```
