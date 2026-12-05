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
| 🐞 **Open issues + PRs** | [110](https://github.com/vercel-labs/json-render/issues) |
| 💻 **Languages** | TypeScript 71% · Swift 12% · MDX 10% · Svelte 4% · JavaScript 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-01-14 |
| 📦 **Latest release** | [v0.23.2](https://github.com/vercel-labs/json-render/releases/tag/v0.23.2) — 2026-11-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 8.4 MB |
| 🌐 **Website** | https://json-render.dev |

## 📦 Recent releases

### [v0.23.2](https://github.com/vercel-labs/json-render/releases/tag/v0.23.2)
<sub>2026-11-19 · 16d ago</sub>

> **Bug Fixes**
> - **Chat stream errors:** The `CardSpecError` thrown by `streamCard` for an invalid final spec now carries the posted message as `postedMessage`, so callers can edit or remove the partial card (#483)
> **Contributors**
> - @Railly
> - @sachinmour

### [v0.23.1](https://github.com/vercel-labs/json-render/releases/tag/v0.23.1)
<sub>2026-11-16 · 19d ago</sub>

> **Bug Fixes**
> - **Swift render tree limits:** Bound the child ids a build holds, so a spec that lists the same child many times with a long state value stops at a limit instead of holding a copy of that value once per child. Bound the issues the validator reports and the message bytes they hold, and end a shortened result with one `specTooComplex` issue that keeps its severity, so a spec whose only dropped issues were warnings stays valid (#477)
> **Improvements**
> - **Swift package installation:** Made the repository root a Swift package, so Xcode and SwiftPM can add `JSONRender` by URL from 0.23.1 on, with the `JSONRenderCore`, `JSONRenderSwiftUI`, and `JSONRenderCatalog` products. The nested package at `swift/JSONRender` remains for local checkouts (#478)
> **Contributors**
> - @ctate

### [v0.23.0](https://github.com/vercel-labs/json-render/releases/tag/v0.23.0)
<sub>2026-11-15 · 19d ago</sub>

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
| 2026-12-05 | [fix(core): describe element-level on bindings in catalog JSON Schema …](https://github.com/vercel-labs/json-render/commit/ef8bbb3f4595ab171885419ce412e81e895f2c92) | Railly |
| 2026-12-05 | [fix(react): preserve replacement streams, isolate bound input renders…](https://github.com/vercel-labs/json-render/commit/88fd9702aedd69555efa10d61ad442ddfea6bbc4) | Railly |
| 2026-12-05 | [fix(core): handle null parents in path helpers and align spec stream …](https://github.com/vercel-labs/json-render/commit/27aead8f25799cb3333383f4057863af89e5b706) | Railly |
| 2026-12-05 | [fix: widen React peer ranges to ^18.0.0 // ^19.0.0 for verified packa…](https://github.com/vercel-labs/json-render/commit/3b6cc62f1913cc02a7a8be7659582a4cacc1ff3d) | Railly |
| 2026-12-04 | [feat(core): run an array of steps in onSuccess and onError (#516)](https://github.com/vercel-labs/json-render/commit/8e3f987dcee3acddc1b361454c396b2cdd98e819) | Railly |
| 2026-12-04 | [fix(mcp): handle structured tool results, stale app callbacks, ESM ty…](https://github.com/vercel-labs/json-render/commit/b6f58c111f6458a71a1459b152baa0d8db8063b8) | Railly |
| 2026-12-04 | [docs: preserve fenced code in Markdown responses and refresh API docs…](https://github.com/vercel-labs/json-render/commit/13ada594758b43325c5cb75bef3a3c29d16beee1) | Railly |
| 2026-12-04 | [fix(core): validate concrete component props in multi-component catal…](https://github.com/vercel-labs/json-render/commit/1aea0ce12f21a9ce8e01ed5434fcfa7a2793425a) | Railly |
| 2026-12-04 | [feat(react-email): support custom directives, unknown component warni…](https://github.com/vercel-labs/json-render/commit/f18818a1532915193199e614fe6975b99bd49f1a) | Railly |
| 2026-12-04 | [fix(chat): enforce unique action button IDs inside Actions groups (#513)](https://github.com/vercel-labs/json-render/commit/2ab2cafe13e0f5433e59600aa8a8129f56948e9b) | Railly |

[See all commits ↗](https://github.com/vercel-labs/json-render/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vercel-labs/json-render.git
```
