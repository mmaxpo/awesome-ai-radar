# anomalyco/opencode

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/anomalyco/opencode)

> The open source coding agent.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Open-source AI coding agent |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 237.8k |
| 🍴 **Forks** | 33.0k |
| 🐞 **Open issues + PRs** | [3.9k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 46% · TypeScript 31% · MDX 19% · JavaScript 1% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) — 2026-12-29 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1092.4 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0)
<sub>2026-12-29 · yesterday</sub>

> **Highlights**
> - **Call OpenCode from Code Mode**: Scripts can now call allowlisted OpenCode API routes with `fetch("opencode:///api/...")`, controlled by the new `opencode_api` permission. ([#76688](https://github.com/anomalyco/opencode/pull/76688), [#76081](https://github.com/anomalyco/opencode/pull/76081), [#77067](https://github.com/anomalyco/opencode/pull/77067), [#77072](https://github.com/anomalyco/opencode/pull/77072))
> - **Web fetching moves into Code Mode**: Replaced the standalone `webfetch` tool with `fetch()` inside Code Mode, still gated by the `webfetch` permission, and enabled `execute` on `explore` by default. ([#75741](https://github.com/anomalyco/opencode/pull/75741), [#75480](https://github.com/anomalyco/opencode/pull/75480), [#77063](https://github.com/anomalyco/opencode/pull/77063))
> - **Subagents and background jobs stay in sync**: Subagents now wait for their background work before reporting, `persistent: true` keeps servers running, and compaction checkpoints retain subagents and active jobs. ([#75744](https://github.com/anomalyco/opencode/pull/75744), [#75467](https://github.com/anomalyco/opencode/pull/75467))
> - **Cleaner Markdown tables on Desktop**: Tables now use balanced column sizing, break out of narrow prose columns with soft edge fades, and reflow live as you resize panes. ([#75195](https://github.com/anomalyco/opencode/pull/75195), [#76767](https://github.com/anomalyco/opencode/pull/76767), [#77029](https://github.com/anomalyco/opencode/pull/77029))
> **Upgrade notes**
> …

### [cli-rs-v0.1.0-preview.10](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.10) — opencode-native 0.1.0-preview.10 _(pre-release)_
<sub>2026-12-26 · 4d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.9**
> - **Plugins & TUI:** expands `~/` (and `~\`) in global `opencode.json` / `opencode.jsonc` plugin paths so user-configured local plugins are recognized without prompting for project-plugin approval, hides disposed plugin slots in the sidebar, matches Google AI Ultra plan when searching `antigravity`, `agy`, or `gemini`, and updates the `/usage` dialog placeholder to `Search limits`.
> - **CLI, service & ACP:** appends a trailing newline to `opencode api` output only when stdout is a terminal (keeping piped or redirected output byte-for-byte), falls back to asking the running service for its PID when the Linux process start-time check fails, and forwards ACP text and reasoning that arrive only in `ended` events.
> - **Generated API & flag sync:** updates generated types, plugin declarations, and flags for `subagent_join`, uncapped Code Mode shell timeouts, MCP event poll delivery docs, voice token `expiresAt` docs, and removal of `no_project` / `location.scratch`.
> …

### [cli-rs-v0.1.0-preview.9](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.9) — opencode-native 0.1.0-preview.9 _(pre-release)_
<sub>2026-12-23 · 6d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.8**
> - **New release targets (8 platforms total):** adds static Linux musl builds (`x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl` for Alpine/musl systems) and signed Windows ARM64 (`aarch64-pc-windows-msvc`).
> - **Media viewer, plugins & slash commands:** backs the media viewer gallery lazily with the server's `session_asset` index (with `503`/`404` fallback on older servers), caches script plugin `models`/`providers`/`sessions`/`tabs` read snapshots and fixes `host.sessions()` returning empty for script plugins, adds the `/restart` slash command, and honors `NODE_EXTRA_CA_CERTS` in the API TLS trust store.
> - **TUI, Mini & ACP parity:** full-page `PageUp`/`PageDown` and half-page scrolling, attaching skills typed directly as `@skill-id` without opening the popup, keeping background subagent activity summaries active while their child runs, stopping pending prompts left by failed runs from keeping tabs busy, hiding staged revert prompts in the fork dialog, applying only the newest queued TUI config save, preserving Mini's active file search when editing `#line` ranges, and preserving verbatim ACP slash-command arguments plus permission hook reasons.
> …

### [cli-rs-v0.1.0-preview.8](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.8) — opencode-native 0.1.0-preview.8 _(pre-release)_
<sub>2026-12-22 · 7d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.7**
> - **Inline running scripts & code viewer in `Subagents`:** running Code Mode scripts now appear inline under their owning session in the `Subagents` popup (open by default with `agent()` children nested underneath and foldable with `space`). Pressing `Enter` on a running script opens the full `execute` code viewer (`Esc` returns to the popup), `ctrl+d` confirms before stopping a script with active child agents below it, open idle `agent.start()` workers stay visible in `Active`, and working subagents at depth ≥ 2 are discovered reliably.
> - **Held subagent tracking & parity updates:** keeps held `subagent_join` subagent jobs active across child execution end until `experimental.job.updated` settles them, deprecates the stale `model.dialog.usage` keybind, and updates generated flags and types for shipped named LiteLLM gateways.
> - **Bundled server:** `opencode 2.6.7` (up from `2.6.6` in `0.1.0-preview.7`).
> …

### [v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7)
<sub>2026-12-22 · 8d ago</sub>

> **Highlights**
> - **Persistent mode on more models**: The `Persistent` variant is now available on Responses API models that support it, keeping the agent working through a task to a verified result. ([#74258](https://github.com/anomalyco/opencode/pull/74258))
> - **Export sessions as Markdown**: Export full transcripts as Markdown or JSON from the `Export` menu or command palette on Desktop and OpenCode Web. ([#74448](https://github.com/anomalyco/opencode/pull/74448))
> - **Inline HTML previews**: Preview local HTML files right inside `Files` instead of leaving the panel, with live CSS, JS, assets, and links on Desktop. ([#72714](https://github.com/anomalyco/opencode/pull/72714))
> - **Screen-reader mode**: Choose `Auto`, `On`, or `Off` under `Settings → Appearance → Screen reader` for native browse mode and thinking or stopping cues. ([#74793](https://github.com/anomalyco/opencode/pull/74793), [#74804](https://github.com/anomalyco/opencode/pull/74804))
> **Core**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(core): keep a generated title when other session events commit be…](https://github.com/anomalyco/opencode/commit/06328addb5567358c273e1f2ce210fb055a8acc0) | opencodejr[bot] |
| 2026-12-30 | [fix(cli-rs): scroll the always-allow permission patterns instead of c…](https://github.com/anomalyco/opencode/commit/eec51c08a96cd48ecbae793e6b07a4f8c244e3d1) | opencodejr[bot] |
| 2026-12-30 | [fix(tui): read the plugin client from the host on each access (#77165)](https://github.com/anomalyco/opencode/commit/c91bb63ef7d24e8e7d3294a13e3397a69dac4b6a) | opencodejr[bot] |
| 2026-12-30 | [fix(core): bound PDF object nesting in Pdf.needsPassword (#77142)](https://github.com/anomalyco/opencode/commit/246ffd247c746144ee941121bc39d791e54224bf) | opencodejr[bot] |
| 2026-12-30 | [fix(site): let long changelog PR ref runs wrap in Firefox (#73493)](https://github.com/anomalyco/opencode/commit/986af97be0e50167925c806b8f62406b963f05cb) | opencodejr[bot] |
| 2026-12-30 | [fix(desktop): hide Allow always on unsavable permission notifications…](https://github.com/anomalyco/opencode/commit/8bbf65c9992a07bd24ac99d7e7c4733f7e76c2bf) | Hona |
| 2026-12-30 | [fix(core): match snapshot stores to the project's git object format (…](https://github.com/anomalyco/opencode/commit/141ffcd24eaf419f6cb01a804a315fe9d37dbcc1) | opencodejr[bot] |
| 2026-12-30 | [fix(core): install a plugin update once when locations overlap (#68757)](https://github.com/anomalyco/opencode/commit/071d9c379383e49871efabaa1c66d4fd907067fd) | opencodejr[bot] |
| 2026-12-30 | [fix(core): discover models from vLLM's Rust frontend (#69090)](https://github.com/anomalyco/opencode/commit/6a832fb957350452ea734f69ae61d91d1db2fa76) | opencodejr[bot] |
| 2026-12-30 | [fix(desktop): enable double-click inline rename in Recent sidebar (#7…](https://github.com/anomalyco/opencode/commit/23bd18583b7c0027df08508049cd19f41c2a7391) | Hona |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
