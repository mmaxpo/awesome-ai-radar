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
| 🐞 **Open issues + PRs** | [519](https://github.com/CopilotKit/CopilotKit/issues) |
| 💻 **Languages** | TypeScript 80% · Python 6% · MDX 5% · JavaScript 2% · C# 2% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `llm` `nextjs` `open-source` `react` `reactjs` `ts` `typescript` `agent` `agents` `ai-agent` `ai-assistant` `assistant` `copilot` `copilot-chat` `agent-native` `agentic-ai` `assistant-chat-bots` `generative-ui` `js` |
| 🕒 **Last activity** | 2026-12-26 (yesterday) |
| 📅 **Created** | 2023-06-19 |
| 📦 **Latest release** | [v1.93.2](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.2) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 932.3 MB |
| 🌐 **Website** | https://docs.copilotkit.ai |

## 📦 Recent releases

### [v1.93.2](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.2)
<sub>2026-12-26 · 2d ago</sub>

> **Fixes**
> - runtime: checking a frontend tool's arguments now has a fixed upper limit on work. The server no longer checks some JSON Schema keywords (for example pattern, format, uniqueItems, if); check them in your handler if you rely on them. (#8935)
> - runtime: runner messages are now kept below Platform's size limit, so runs with large events no longer lose events. An event too big to store ends the run with a `RUN_ERROR` (`RUNNER_EVENT_TOO_LARGE`), and `@copilotkit/runtime/v2` exports `RunnerEventTooLargeError`. (#8906)
> - shared: tool schemas with many nested references no longer lose fields after them. (#8935)

### [v1.93.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.1)
<sub>2026-12-20 · 8d ago</sub>

> This release fixes a realtime reconnection bug that caused CopilotKit clients to repeatedly fail reconnecting to the realtime gateway, keeping memory, thread, and agent realtime channels alive through gateway and runtime deploys.
> **Fixes**
> - **Mint a fresh join token before every realtime reconnect** (#8869). The realtime gateway consumes a join token on its first handshake, but `@copilotkit/core` previously reused a fixed token on every reconnect. Phoenix auto-reconnects therefore resent the already-spent token and were refused (`join_token_spent_or_expired`). Sockets whose connection parameters carry a join token now request a fresh token before each reconnect attempt, with jittered backoff so clients that lose the gateway together don't all return at once.
>   This change also makes realtime connections resilient to transient outages:
>   - **Realtime survives deploys.** A failed token refresh no longer counts as a failed connection; it's retried with capped, jittered backoff. Memory and thread channels now give up only after both repeated errors _and_ a sustained outage, so a gateway or runtime deploy no longer ends realtime for good. Give-up errors and logs now name the underlying failure.
>   - **Project memory channel recovers on its own.** The memory project channel now has its own health check. When it goes down while the user channel stays up, `realtimeStatus` reports a new `"degraded"` state and the channel restarts with a fresh token after a backoff; once it rejoins, the status returns to `"connected"`.
> …

### [channels/v0.13.1](https://github.com/CopilotKit/CopilotKit/releases/tag/channels/v0.13.1)
<sub>2026-12-19 · 8d ago</sub>

> This release hardens the WhatsApp webhook server against oversized and slow requests, and fixes channel startup in Worker runtimes like Cloudflare Workers. It also includes a security fix—upgrading is recommended.
> **Fixes**
> **WhatsApp webhook hardening**
> The WhatsApp webhook server now enforces strict limits on request bodies and timeouts to protect against resource exhaustion:
> - **Body size limits.** POST bodies larger than `maxBodyBytes` are now rejected with a `413`. A declared `Content-Length` over the limit (including an unsafe or non-integer value) is rejected up front without a `100 Continue`, and chunked bodies are cut off once they exceed the cap. The signature check runs on the raw bytes before UTF-8 decoding.
> - **Higher default limit.** The default `maxBodyBytes` is now 5 MiB (previously there was no limit), above WhatsApp's documented maximum payload, so legitimate deliveries are no longer rejected. The default is referenced via `DEFAULT_MAX_BODY_BYTES`.
> …

### [v1.93.0](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.93.0)
<sub>2026-12-16 · 12d ago</sub>

> This release updates the MCP Apps widget sandbox in `@copilotkit/mcp-apps-renderer` ([#8830](https://github.com/CopilotKit/CopilotKit/pull/8830)). We recommend upgrading.
> **Breaking Changes**
> If your widget makes requests, embeds frames, or loads remote assets, update `_meta.ui.csp` on the UI resource your MCP server returns.
> - List the origins your widget contacts through `fetch`, XHR, or WebSocket in `connectDomains`. Include your page's own origin if the widget makes requests to it. Without a list, the browser blocks these connections.
> - List origins for nested iframes in `frameDomains`. Without a list, the browser blocks nested frames.
> - List additional origins for images, styles, fonts, media, and scripts in `resourceDomains`. The page's origin, `data:`, and `blob:` remain available. Inline styles and scripts still work. Scripts can still load from `localhost` on any port.
> …

### [v1.92.1](https://github.com/CopilotKit/CopilotKit/releases/tag/v1.92.1)
<sub>2026-12-13 · 15d ago</sub>

> This release improves streaming reliability and run handling in the runtime, adds accessibility and production polish to the A2UI and Inspector surfaces, and fixes several chat input and message-queueing issues in React. It also includes a security fix — upgrading is recommended.
> **Features**
> **Runtime**
> - `/connect` requests now forward `lastSeenEventId` to `AgentRunner.connect`, allowing compatible self-hosted runtimes to resume a stream from the last event a client received. Explicitly empty and omitted cursors are handled distinctly. (#8581)
> - Added `connectReplayRunLimit` to cap how much history a cursorless `/connect` replays. (#8781)
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [chore(showcase): remove the Intelligence test runner (#8894)](https://github.com/CopilotKit/CopilotKit/commit/922acb9a4d4d6708f43b92ede3b5a38c340d8671) | contextablemark |
| 2026-12-26 | [docs: point the A2A quickstart to the maintained starter (#8938)](https://github.com/CopilotKit/CopilotKit/commit/0f3af5357c8053ea93aca8e63bf6020d715aece5) | jpr5 |
| 2026-12-26 | [docs: point the A2A quickstart to the maintained starter](https://github.com/CopilotKit/CopilotKit/commit/5b821033873f75545ec956b1ac66e7d0c6626718) | jpr5 |
| 2026-12-26 | [fix(examples): keep the a2a examples on loopback by default (#8934)](https://github.com/CopilotKit/CopilotKit/commit/bb993a0a37d0695c9a1c82de0fcf6cb2abcc239e) | jpr5 |
| 2026-12-26 | [chore: release monorepo v1.93.2 (#8936)](https://github.com/CopilotKit/CopilotKit/commit/843a08a769082aa96990d510513c8456dd4f6001) | jpr5 |
| 2026-12-26 | [chore: edit v1.93.2 release notes](https://github.com/CopilotKit/CopilotKit/commit/50adf6dc6b1d3a4b71c70082754dd31b2f828f21) | jpr5 |
| 2026-12-26 | [chore: release monorepo v1.93.2](https://github.com/CopilotKit/CopilotKit/commit/afb90246ff9c58583b8ce6b7e12a4c244369b21d) | jpr5 |
| 2026-12-26 | [fix(runtime): bound the work of checking client tool arguments (#8935)](https://github.com/CopilotKit/CopilotKit/commit/cb9f6c81c4cc94f363455cc31121f327cd65e652) | jpr5 |
| 2026-12-26 | [fix(shared): expand more nested references in tool schemas](https://github.com/CopilotKit/CopilotKit/commit/de69f2a840e779ec161e01fa5d20bd62c8dd9cc9) | jpr5 |
| 2026-12-26 | [fix(runtime): bound the work of checking client tool arguments](https://github.com/CopilotKit/CopilotKit/commit/c3fefdc8214b04f4e8d67bc93c938ff603e3ebb2) | jpr5 |

[See all commits ↗](https://github.com/CopilotKit/CopilotKit/commits)

## ⬇️ Get it

```bash
git clone https://github.com/CopilotKit/CopilotKit.git
```
