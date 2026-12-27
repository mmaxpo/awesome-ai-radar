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
| ⭐ **Stars** | 236.7k |
| 🍴 **Forks** | 32.8k |
| 🐞 **Open issues + PRs** | [3.9k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 46% · TypeScript 31% · MDX 19% · JavaScript 2% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7) — 2026-12-22 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1083.6 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [cli-rs-v0.1.0-preview.10](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.10) — opencode-native 0.1.0-preview.10 _(pre-release)_
<sub>2026-12-26 · today</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.9**
> - **Plugins & TUI:** expands `~/` (and `~\`) in global `opencode.json` / `opencode.jsonc` plugin paths so user-configured local plugins are recognized without prompting for project-plugin approval, hides disposed plugin slots in the sidebar, matches Google AI Ultra plan when searching `antigravity`, `agy`, or `gemini`, and updates the `/usage` dialog placeholder to `Search limits`.
> - **CLI, service & ACP:** appends a trailing newline to `opencode api` output only when stdout is a terminal (keeping piped or redirected output byte-for-byte), falls back to asking the running service for its PID when the Linux process start-time check fails, and forwards ACP text and reasoning that arrive only in `ended` events.
> - **Generated API & flag sync:** updates generated types, plugin declarations, and flags for `subagent_join`, uncapped Code Mode shell timeouts, MCP event poll delivery docs, voice token `expiresAt` docs, and removal of `no_project` / `location.scratch`.
> …

### [cli-rs-v0.1.0-preview.9](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.9) — opencode-native 0.1.0-preview.9 _(pre-release)_
<sub>2026-12-23 · 3d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.8**
> - **New release targets (8 platforms total):** adds static Linux musl builds (`x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl` for Alpine/musl systems) and signed Windows ARM64 (`aarch64-pc-windows-msvc`).
> - **Media viewer, plugins & slash commands:** backs the media viewer gallery lazily with the server's `session_asset` index (with `503`/`404` fallback on older servers), caches script plugin `models`/`providers`/`sessions`/`tabs` read snapshots and fixes `host.sessions()` returning empty for script plugins, adds the `/restart` slash command, and honors `NODE_EXTRA_CA_CERTS` in the API TLS trust store.
> - **TUI, Mini & ACP parity:** full-page `PageUp`/`PageDown` and half-page scrolling, attaching skills typed directly as `@skill-id` without opening the popup, keeping background subagent activity summaries active while their child runs, stopping pending prompts left by failed runs from keeping tabs busy, hiding staged revert prompts in the fork dialog, applying only the newest queued TUI config save, preserving Mini's active file search when editing `#line` ranges, and preserving verbatim ACP slash-command arguments plus permission hook reasons.
> …

### [cli-rs-v0.1.0-preview.8](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.8) — opencode-native 0.1.0-preview.8 _(pre-release)_
<sub>2026-12-22 · 4d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.7**
> - **Inline running scripts & code viewer in `Subagents`:** running Code Mode scripts now appear inline under their owning session in the `Subagents` popup (open by default with `agent()` children nested underneath and foldable with `space`). Pressing `Enter` on a running script opens the full `execute` code viewer (`Esc` returns to the popup), `ctrl+d` confirms before stopping a script with active child agents below it, open idle `agent.start()` workers stay visible in `Active`, and working subagents at depth ≥ 2 are discovered reliably.
> - **Held subagent tracking & parity updates:** keeps held `subagent_join` subagent jobs active across child execution end until `experimental.job.updated` settles them, deprecates the stale `model.dialog.usage` keybind, and updates generated flags and types for shipped named LiteLLM gateways.
> - **Bundled server:** `opencode 2.6.7` (up from `2.6.6` in `0.1.0-preview.7`).
> …

### [v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7)
<sub>2026-12-22 · 5d ago</sub>

> **Highlights**
> - **Persistent mode on more models**: The `Persistent` variant is now available on Responses API models that support it, keeping the agent working through a task to a verified result. ([#74258](https://github.com/anomalyco/opencode/pull/74258))
> - **Export sessions as Markdown**: Export full transcripts as Markdown or JSON from the `Export` menu or command palette on Desktop and OpenCode Web. ([#74448](https://github.com/anomalyco/opencode/pull/74448))
> - **Inline HTML previews**: Preview local HTML files right inside `Files` instead of leaving the panel, with live CSS, JS, assets, and links on Desktop. ([#72714](https://github.com/anomalyco/opencode/pull/72714))
> - **Screen-reader mode**: Choose `Auto`, `On`, or `Off` under `Settings → Appearance → Screen reader` for native browse mode and thinking or stopping cues. ([#74793](https://github.com/anomalyco/opencode/pull/74793), [#74804](https://github.com/anomalyco/opencode/pull/74804))
> **Core**
> …

### [cli-rs-v0.1.0-preview.7](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.7) — opencode-native 0.1.0-preview.7 _(pre-release)_
<sub>2026-12-21 · 5d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.6**
> - **Quiet transcript & `Living 3×3` activity indicator:** `Low` verbosity is now Quiet — a prose-first transcript with a single live activity line while work runs, a scrolled-away pill in the footer and child strip, and `<leader>d` to reveal hidden work and full turn footers (`Medium` and `High` shift by one level; compaction summaries are collapsible by default). Adds the single-cell Kitty graphics `Living 3×3` spinner on Ghostty, kitty `>= 0.28`, and tmux passthrough, with Braille fallback elsewhere and a `terminal.spinner` (`auto` / `braille`) opt-out under **Settings → Terminal → Spinner**.
> - **Subagents, background jobs & telemetry:** counts working subagents at any depth (`N agents`), streamlines popup rows (drops `</> Script` wrappers, fold triangles, and right-side spinners while keeping each row's clock and spend), adds running image and video jobs with live progress to the composer `Jobs` tab, and shows prompt cache hit rate and subagent spend in the indicator hover tooltip and sidebar (keeping both out of the inline prompt footer).
> - **Navigation, clipboard & completions:** adds `primary` and `both` modes to `terminal.copy` (default `both` on Linux, via OSC 52 `p`), `Ctrl+Shift+P`/`Super+K` palette aliases and `Super+Alt+[/]` message stepping, nested file completion in configured references, immediate-open session Timeline with background history loading, a delayed startup loading overlay for `--continue`, per-server session tabs, shared prompt stash, and OSC 7501 unread status reporting.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [fix(cli): install a TUI plugin with no completed install on plugin up…](https://github.com/anomalyco/opencode/commit/e14884beeebbecff74194ec7bd68c637e8d2bcb7) | opencodejr[bot] |
| 2026-12-27 | [fix(core): log failed session title generation (#71829)](https://github.com/anomalyco/opencode/commit/54fe816bffbf9c9ca9313c838850552b2c350488) | opencodejr[bot] |
| 2026-12-27 | [fix(desktop): do not park web streams on unverified navigator.onLine …](https://github.com/anomalyco/opencode/commit/b74329e37c86c198bdbd56ef34b79eabcf16c27f) | Hona |
| 2026-12-27 | [fix(tui): render math in the /btw dialog and reasoning blocks (#71493)](https://github.com/anomalyco/opencode/commit/39d1e45910ff4208600bcd1ccac39a104b0ee893) | opencodejr[bot] |
| 2026-12-27 | [fix(core): settle tool calls whose result metadata contains undefined…](https://github.com/anomalyco/opencode/commit/99ba3b9f95e19907a32a5cb897a7a35335d1753f) | opencodejr[bot] |
| 2026-12-27 | [fix(tui): add Claude Agent setup step and wait for check (#76361)](https://github.com/anomalyco/opencode/commit/905dbb44381c3f18dff2703e44dc64f545e04b2e) | neriousy |
| 2026-12-27 | [fix(core): watch external targets of symlinked config files (#68904)](https://github.com/anomalyco/opencode/commit/6533d2ee8585da877409036437a2061192887cde) | opencodejr[bot] |
| 2026-12-27 | [fix(core): retry stdio protocol negotiation (#70483)](https://github.com/anomalyco/opencode/commit/5dc83574deeb49785a4afafb1b350a268b852b58) | rekram1-node |
| 2026-12-27 | [fix(acp): report the default agent's pinned model variant for new ses…](https://github.com/anomalyco/opencode/commit/e80852923c7100e0f845af60b4cbf7845d042dd8) | opencodejr[bot] |
| 2026-12-27 | [fix(core): stop Claude Agent synthetic placeholder replies (#76363)](https://github.com/anomalyco/opencode/commit/992220e63236f3757dd46551d83321c7331135f7) | neriousy |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
