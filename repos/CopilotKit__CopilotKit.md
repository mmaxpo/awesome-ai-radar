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
| 🐞 **Open issues + PRs** | [502](https://github.com/CopilotKit/CopilotKit/issues) |
| 💻 **Languages** | TypeScript 80% · Python 6% · MDX 5% · JavaScript 2% · C# 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `nextjs` `open-source` `react` `reactjs` `ts` `typescript` `agent` `agents` `ai-agent` `ai-assistant` `assistant` `copilot` `copilot-chat` `agent-native` `agentic-ai` `assistant-chat-bots` `generative-ui` `js` |
| 🕒 **Last activity** | 2026-12-23 (yesterday) |
| 📅 **Created** | 2023-06-19 |
| 📦 **Latest release** | [v1.93.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.1) — 2026-12-20 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 931.8 MB |
| 🌐 **Website** | https://docs.copilotkit.ai |

## 📦 Recent releases

### [v1.93.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.1)
<sub>2026-12-20 · 5d ago</sub>

> This release fixes a realtime reconnection bug that caused CopilotKit clients to repeatedly fail reconnecting to the realtime gateway, keeping memory, thread, and agent realtime channels alive through gateway and runtime deploys.
> **Fixes**
> - **Mint a fresh join token before every realtime reconnect** (#8869). The realtime gateway consumes a join token on its first handshake, but `@copilotkit/core` previously reused a fixed token on every reconnect. Phoenix auto-reconnects therefore resent the already-spent token and were refused (`join_token_spent_or_expired`). Sockets whose connection parameters carry a join token now request a fresh token before each reconnect attempt, with jittered backoff so clients that lose the gateway together don't all return at once.
>   This change also makes realtime connections resilient to transient outages:
>   - **Realtime survives deploys.** A failed token refresh no longer counts as a failed connection; it's retried with capped, jittered backoff. Memory and thread channels now give up only after both repeated errors _and_ a sustained outage, so a gateway or runtime deploy no longer ends realtime for good. Give-up errors and logs now name the underlying failure.
>   - **Project memory channel recovers on its own.** The memory project channel now has its own health check. When it goes down while the user channel stays up, `realtimeStatus` reports a new `"degraded"` state and the channel restarts with a fresh token after a backoff; once it rejoins, the status returns to `"connected"`.
> …

### [channels/v0.13.1](https://github.com/CopilotKit/CopilotKit/releases/tag/channels/v0.13.1)
<sub>2026-12-19 · 5d ago</sub>

> This release hardens the WhatsApp webhook server against oversized and slow requests, and fixes channel startup in Worker runtimes like Cloudflare Workers. It also includes a security fix—upgrading is recommended.
> **Fixes**
> **WhatsApp webhook hardening**
> The WhatsApp webhook server now enforces strict limits on request bodies and timeouts to protect against resource exhaustion:
> - **Body size limits.** POST bodies larger than `maxBodyBytes` are now rejected with a `413`. A declared `Content-Length` over the limit (including an unsafe or non-integer value) is rejected up front without a `100 Continue`, and chunked bodies are cut off once they exceed the cap. The signature check runs on the raw bytes before UTF-8 decoding.
> - **Higher default limit.** The default `maxBodyBytes` is now 5 MiB (previously there was no limit), above WhatsApp's documented maximum payload, so legitimate deliveries are no longer rejected. The default is referenced via `DEFAULT_MAX_BODY_BYTES`.
> …

### [v1.93.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.0)
<sub>2026-12-16 · 9d ago</sub>

> This release updates the MCP Apps widget sandbox in `@copilotkit/mcp-apps-renderer` ([#8830](https://github.com/CopilotKit/CopilotKit/pull/8830)). We recommend upgrading.
> **Breaking Changes**
> If your widget makes requests, embeds frames, or loads remote assets, update `_meta.ui.csp` on the UI resource your MCP server returns.
> - List the origins your widget contacts through `fetch`, XHR, or WebSocket in `connectDomains`. Include your page's own origin if the widget makes requests to it. Without a list, the browser blocks these connections.
> - List origins for nested iframes in `frameDomains`. Without a list, the browser blocks nested frames.
> - List additional origins for images, styles, fonts, media, and scripts in `resourceDomains`. The page's origin, `data:`, and `blob:` remain available. Inline styles and scripts still work. Scripts can still load from `localhost` on any port.
> …

### [v1.92.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.1)
<sub>2026-12-13 · 12d ago</sub>

> This release improves streaming reliability and run handling in the runtime, adds accessibility and production polish to the A2UI and Inspector surfaces, and fixes several chat input and message-queueing issues in React. It also includes a security fix — upgrading is recommended.
> **Features**
> **Runtime**
> - `/connect` requests now forward `lastSeenEventId` to `AgentRunner.connect`, allowing compatible self-hosted runtimes to resume a stream from the last event a client received. Explicitly empty and omitted cursors are handled distinctly. (#8581)
> - Added `connectReplayRunLimit` to cap how much history a cursorless `/connect` replays. (#8781)
> **Fixes**
> …

### [v1.92.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.0)
<sub>2026-12-09 · 16d ago</sub>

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
| 2026-12-23 | [fix(runtime): keep runner messages below Intelligence's size limit (#…](https://github.com/CopilotKit/CopilotKit/commit/371568556658d7884da0f4cb124585129ee37a92) | jpr5 |
| 2026-12-23 | [fix(runtime): keep the user's message when a start's state has no JSON](https://github.com/CopilotKit/CopilotKit/commit/ac6759cd0945e48331814d58e818670a1b38a271) | AlemTuzlak |
| 2026-12-23 | [test(runtime): keep the runner's test servers on 127.0.0.1](https://github.com/CopilotKit/CopilotKit/commit/027a5ca46df91c6c12490150b055d98d12b0cdc7) | AlemTuzlak |
| 2026-12-23 | [fix(runtime): give a run whose start has no JSON a start and an error](https://github.com/CopilotKit/CopilotKit/commit/8da23d0933274289f03bc5a42f1b16f8a383051d) | AlemTuzlak |
| 2026-12-23 | [fix(runtime): keep the event id when metadata has its own toJSON](https://github.com/CopilotKit/CopilotKit/commit/95013df17fb7e5d663dbfa82dca2815c6c5d9049) | AlemTuzlak |
| 2026-12-23 | [fix(runtime): end a run on an event without JSON in production too](https://github.com/CopilotKit/CopilotKit/commit/0af3724936a30d90f7ec3816b089945d50e7648d) | AlemTuzlak |
| 2026-12-23 | [fix(runtime): give a run an ending when an event has no JSON](https://github.com/CopilotKit/CopilotKit/commit/219630ccc5edf9e8cf2291a62c5ea13c01ce0faf) | jpr5 |
| 2026-12-23 | [fix(runtime): send an event over 8 MiB again when its answer is lost](https://github.com/CopilotKit/CopilotKit/commit/7fe706739c181bac8bb0d1635c2d8e855485995c) | jpr5 |
| 2026-12-23 | [fix(runtime): keep a run going when its start is too big to store](https://github.com/CopilotKit/CopilotKit/commit/8b03aef485343273cd87e89c5d7fe7fa89e99bea) | AlemTuzlak |
| 2026-12-23 | [fix(runtime): name a too big event also when Intelligence stalled](https://github.com/CopilotKit/CopilotKit/commit/2d37fb13835914740b175dc37066aceb1cff75b7) | AlemTuzlak |

[See all commits ↗](https://github.com/CopilotKit/CopilotKit/commits)

## ⬇️ Get it

```bash
git clone https://github.com/CopilotKit/CopilotKit.git
```
