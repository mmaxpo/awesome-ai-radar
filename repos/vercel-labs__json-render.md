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
| 🐞 **Open issues + PRs** | [107](https://github.com/vercel-labs/json-render/issues) |
| 💻 **Languages** | TypeScript 73% · Swift 11% · MDX 10% · Svelte 4% · JavaScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2026-01-14 |
| 📦 **Latest release** | [v0.23.2](https://github.com/vercel-labs/json-render/releases/tag/v0.23.2) — 2026-11-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 9.0 MB |
| 🌐 **Website** | https://json-render.dev |

## 📦 Recent releases

### [v0.23.2](https://github.com/vercel-labs/json-render/releases/tag/v0.23.2)
<sub>2026-11-19 · 19d ago</sub>

> **Bug Fixes**
> - **Chat stream errors:** The `CardSpecError` thrown by `streamCard` for an invalid final spec now carries the posted message as `postedMessage`, so callers can edit or remove the partial card (#483)
> **Contributors**
> - @Railly
> - @sachinmour

### [v0.23.1](https://github.com/vercel-labs/json-render/releases/tag/v0.23.1)
<sub>2026-11-16 · 22d ago</sub>

> **Bug Fixes**
> - **Swift render tree limits:** Bound the child ids a build holds, so a spec that lists the same child many times with a long state value stops at a limit instead of holding a copy of that value once per child. Bound the issues the validator reports and the message bytes they hold, and end a shortened result with one `specTooComplex` issue that keeps its severity, so a spec whose only dropped issues were warnings stays valid (#477)
> **Improvements**
> - **Swift package installation:** Made the repository root a Swift package, so Xcode and SwiftPM can add `JSONRender` by URL from 0.23.1 on, with the `JSONRenderCore`, `JSONRenderSwiftUI`, and `JSONRenderCatalog` products. The nested package at `swift/JSONRender` remains for local checkouts (#478)
> **Contributors**
> - @ctate

### [v0.23.0](https://github.com/vercel-labs/json-render/releases/tag/v0.23.0)
<sub>2026-11-15 · 22d ago</sub>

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
| 2026-12-08 | [docs(web): document static evaluation and server rendering across web…](https://github.com/vercel-labs/json-render/commit/832b6c265a0dc58253a6138ace5a2a363feca324) | lahfir |
| 2026-12-08 | [feat(next,tanstack-start): add server renderPage helper (#542)](https://github.com/vercel-labs/json-render/commit/f7b69a757221ae0769a025eaf8532bbff6aeec1e) | lahfir |
| 2026-12-08 | [feat(solid): add server entry point (#541)](https://github.com/vercel-labs/json-render/commit/e4bf284ca7b3e8c731d2d3cb8513bbe47a76fbac) | lahfir |
| 2026-12-08 | [feat(svelte): add server entry point (#540)](https://github.com/vercel-labs/json-render/commit/7418c04026771767b598503233a3b75c22fa64d2) | lahfir |
| 2026-12-08 | [feat(vue): add server entry point (#539)](https://github.com/vercel-labs/json-render/commit/edd6981cc378fdc372772afc701267fd5db556d7) | lahfir |
| 2026-12-08 | [feat(react): add server and RSC entry point (#538)](https://github.com/vercel-labs/json-render/commit/69783449b2250903d4bd98395229735d0c986117) | lahfir |
| 2026-12-08 | [feat(core): add static spec evaluator (#537)](https://github.com/vercel-labs/json-render/commit/d769ba870d25202757a265dac379585eb22bd029) | lahfir |
| 2026-12-07 | [docs(tui): add @json-render/tui docs, package README, and skill (#528)](https://github.com/vercel-labs/json-render/commit/5144429e607d5e276357122a1ba57c97c85f38b9) | lahfir |
| 2026-12-07 | [feat(examples): add tui-agent CLI example with streaming and MCP driv…](https://github.com/vercel-labs/json-render/commit/11829cbb8b62586b68c88e24c1148d2deabd143a) | lahfir |
| 2026-12-07 | [feat(tui): add immediate-mode layout, 16 widget renderers, and runTui…](https://github.com/vercel-labs/json-render/commit/72bd66bffa9109af2d7787d41f15ed995ec8bb8b) | lahfir |

[See all commits ↗](https://github.com/vercel-labs/json-render/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vercel-labs/json-render.git
```
