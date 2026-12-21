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
| 🐞 **Open issues + PRs** | [472](https://github.com/CopilotKit/CopilotKit/issues) |
| 💻 **Languages** | TypeScript 80% · Python 6% · MDX 5% · JavaScript 2% · C# 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `nextjs` `open-source` `react` `reactjs` `ts` `typescript` `agent` `agents` `ai-agent` `ai-assistant` `assistant` `copilot` `copilot-chat` `agent-native` `agentic-ai` `assistant-chat-bots` `generative-ui` `js` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2023-06-19 |
| 📦 **Latest release** | [v1.93.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.1) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 930.7 MB |
| 🌐 **Website** | https://docs.copilotkit.ai |

## 📦 Recent releases

### [v1.93.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.1)
<sub>2026-12-20 · yesterday</sub>

> This release fixes a realtime reconnection bug that caused CopilotKit clients to repeatedly fail reconnecting to the realtime gateway, keeping memory, thread, and agent realtime channels alive through gateway and runtime deploys.
> **Fixes**
> - **Mint a fresh join token before every realtime reconnect** (#8869). The realtime gateway consumes a join token on its first handshake, but `@copilotkit/core` previously reused a fixed token on every reconnect. Phoenix auto-reconnects therefore resent the already-spent token and were refused (`join_token_spent_or_expired`). Sockets whose connection parameters carry a join token now request a fresh token before each reconnect attempt, with jittered backoff so clients that lose the gateway together don't all return at once.
>   This change also makes realtime connections resilient to transient outages:
>   - **Realtime survives deploys.** A failed token refresh no longer counts as a failed connection; it's retried with capped, jittered backoff. Memory and thread channels now give up only after both repeated errors _and_ a sustained outage, so a gateway or runtime deploy no longer ends realtime for good. Give-up errors and logs now name the underlying failure.
>   - **Project memory channel recovers on its own.** The memory project channel now has its own health check. When it goes down while the user channel stays up, `realtimeStatus` reports a new `"degraded"` state and the channel restarts with a fresh token after a backoff; once it rejoins, the status returns to `"connected"`.
> …

### [channels/v0.13.1](https://github.com/CopilotKit/CopilotKit/releases/tag/channels/v0.13.1)
<sub>2026-12-19 · yesterday</sub>

> This release hardens the WhatsApp webhook server against oversized and slow requests, and fixes channel startup in Worker runtimes like Cloudflare Workers. It also includes a security fix—upgrading is recommended.
> **Fixes**
> **WhatsApp webhook hardening**
> The WhatsApp webhook server now enforces strict limits on request bodies and timeouts to protect against resource exhaustion:
> - **Body size limits.** POST bodies larger than `maxBodyBytes` are now rejected with a `413`. A declared `Content-Length` over the limit (including an unsafe or non-integer value) is rejected up front without a `100 Continue`, and chunked bodies are cut off once they exceed the cap. The signature check runs on the raw bytes before UTF-8 decoding.
> - **Higher default limit.** The default `maxBodyBytes` is now 5 MiB (previously there was no limit), above WhatsApp's documented maximum payload, so legitimate deliveries are no longer rejected. The default is referenced via `DEFAULT_MAX_BODY_BYTES`.
> …

### [v1.93.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.0)
<sub>2026-12-16 · 5d ago</sub>

> This release updates the MCP Apps widget sandbox in `@copilotkit/mcp-apps-renderer` ([#8830](https://github.com/CopilotKit/CopilotKit/pull/8830)). We recommend upgrading.
> **Breaking Changes**
> If your widget makes requests, embeds frames, or loads remote assets, update `_meta.ui.csp` on the UI resource your MCP server returns.
> - List the origins your widget contacts through `fetch`, XHR, or WebSocket in `connectDomains`. Include your page's own origin if the widget makes requests to it. Without a list, the browser blocks these connections.
> - List origins for nested iframes in `frameDomains`. Without a list, the browser blocks nested frames.
> - List additional origins for images, styles, fonts, media, and scripts in `resourceDomains`. The page's origin, `data:`, and `blob:` remain available. Inline styles and scripts still work. Scripts can still load from `localhost` on any port.
> …

### [v1.92.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.1)
<sub>2026-12-13 · 8d ago</sub>

> This release improves streaming reliability and run handling in the runtime, adds accessibility and production polish to the A2UI and Inspector surfaces, and fixes several chat input and message-queueing issues in React. It also includes a security fix — upgrading is recommended.
> **Features**
> **Runtime**
> - `/connect` requests now forward `lastSeenEventId` to `AgentRunner.connect`, allowing compatible self-hosted runtimes to resume a stream from the last event a client received. Explicitly empty and omitted cursors are handled distinctly. (#8581)
> - Added `connectReplayRunLimit` to cap how much history a cursorless `/connect` replays. (#8781)
> **Fixes**
> …

### [v1.92.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.0)
<sub>2026-12-09 · 12d ago</sub>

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
| 2026-12-20 | [chore: release monorepo v1.93.1 (#8872)](https://github.com/CopilotKit/CopilotKit/commit/70914719ccbf94ebfda253d2a55eafe865bd58b7) | jpr5 |
| 2026-12-19 | [style: auto-fix formatting](https://github.com/CopilotKit/CopilotKit/commit/ff06c7cde61c3de1fb610bff3265bf1162d74511) | github-actions[bot] |
| 2026-12-19 | [chore: release monorepo v1.93.1](https://github.com/CopilotKit/CopilotKit/commit/6ccb7b1a1cfddaa1f291f052ae3f16ba30231f9d) | jpr5 |
| 2026-12-19 | [chore: release channels v0.13.1 (#8871)](https://github.com/CopilotKit/CopilotKit/commit/3a5312b75770d995cd5ce9d5d0bec2cadc413805) | jpr5 |
| 2026-12-19 | [chore: release channels v0.13.1](https://github.com/CopilotKit/CopilotKit/commit/2f3ff782f1ed93303aafa6ce3609b91a65951ffd) | jpr5 |
| 2026-12-19 | [docs(channels-whatsapp): make webhook limit comments match the code](https://github.com/CopilotKit/CopilotKit/commit/d0352a1fa6e234da9a6988f351f9b045c40880fc) | jpr5 |
| 2026-12-19 | [test(channels-whatsapp): prove the buffer budget is released on abort…](https://github.com/CopilotKit/CopilotKit/commit/ac5c7c610b02c0369246771c6db04ad322632765) | jpr5 |
| 2026-12-19 | [docs(channels-whatsapp): name the health route and fix webhook helper…](https://github.com/CopilotKit/CopilotKit/commit/503463df45631a0de10d5a2508ae9fc493ad1893) | jpr5 |
| 2026-12-19 | [test(channels-whatsapp): assert exactly one stream-failure line and s…](https://github.com/CopilotKit/CopilotKit/commit/0ff06fe0dad476e30e13140fe28bae9c46e03f9a) | jpr5 |
| 2026-12-19 | [fix(channels-whatsapp): cap webhook bytes buffered across requests an…](https://github.com/CopilotKit/CopilotKit/commit/e1d7cc7a65c50f495dea4030f2d55286f452189b) | jpr5 |

[See all commits ↗](https://github.com/CopilotKit/CopilotKit/commits)

## ⬇️ Get it

```bash
git clone https://github.com/CopilotKit/CopilotKit.git
```
