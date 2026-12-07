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
| ⭐ **Stars** | 20.0k |
| 🍴 **Forks** | 1.1k |
| 🐞 **Open issues + PRs** | [108](https://github.com/vercel-labs/json-render/issues) |
| 💻 **Languages** | TypeScript 72% · Swift 12% · MDX 10% · Svelte 4% · JavaScript 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2026-01-14 |
| 📦 **Latest release** | [v0.23.2](https://github.com/vercel-labs/json-render/releases/tag/v0.23.2) — 2026-11-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 8.5 MB |
| 🌐 **Website** | https://json-render.dev |

## 📦 Recent releases

### [v0.23.2](https://github.com/vercel-labs/json-render/releases/tag/v0.23.2)
<sub>2026-11-19 · 18d ago</sub>

> **Bug Fixes**
> - **Chat stream errors:** The `CardSpecError` thrown by `streamCard` for an invalid final spec now carries the posted message as `postedMessage`, so callers can edit or remove the partial card (#483)
> **Contributors**
> - @Railly
> - @sachinmour

### [v0.23.1](https://github.com/vercel-labs/json-render/releases/tag/v0.23.1)
<sub>2026-11-16 · 21d ago</sub>

> **Bug Fixes**
> - **Swift render tree limits:** Bound the child ids a build holds, so a spec that lists the same child many times with a long state value stops at a limit instead of holding a copy of that value once per child. Bound the issues the validator reports and the message bytes they hold, and end a shortened result with one `specTooComplex` issue that keeps its severity, so a spec whose only dropped issues were warnings stays valid (#477)
> **Improvements**
> - **Swift package installation:** Made the repository root a Swift package, so Xcode and SwiftPM can add `JSONRender` by URL from 0.23.1 on, with the `JSONRenderCore`, `JSONRenderSwiftUI`, and `JSONRenderCatalog` products. The nested package at `swift/JSONRender` remains for local checkouts (#478)
> **Contributors**
> - @ctate

### [v0.23.0](https://github.com/vercel-labs/json-render/releases/tag/v0.23.0)
<sub>2026-11-15 · 21d ago</sub>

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

### [v0.21.4](https://github.com/vercel-labs/json-render/releases/tag/v0.21.4)
<sub>2026-11-01 · 1mo ago</sub>

> **Documentation**
> - Added the **eve TanStack Agent template** to the examples page, with links to its source repository and Vercel template (#442)
> - Added shared **technical writing guidance** for documentation changes (#441)
> **Contributors**
> - @bensabic

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Fix StateStore and docs route test flakes (#524)](https://github.com/vercel-labs/json-render/commit/bd7e2b8f187764626ab9908b82a93b753e558f29) | lahfir |
| 2026-12-06 | [feat(mcp): add agnostic WebMCP document.modelContext subpath (#536)](https://github.com/vercel-labs/json-render/commit/655ce2aaea60cd0c1e0506898e389c19b2bfd76f) | lahfir |
| 2026-12-06 | [feat(mcp): add agnostic SEP-3415 MCP Events subpath (#532)](https://github.com/vercel-labs/json-render/commit/7405069691247e6c47edbf2abbe42bc402d2ea68) | lahfir |
| 2026-12-06 | [feat(mcp): add agnostic MCP Elicitation subpath (#531)](https://github.com/vercel-labs/json-render/commit/0f5dc1201843bdd49e80b177778a6a9a6fe1f1b8) | lahfir |
| 2026-12-06 | [feat(mcp): add agnostic MCP Tasks state machine subpath (#530)](https://github.com/vercel-labs/json-render/commit/8a43007d159acb28a423878c0704cbc980ce424f) | lahfir |
| 2026-12-06 | [fix(mcp): build catalog spec input schema, return validation errors, …](https://github.com/vercel-labs/json-render/commit/2a71a41aa8be6a2ac1763b184b7bb09bff928f2f) | lahfir |
| 2026-12-05 | [feat(core): add $value conditions and directive comparison operands (…](https://github.com/vercel-labs/json-render/commit/edab026b3d02faeb73cc59e5a0c299ec9bdddc91) | Railly |
| 2026-12-05 | [fix(core): describe element-level on bindings in catalog JSON Schema …](https://github.com/vercel-labs/json-render/commit/ef8bbb3f4595ab171885419ce412e81e895f2c92) | Railly |
| 2026-12-05 | [fix(react): preserve replacement streams, isolate bound input renders…](https://github.com/vercel-labs/json-render/commit/88fd9702aedd69555efa10d61ad442ddfea6bbc4) | Railly |
| 2026-12-05 | [fix(core): handle null parents in path helpers and align spec stream …](https://github.com/vercel-labs/json-render/commit/27aead8f25799cb3333383f4057863af89e5b706) | Railly |

[See all commits ↗](https://github.com/vercel-labs/json-render/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vercel-labs/json-render.git
```
