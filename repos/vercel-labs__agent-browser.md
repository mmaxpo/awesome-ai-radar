# vercel-labs/agent-browser

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/vercel-labs/agent-browser)

> Browser automation CLI for AI agents

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Browser automation CLI built for AI agents |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 56.4k |
| 🍴 **Forks** | 3.9k |
| 🐞 **Open issues + PRs** | [459](https://github.com/vercel-labs/agent-browser/issues) |
| 💻 **Languages** | Rust 95% · TypeScript 3% · JavaScript 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-01-11 |
| 📦 **Latest release** | [v0.45.1](https://github.com/vercel-labs/agent-browser/releases/tag/v0.45.1) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 43.6 MB |
| 🌐 **Website** | https://agent-browser.dev |

## 📦 Recent releases

### [v0.45.1](https://github.com/vercel-labs/agent-browser/releases/tag/v0.45.1)
<sub>2026-12-15 · yesterday</sub>

> **New Features**
> - Added **post-action delta observations (`--observe`)**: opt in via `--observe`, `AGENT_BROWSER_OBSERVE`, `observe` in config, or the typed `observe` argument on 30 page-changing MCP tools and `batch` to return bounded multi-hunk snapshot deltas after actions and `wait` commands, settle triggered CDP requests while surfacing failed HTTP responses and uncaught page errors, and render compact `treeChange`-only deltas as readable diffs (#2881, #2886, #2927, #2928, #2929, #2934)
> - Added **experimental `poppy join`**: connect a launched Chrome session to a site's Personal Agent Protocol Session via `/.well-known/poppy.json` inside an isolated browser context pinned to validated addresses through a local egress proxy with WebRTC transport confinement and fail-closed cleanup (#2650, #2855)
> - Added **snapshot refs on WebDriver backends**: `snapshot`, `snapshot -i`, `click`, `hover`, and `fill` now support `@eN` refs across open shadow roots and iframes on Ladybird, Safari, and iOS, alongside broader WebDriver Classic parity for forms, input, tabs, owned pin-tab state, frame resync, and `state_load` (#2754, #2876)
> - Added **BFCache snapshot ref preservation**: `back` and `forward` now use event-driven CDP history navigation and preserve cached snapshot refs across Back/Forward Cache restores, reporting `refsValid` in JSON and `(refs valid)` in CLI output (#2772)
> - Added **protocol-agnostic provider plugins and `--capabilities`**: pass W3C or vendor capabilities with `--capabilities` or `AGENT_BROWSER_CAPABILITIES`, return `endpoint`, `headers`, and `capabilities` from `browser.provider` plugins (keeping `cdpUrl` aliases), pass `headers` and `capabilities` to MCP `agent_browser_connect`, and support wire-probing `connect` and automatic Classic-to-BiDi `WebDriverClient` upgrades (#2874, #2875, #2877)
> …

### [v0.45.0](https://github.com/vercel-labs/agent-browser/releases/tag/v0.45.0)
<sub>2026-11-25 · 20d ago</sub>

> **New Features**
> - Added a **Firefox engine** driven over WebDriver BiDi: pass `--engine firefox` (or set `AGENT_BROWSER_ENGINE=firefox`) with Firefox 150 or newer to drive a local Firefox install with snapshots and `@eN` refs across open and closed shadow roots and iframes, `find` locators, shared form preconditions and error codes (`fill`, `type`, `check`, `uncheck`, `select --by`), right-click, middle-click, and modifier keys (`--button`, `--modifiers`), network routes and HAR capture, `--allowed-domains`, downloads, viewport, media, geolocation, header, and offline emulation, isolated windows, `--pin-tab`, screenshots, PDF export, and dashboard live view (#2205, #2206, #2207, #2208, #2595, #2633)
> - Added **Firefox attach mode**: connect to an existing Firefox instance over WebDriver BiDi with `--cdp` or `connect` (including `ws://.../session?devtools=<port>` endpoints), apply live settings in place, and detach on `close` without closing the running browser (#2227)
> **Bug Fixes**
> - Fixed **keyboard `keydown`, `keyup`, and `press` modifier handling**: `keydown` and `keyup` now send `code`, `keyCode`, `location`, and printable text and carry held modifiers across subsequent keyboard, mouse, and flow-recorder commands. `press` applies US-layout Shift mapping, suppresses printable text for Alt, Control, and Meta chords, and dispatches modifier key events for chords not already held (#2734)
> - Fixed **saved flow host rules, write consent, deadlines, and result shaping**: saved host rules now match hostnames regardless of case or a trailing DNS root dot, non-`POST` requests carrying GraphQL queries require write declarations and consent, HTTP preflight cookie and route lookups and in-page fetches stop at the run deadline, empty result lists no longer fail `--fields` or `--where`, and `--limit` shapes only retained rows (#2735)
> …

### [v0.44.0](https://github.com/vercel-labs/agent-browser/releases/tag/v0.44.0)
<sub>2026-11-23 · 22d ago</sub>

> **New Features**
> - Added a **Ladybird provider**: `-p ladybird` drives Ladybird over WebDriver, headless by default or with `--headed`. Safari and Ladybird share one local driver launcher, and the WebDriver client now honors `Content-Length`, so it no longer hangs on drivers that keep the connection open. Snapshots and refs stay Chrome-only, as with Safari (#2721)
> - Added **background tab controls**: `tab keep live [tab]` keeps a background tab running at full speed instead of throttled, `tab keep throttled` returns it to the default, and `tab keep frozen <tab>` pauses it until the agent switches back. The daemon unfreezes a tab before any command runs on it and when the session closes (#2624, #2627)
> - Added **right-click, middle-click, and modifier keys** to `click` and `dblclick` with `--button` and `--modifiers`. A double click now sends two full clicks (#2594)
> - **WebMCP announcements** now tell agents what the page's tools are and when to use them, list each tool as `[origin] name [frame]: description` with full descriptions for small catalogs, mark tools from other origins as cross-origin, and include a ready-to-run `webmcp invoke` command for the page's own tools. `webmcp invoke` also accepts the JSON input right after the tool name (#2606, #2591, #2720)
> - Added **feature flag overrides** to the `vercel` skill, renamed from `protected-vercel-deployments`. Agents set the Flags SDK override cookie so only their own browser sees a variant, instead of changing the flag for everyone on the environment (#2441)
> …

### [v0.43.0](https://github.com/vercel-labs/agent-browser/releases/tag/v0.43.0)
<sub>2026-11-12 · 1mo ago</sub>

> **New Features**
> - Added **snapshot hints** for controls whose accessible name is empty or shared with another ref in the same snapshot. The hint follows the ref and lists the control's icon, image file, `data-testid`, `name` or `id`, and the text of the nearest row or list item (#2578)
> - Added a **Modern Web Guidance skill** that retrieves Chrome's guidance for a task and checks the built page in agent-browser (#2577)
> **Bug Fixes**
> - Fixed **commands on closed tabs** waiting for the timeout. A command whose tab closes before Chrome answers now fails with `Target closed: CDP session <id> detached` (#2576)
> - Fixed **recordings with an emulated device scale**, which now capture at full density by switching to screenshots when a screencast frame is below the page's scale (#2572)
> …

### [v0.42.0](https://github.com/vercel-labs/agent-browser/releases/tag/v0.42.0)
<sub>2026-11-10 · 1mo ago</sub>

> **New Features**
> - Added **saved flows** (experimental): record a browser task once, then replay its requests. A run tries direct HTTP first, then the same request from the page, then a replay of the recorded commands, and saves the tier that worked. Runs send requests only to public addresses, and saving waits for in-flight requests and follows redirects to the end (#2236, #2397, #2432, #2433, #2444)
> - **MCP tools** now list only the shared arguments each tool uses (#2311)
> **Bug Fixes**
> - Fixed **session reuse and relaunch**, now decided in one place in the daemon. A connection target is kept only after an attach succeeds, and security settings persist across daemon restarts (#2396, #2418, #2429)
> - Fixed **Safari and iOS WebDriver sessions** being dropped (#2385)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [Prepare v0.45.1 (#2964)](https://github.com/vercel-labs/agent-browser/commit/d0f06133e8e30f699c6ac7d435e4dd04c899beea) | lahfir |
| 2026-12-12 | [fix(examples): isolate environments app from root pnpm workspace (#2965)](https://github.com/vercel-labs/agent-browser/commit/8e9f220d597179f9176e1b0c99f569fd2ef40f8e) | lahfir |
| 2026-12-12 | [fix(flow): use slot-aware bounded parameter templating (#2941)](https://github.com/vercel-labs/agent-browser/commit/ba0a27f66c7a6e592a80c537e40495503f1880c9) | Railly |
| 2026-12-12 | [fix(cli): select the browser-use provider in doctor and ignore empty …](https://github.com/vercel-labs/agent-browser/commit/82f4e65b0b3dcbe1a71ea5cf2c98fab460d14adb) | Railly |
| 2026-12-12 | [fix(cli): stop the daemon from inheriting boolean flags resolved to f…](https://github.com/vercel-labs/agent-browser/commit/41a0c596da9d98859d1e1ed94c699ff123ef9f6b) | Railly |
| 2026-12-12 | [feat(flow): add run-local RFC 6265 cookie jar to HTTP tier (#2940)](https://github.com/vercel-labs/agent-browser/commit/bb29df7ede7d44956e4bb1a5890bf0d12ae12bea) | Railly |
| 2026-12-12 | [fix(flow): include prerequisite writes before output in flow runs (#2…](https://github.com/vercel-labs/agent-browser/commit/e06a1bb4f10c0b68994bffed8e41a55b1bca8571) | Railly |
| 2026-12-11 | [fix(inspect): keep waiting for the attach response when the raw chann…](https://github.com/vercel-labs/agent-browser/commit/773f26e7a8913fb424aee166bfe63a06c4a887b8) | Railly |
| 2026-12-11 | [feat(flow): enable --capture flow in place on running CDP sessions (#…](https://github.com/vercel-labs/agent-browser/commit/a2ca90033af66b241f0f9226e56c1aa081fce2c1) | Railly |
| 2026-12-11 | [fix(flow): detect HTTP 200 soft errors during flow verification (#2938)](https://github.com/vercel-labs/agent-browser/commit/607e24ab678cfb45d4301cecb1beb054bbabd4cc) | Railly |

[See all commits ↗](https://github.com/vercel-labs/agent-browser/commits)

## ⬇️ Get it

```bash
git clone https://github.com/vercel-labs/agent-browser.git
```
