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
| ⭐ **Stars** | 20.1k |
| 🍴 **Forks** | 1.1k |
| 🐞 **Open issues + PRs** | [108](https://github.com/vercel-labs/json-render/issues) |
| 💻 **Languages** | TypeScript 74% · Swift 11% · MDX 10% · Svelte 4% · JavaScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2026-01-14 |
| 📦 **Latest release** | [v0.24.0](https://github.com/vercel-labs/json-render/releases/tag/v0.24.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 9.1 MB |
| 🌐 **Website** | https://json-render.dev |

## 📦 Recent releases

### [v0.24.0](https://github.com/vercel-labs/json-render/releases/tag/v0.24.0)
<sub>2026-12-09 · yesterday</sub>

> **New Features**
> - **TUI renderer:** Added `@json-render/tui`, a native-compilable terminal renderer built on Vercel Labs `tui`. It includes a 16-component catalog, immediate-mode layout and focus handling, `runTui` and `createTestTui`, and a session state machine for JSONL patch streaming, dirty-path preservation, and confirmations. The `examples/tui-agent` CLI demonstrates approval forms, a diff picker, a service inspector, and MCP control through `tui/agent` (#526, #527, #533)
> - **Server rendering:** Added `evaluateStaticSpec` to core, which resolves visibility, dynamic props, repeats, slots, and catalog checks into a static tree in one pass. Added `/server` entry points to React with RSC support, Vue, Svelte, and Solid, and added `renderPage` to the Next.js and TanStack Start server entry points (#537, #538, #539, #540, #541, #542)
> - **MCP tasks and elicitation:** Added `@json-render/mcp/tasks` for long-running task tools with cooperative cancellation, TTL expiry, and `input_required` pauses, and `@json-render/mcp/elicitation` for form and URL elicitation, client capability checks, and signed MRTR request state tokens (#530, #531)
> - **MCP events and WebMCP:** Added `@json-render/mcp/events` with an event hub for SEP-3415 `events/list`, `events/poll`, and `events/stream`, plus a bridge for `2026-07-28` `server/discover` and `subscriptions/listen`. Added `@json-render/mcp/webmcp` to register client tools on `document.modelContext` with Zod validation and `AbortSignal` teardown (#532, #536)
> - **Action follow-ups:** `onSuccess` and `onError` accept an ordered array of steps, so one handler can update state and then invoke an action or navigate (#516)
> …

### [v0.23.2](https://github.com/vercel-labs/json-render/releases/tag/v0.23.2)
<sub>2026-11-19 · 21d ago</sub>

> **Bug Fixes**
> - **Chat stream errors:** The `CardSpecError` thrown by `streamCard` for an invalid final spec now carries the posted message as `postedMessage`, so callers can edit or remove the partial card (#483)
> **Contributors**
> - @Railly
> - @sachinmour

### [v0.23.1](https://github.com/vercel-labs/json-render/releases/tag/v0.23.1)
<sub>2026-11-16 · 24d ago</sub>

> **Bug Fixes**
> - **Swift render tree limits:** Bound the child ids a build holds, so a spec that lists the same child many times with a long state value stops at a limit instead of holding a copy of that value once per child. Bound the issues the validator reports and the message bytes they hold, and end a shortened result with one `specTooComplex` issue that keeps its severity, so a spec whose only dropped issues were warnings stays valid (#477)
> **Improvements**
> - **Swift package installation:** Made the repository root a Swift package, so Xcode and SwiftPM can add `JSONRender` by URL from 0.23.1 on, with the `JSONRenderCore`, `JSONRenderSwiftUI`, and `JSONRenderCatalog` products. The nested package at `swift/JSONRender` remains for local checkouts (#478)
> **Contributors**
> - @ctate

### [v0.23.0](https://github.com/vercel-labs/json-render/releases/tag/v0.23.0)
<sub>2026-11-15 · 24d ago</sub>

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
| 2026-12-09 | [fix(shadcn): make Grid and Stack responsive with min-w-0 (#558)](https://github.com/vercel-labs/json-render/commit/1a88c651dc7c2ec7042364cf1332ed256d9361db) | Railly |
| 2026-12-09 | [docs(skills): address skill authoring audit fixes for core and react …](https://github.com/vercel-labs/json-render/commit/2a9688aefdf7aaa48740d0b32953973e0143d70a) | Railly |
| 2026-12-09 | [docs(mcp): update MCP README, API reference, baseline fixture, and sk…](https://github.com/vercel-labs/json-render/commit/ad36ed1e94ff793ecc4d0b50eca03171bdd2f14f) | lahfir |
| 2026-12-09 | [feat(mcp): migrate events subpath to MCP SDK v2 and drop v1 sdk (#553)](https://github.com/vercel-labs/json-render/commit/f1cac6808e59081b83f67dbd1be424418e8734b4) | lahfir |
| 2026-12-09 | [feat(mcp): migrate elicitation subpath to MCP SDK v2 and native input…](https://github.com/vercel-labs/json-render/commit/ec788d4620f66c1bf5f9605012ff639e8783e620) | lahfir |
| 2026-12-09 | [feat(mcp): migrate tasks subpath to MCP SDK v2 and 2026-07-28 SEP-266…](https://github.com/vercel-labs/json-render/commit/a1407c3a56cb100da7405559974f0c4389bd4620) | lahfir |
| 2026-12-09 | [feat(mcp): upgrade MCP Apps server, hook state machine, and example t…](https://github.com/vercel-labs/json-render/commit/1438bc2b5bd62f789e027ce8221e97e0f46c6129) | lahfir |
| 2026-12-09 | [Bound template text expansion, resolved action params, and static-eva…](https://github.com/vercel-labs/json-render/commit/609f0b602117c6fd713ac7b9a1b7badd897272e4) | Railly |
| 2026-12-09 | [Prepare v0.24.0 release (#549)](https://github.com/vercel-labs/json-render/commit/35cd3fc05c471f9e1afdc343571fd506dbf1d77c) | lahfir |
| 2026-12-08 | [docs(web): document static evaluation and server rendering across web…](https://github.com/vercel-labs/json-render/commit/832b6c265a0dc58253a6138ace5a2a363feca324) | lahfir |

[See all commits ↗](https://github.com/vercel-labs/json-render/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vercel-labs/json-render.git
```
