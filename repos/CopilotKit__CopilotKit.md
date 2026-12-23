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
| ⭐ **Stars** | 39.4k |
| 🍴 **Forks** | 4.9k |
| 🐞 **Open issues + PRs** | [492](https://github.com/CopilotKit/CopilotKit/issues) |
| 💻 **Languages** | TypeScript 80% · Python 6% · MDX 5% · JavaScript 2% · C# 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `nextjs` `open-source` `react` `reactjs` `ts` `typescript` `agent` `agents` `ai-agent` `ai-assistant` `assistant` `copilot` `copilot-chat` `agent-native` `agentic-ai` `assistant-chat-bots` `generative-ui` `js` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2023-06-19 |
| 📦 **Latest release** | [v1.93.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.1) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 931.5 MB |
| 🌐 **Website** | https://docs.copilotkit.ai |

## 📦 Recent releases

### [v1.93.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.1)
<sub>2026-12-20 · 3d ago</sub>

> This release fixes a realtime reconnection bug that caused CopilotKit clients to repeatedly fail reconnecting to the realtime gateway, keeping memory, thread, and agent realtime channels alive through gateway and runtime deploys.
> **Fixes**
> - **Mint a fresh join token before every realtime reconnect** (#8869). The realtime gateway consumes a join token on its first handshake, but `@copilotkit/core` previously reused a fixed token on every reconnect. Phoenix auto-reconnects therefore resent the already-spent token and were refused (`join_token_spent_or_expired`). Sockets whose connection parameters carry a join token now request a fresh token before each reconnect attempt, with jittered backoff so clients that lose the gateway together don't all return at once.
>   This change also makes realtime connections resilient to transient outages:
>   - **Realtime survives deploys.** A failed token refresh no longer counts as a failed connection; it's retried with capped, jittered backoff. Memory and thread channels now give up only after both repeated errors _and_ a sustained outage, so a gateway or runtime deploy no longer ends realtime for good. Give-up errors and logs now name the underlying failure.
>   - **Project memory channel recovers on its own.** The memory project channel now has its own health check. When it goes down while the user channel stays up, `realtimeStatus` reports a new `"degraded"` state and the channel restarts with a fresh token after a backoff; once it rejoins, the status returns to `"connected"`.
> …

### [channels/v0.13.1](https://github.com/CopilotKit/CopilotKit/releases/tag/channels/v0.13.1)
<sub>2026-12-19 · 3d ago</sub>

> This release hardens the WhatsApp webhook server against oversized and slow requests, and fixes channel startup in Worker runtimes like Cloudflare Workers. It also includes a security fix—upgrading is recommended.
> **Fixes**
> **WhatsApp webhook hardening**
> The WhatsApp webhook server now enforces strict limits on request bodies and timeouts to protect against resource exhaustion:
> - **Body size limits.** POST bodies larger than `maxBodyBytes` are now rejected with a `413`. A declared `Content-Length` over the limit (including an unsafe or non-integer value) is rejected up front without a `100 Continue`, and chunked bodies are cut off once they exceed the cap. The signature check runs on the raw bytes before UTF-8 decoding.
> - **Higher default limit.** The default `maxBodyBytes` is now 5 MiB (previously there was no limit), above WhatsApp's documented maximum payload, so legitimate deliveries are no longer rejected. The default is referenced via `DEFAULT_MAX_BODY_BYTES`.
> …

### [v1.93.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.0)
<sub>2026-12-16 · 7d ago</sub>

> This release updates the MCP Apps widget sandbox in `@copilotkit/mcp-apps-renderer` ([#8830](https://github.com/CopilotKit/CopilotKit/pull/8830)). We recommend upgrading.
> **Breaking Changes**
> If your widget makes requests, embeds frames, or loads remote assets, update `_meta.ui.csp` on the UI resource your MCP server returns.
> - List the origins your widget contacts through `fetch`, XHR, or WebSocket in `connectDomains`. Include your page's own origin if the widget makes requests to it. Without a list, the browser blocks these connections.
> - List origins for nested iframes in `frameDomains`. Without a list, the browser blocks nested frames.
> - List additional origins for images, styles, fonts, media, and scripts in `resourceDomains`. The page's origin, `data:`, and `blob:` remain available. Inline styles and scripts still work. Scripts can still load from `localhost` on any port.
> …

### [v1.92.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.1)
<sub>2026-12-13 · 10d ago</sub>

> This release improves streaming reliability and run handling in the runtime, adds accessibility and production polish to the A2UI and Inspector surfaces, and fixes several chat input and message-queueing issues in React. It also includes a security fix — upgrading is recommended.
> **Features**
> **Runtime**
> - `/connect` requests now forward `lastSeenEventId` to `AgentRunner.connect`, allowing compatible self-hosted runtimes to resume a stream from the last event a client received. Explicitly empty and omitted cursors are handled distinctly. (#8581)
> - Added `connectReplayRunLimit` to cap how much history a cursorless `/connect` replays. (#8781)
> **Fixes**
> …

### [v1.92.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.0)
<sub>2026-12-09 · 14d ago</sub>

> This release includes an important security fix for credentialed CORS handling, along with several reliability and layout fixes across the runtime and React packages. Upgrading is recommended.
> **Breaking Changes**
> **Credentialed CORS now requires an explicit origin (#8493)**
> Previously, configuring `cors: { credentials: true }` without a `cors.origin` caused the runtime to reflect each request's own origin back with `Access-Control-Allow-Credentials: true`. This has been corrected: that configuration now sends **no** CORS headers (for both preflight and actual responses) and logs a one-time warning.
> **Migration:** If you use credentialed CORS, set `cors.origin` to the intended origin (string, array, or function). This was already the documented requirement. An explicit `origin: "*"` is unchanged. An empty or `null` origin counts as unset, so a line such as `origin: process.env.CORS_ORIGIN || ""` with the variable unset also sends no CORS headers now.
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [docs(showcase): trust two proxy hops for the aimock client IP (#8908)](https://github.com/CopilotKit/CopilotKit/commit/7809992c8b7f333be6ea85806e44f87721198993) | contextablemark |
| 2026-12-22 | [fix(deps): move starter and example litellm pins to fixed releases (#…](https://github.com/CopilotKit/CopilotKit/commit/b071596232d7cde8d10cf9f3f10c82dc8ca5b039) | jpr5 |
| 2026-12-22 | [fix(deps): move starter and example litellm pins to fixed releases](https://github.com/CopilotKit/CopilotKit/commit/7d8116108163ebb4f01a10246234cfc1a6632b1d) | jpr5 |
| 2026-12-22 | [docs(showcase): trust two proxy hops for the aimock client IP](https://github.com/CopilotKit/CopilotKit/commit/17e78539ec78bfefafded7398b441c67cd66f778) | contextablemark |
| 2026-12-22 | [feat(showcase): add an aimock key for the Showcase help chat (#8893)](https://github.com/CopilotKit/CopilotKit/commit/c874254a52a00ec5d35118c2c1ed477f630e1fee) | contextablemark |
| 2026-12-22 | [Merge branch 'main' into contextablemark/showcase-help-chat-aimock](https://github.com/CopilotKit/CopilotKit/commit/287fead168c2b3fa381469f0e6757240acf49ce5) | contextablemark |
| 2026-12-22 | [fix(showcase): request every Railway instance, not only the first 50 …](https://github.com/CopilotKit/CopilotKit/commit/9fbf9d13a7578483d51630a6e79fffdaa78bcb08) | contextablemark |
| 2026-12-22 | [fix(ci): restore the fork PR notification on a schedule (#8907)](https://github.com/CopilotKit/CopilotKit/commit/4a64f0745842cbd3c5bce44b3da4941c86a3829b) | jpr5 |
| 2026-12-22 | [fix(ci): restore the fork PR notification on a schedule](https://github.com/CopilotKit/CopilotKit/commit/617d4896a514e0bcb01d0982345f503f2c70d678) | jpr5 |
| 2026-12-22 | [fix(deps): bump litellm to 1.112.9 to clear Aikido criticals (#8876)](https://github.com/CopilotKit/CopilotKit/commit/528c9fb7618cfca73eca108b0069eb77982bd819) | jpr5 |

[See all commits ↗](https://github.com/CopilotKit/CopilotKit/commits)

## ⬇️ Get it

```bash
git clone https://github.com/CopilotKit/CopilotKit.git
```
