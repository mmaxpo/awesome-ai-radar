# vercel-labs/json-render

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/vercel-labs/json-render)

> The Generative UI framework

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧩 Low-code builders & chat UIs |
| **Project** | — |
| **Why it's worth a look** | Vercel's generative-UI framework |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 20.2k |
| 🍴 **Forks** | 1.1k |
| 🐞 **Open issues + PRs** | [112](https://github.com/vercel-labs/json-render/issues) |
| 💻 **Languages** | TypeScript 76% · Swift 10% · MDX 9% · Svelte 3% · JavaScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-20 (yesterday) |
| 📅 **Created** | 2026-01-14 |
| 📦 **Latest release** | [v0.24.0](https://github.com/vercel-labs/json-render/releases/tag/v0.24.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 9.6 MB |
| 🌐 **Website** | https://json-render.dev |

## 📦 Recent releases

### [v0.24.0](https://github.com/vercel-labs/json-render/releases/tag/v0.24.0)
<sub>2026-12-09 · 12d ago</sub>

> **New Features**
> - **TUI renderer:** Added `@json-render/tui`, a native-compilable terminal renderer built on Vercel Labs `tui`. It includes a 16-component catalog, immediate-mode layout and focus handling, `runTui` and `createTestTui`, and a session state machine for JSONL patch streaming, dirty-path preservation, and confirmations. The `examples/tui-agent` CLI demonstrates approval forms, a diff picker, a service inspector, and MCP control through `tui/agent` (#526, #527, #533)
> - **Server rendering:** Added `evaluateStaticSpec` to core, which resolves visibility, dynamic props, repeats, slots, and catalog checks into a static tree in one pass. Added `/server` entry points to React with RSC support, Vue, Svelte, and Solid, and added `renderPage` to the Next.js and TanStack Start server entry points (#537, #538, #539, #540, #541, #542)
> - **MCP tasks and elicitation:** Added `@json-render/mcp/tasks` for long-running task tools with cooperative cancellation, TTL expiry, and `input_required` pauses, and `@json-render/mcp/elicitation` for form and URL elicitation, client capability checks, and signed MRTR request state tokens (#530, #531)
> - **MCP events and WebMCP:** Added `@json-render/mcp/events` with an event hub for SEP-3415 `events/list`, `events/poll`, and `events/stream`, plus a bridge for `2026-07-28` `server/discover` and `subscriptions/listen`. Added `@json-render/mcp/webmcp` to register client tools on `document.modelContext` with Zod validation and `AbortSignal` teardown (#532, #536)
> - **Action follow-ups:** `onSuccess` and `onError` accept an ordered array of steps, so one handler can update state and then invoke an action or navigate (#516)
> …

### [v0.23.2](https://github.com/vercel-labs/json-render/releases/tag/v0.23.2)
<sub>2026-11-19 · 1mo ago</sub>

> **Bug Fixes**
> - **Chat stream errors:** The `CardSpecError` thrown by `streamCard` for an invalid final spec now carries the posted message as `postedMessage`, so callers can edit or remove the partial card (#483)
> **Contributors**
> - @Railly
> - @sachinmour

### [v0.23.1](https://github.com/vercel-labs/json-render/releases/tag/v0.23.1)
<sub>2026-11-16 · 1mo ago</sub>

> **Bug Fixes**
> - **Swift render tree limits:** Bound the child ids a build holds, so a spec that lists the same child many times with a long state value stops at a limit instead of holding a copy of that value once per child. Bound the issues the validator reports and the message bytes they hold, and end a shortened result with one `specTooComplex` issue that keeps its severity, so a spec whose only dropped issues were warnings stays valid (#477)
> **Improvements**
> - **Swift package installation:** Made the repository root a Swift package, so Xcode and SwiftPM can add `JSONRender` by URL from 0.23.1 on, with the `JSONRenderCore`, `JSONRenderSwiftUI`, and `JSONRenderCatalog` products. The nested package at `swift/JSONRender` remains for local checkouts (#478)
> **Contributors**
> - @ctate

### [v0.23.0](https://github.com/vercel-labs/json-render/releases/tag/v0.23.0)
<sub>2026-11-15 · 1mo ago</sub>

> **New Features**
> - **Swift package and SwiftUI renderer:** Added a `JSONRender` Swift package with a `JSONRenderCore` model for specs, streaming, state, expressions, actions, visibility, and validation, a `JSONRenderSwiftUI` renderer with built-in views, a native catalog, and macOS and streaming example apps. Conformance fixtures compare the Swift render tree with the React renderer, and CI builds and tests the package (#470)
> **Bug Fixes**
> - **Spec replay:** Deep-copy message parts before replaying so repeated replays no longer mutate the parts or duplicate state items and children in React, Vue, Solid, Svelte, and Devtools. Devtools also skips malformed spec parts instead of crashing (#453)
> - **Spec fences:** Reset unfinished spec fences at text block boundaries so prose after an interrupted fence is no longer dropped by the core and YAML transforms (#426)
> - **Code generation:** Emit string props as JSX expressions so quotes, backslashes, and newlines survive code export (#427)
> …

### [v0.22.0](https://github.com/vercel-labs/json-render/releases/tag/v0.22.0)
<sub>2026-11-04 · 1mo ago</sub>

> **New Features**
> - **Chat SDK renderer:** Added `@json-render/chat` to render specs as Chat SDK cards, so one catalog posts natively on Slack, Teams, and the other Chat SDK platforms. `streamCard` streams a card into a thread and edits it as elements arrive, and `toCard` validates specs against per-component schemas and optional platform limits. State expressions, `visible`, and `repeat` resolve against `spec.state` (#451)
> - **Chat SDK example:** Added a playground that previews generated messages as Slack renders them, with a Teams Adaptive Card view and a copy button for Block Kit Builder (#451)
> **Contributors**
> - @Railly

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [fix(core): declare zod as peerDependency only to avoid dual-install t…](https://github.com/vercel-labs/json-render/commit/0e1893d47fe889fdf0e31c567e81675104aaab00) | lahfir |
| 2026-12-20 | [feat(image): forward extra Satori options and export buildTree (#639)](https://github.com/vercel-labs/json-render/commit/48fd8e5c96ec389ba45a83615e4be635fd264d93) | lahfir |
| 2026-12-20 | [feat(react-native): support functions, directives, and repeat visibil…](https://github.com/vercel-labs/json-render/commit/3bf92b4add2c980beb8e1e529a48b703e638856c) | lahfir |
| 2026-12-20 | [feat(server): forward ServerElementInfo across React, Solid, Svelte, …](https://github.com/vercel-labs/json-render/commit/84d49a1cc1e280c6dff2b3e3cac061953a3cd9c5) | lahfir |
| 2026-12-20 | [feat(core): add ServerElementInfo and ServerComponentProps contract (…](https://github.com/vercel-labs/json-render/commit/8cf8655948d68749ac2d60244ba00bebc51c883c) | lahfir |
| 2026-12-20 | [feat(react-pdf): support computed functions and custom directives (#622)](https://github.com/vercel-labs/json-render/commit/04efc0f0c2cb9889234f265355998d4e2b772241) | lahfir |
| 2026-12-18 | [feat(shadcn): add Radio direction prop in shadcn and shadcn-svelte (#…](https://github.com/vercel-labs/json-render/commit/de53b44e40a75f3908eac3eac7aa5ef4763c415a) | lahfir |
| 2026-12-18 | [feat(shadcn): add Link target prop with rel noopener noreferrer (#631)](https://github.com/vercel-labs/json-render/commit/8de10d4a2254068e7239bed81960799b69910acf) | lahfir |
| 2026-12-18 | [feat(react): warn in development on unknown component props (#627)](https://github.com/vercel-labs/json-render/commit/cab63d98017dae47b52e859a85922b9eb94744ef) | lahfir |
| 2026-12-18 | [feat(shadcn-svelte): add responsive Grid columns and Stack className …](https://github.com/vercel-labs/json-render/commit/55222170f31066820ec71bb060fba765c34b8ac6) | lahfir |

[See all commits ↗](https://github.com/vercel-labs/json-render/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vercel-labs/json-render.git
```
