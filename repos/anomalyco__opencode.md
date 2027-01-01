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
| ⭐ **Stars** | 238.5k |
| 🍴 **Forks** | 33.1k |
| 🐞 **Open issues + PRs** | [3.8k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 46% · TypeScript 31% · MDX 19% · JavaScript 1% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) — 2026-12-29 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1098.4 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [cli-rs-v0.1.0-preview.11](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.11) — opencode-native 0.1.0-preview.11 _(pre-release)_
<sub>2026-12-30 · yesterday</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.10**
> - **Sign-in, onboarding & OpenCode Go:** improves the OpenCode connect picker and device auth flow (search keywords, `Recommended` OAuth badge, console API-key link, automatic browser open outside SSH/headless Linux, `opencode-tui` surface `client_id`, and ignoring MCP/errored connections when checking for a connected provider), adds the Claude Agent setup dialog and readiness check, adds a signed-out `/connect` tip on Home, `· Free` and clickable model labels in prompt metadata, a `sign in` action in `/usage`, updated `Free usage limit reached` and balance copy, and fixes the Go upsell checkout race with waiting/polling states, retry, and tagged Console links.
> - **TUI & side-thread compatibility:** shows finished reply text while tools in the same step are still running, lets you revert messages while keeping file changes, scrolls always-allow permission patterns instead of collapsing them, formats `opencode_api` and `handoff` permissions (showing the handoff message), titles stash entries by their first nonblank line, keeps UI storage in memory when the storage directory cannot be created, accepts `/side` as an alias for `/btw`, and keeps server-created `/btw` side threads out of session lists, `/open`, and pins while sharing the main tab and trimming copied parent history.
> - **CLI, service & plugins:** unhides `opencode login` and improves `auth` discoverability and output (`console`/`zen`/`go` aliases, credential labels, `active` and `re-auth required` markers, browser-open fallback warning), keeps secret flag values out of logs, keeps a retried step's partial text out of `run` output, honors explicit `--title` when `run` forks a session, fails instead of printing a partial catalog when plugins time out loading, picks `stats` number units after rounding, sends the update-check `User-Agent` only to `opencode.ai`, times out when the standalone server never reports readiness, gives the Windows background service a hidden console, and resolves/reloads local TUI plugins cleanly through symlinked directories and retargeted links.
> …

### [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0)
<sub>2026-12-29 · 3d ago</sub>

> **Highlights**
> - **Call OpenCode from Code Mode**: Scripts can now call allowlisted OpenCode API routes with `fetch("opencode:///api/...")`, controlled by the new `opencode_api` permission. ([#76688](https://github.com/anomalyco/opencode/pull/76688), [#76081](https://github.com/anomalyco/opencode/pull/76081), [#77067](https://github.com/anomalyco/opencode/pull/77067), [#77072](https://github.com/anomalyco/opencode/pull/77072))
> - **Web fetching moves into Code Mode**: Replaced the standalone `webfetch` tool with `fetch()` inside Code Mode, still gated by the `webfetch` permission, and enabled `execute` on `explore` by default. ([#75741](https://github.com/anomalyco/opencode/pull/75741), [#75480](https://github.com/anomalyco/opencode/pull/75480), [#77063](https://github.com/anomalyco/opencode/pull/77063))
> - **Subagents and background jobs stay in sync**: Subagents now wait for their background work before reporting, `persistent: true` keeps servers running, and compaction checkpoints retain subagents and active jobs. ([#75744](https://github.com/anomalyco/opencode/pull/75744), [#75467](https://github.com/anomalyco/opencode/pull/75467))
> - **Cleaner Markdown tables on Desktop**: Tables now use balanced column sizing, break out of narrow prose columns with soft edge fades, and reflow live as you resize panes. ([#75195](https://github.com/anomalyco/opencode/pull/75195), [#76767](https://github.com/anomalyco/opencode/pull/76767), [#77029](https://github.com/anomalyco/opencode/pull/77029))
> **Upgrade notes**
> …

### [cli-rs-v0.1.0-preview.10](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.10) — opencode-native 0.1.0-preview.10 _(pre-release)_
<sub>2026-12-26 · 6d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.9**
> - **Plugins & TUI:** expands `~/` (and `~\`) in global `opencode.json` / `opencode.jsonc` plugin paths so user-configured local plugins are recognized without prompting for project-plugin approval, hides disposed plugin slots in the sidebar, matches Google AI Ultra plan when searching `antigravity`, `agy`, or `gemini`, and updates the `/usage` dialog placeholder to `Search limits`.
> - **CLI, service & ACP:** appends a trailing newline to `opencode api` output only when stdout is a terminal (keeping piped or redirected output byte-for-byte), falls back to asking the running service for its PID when the Linux process start-time check fails, and forwards ACP text and reasoning that arrive only in `ended` events.
> - **Generated API & flag sync:** updates generated types, plugin declarations, and flags for `subagent_join`, uncapped Code Mode shell timeouts, MCP event poll delivery docs, voice token `expiresAt` docs, and removal of `no_project` / `location.scratch`.
> …

### [cli-rs-v0.1.0-preview.9](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.9) — opencode-native 0.1.0-preview.9 _(pre-release)_
<sub>2026-12-23 · 8d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.8**
> - **New release targets (8 platforms total):** adds static Linux musl builds (`x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl` for Alpine/musl systems) and signed Windows ARM64 (`aarch64-pc-windows-msvc`).
> - **Media viewer, plugins & slash commands:** backs the media viewer gallery lazily with the server's `session_asset` index (with `503`/`404` fallback on older servers), caches script plugin `models`/`providers`/`sessions`/`tabs` read snapshots and fixes `host.sessions()` returning empty for script plugins, adds the `/restart` slash command, and honors `NODE_EXTRA_CA_CERTS` in the API TLS trust store.
> - **TUI, Mini & ACP parity:** full-page `PageUp`/`PageDown` and half-page scrolling, attaching skills typed directly as `@skill-id` without opening the popup, keeping background subagent activity summaries active while their child runs, stopping pending prompts left by failed runs from keeping tabs busy, hiding staged revert prompts in the fork dialog, applying only the newest queued TUI config save, preserving Mini's active file search when editing `#line` ranges, and preserving verbatim ACP slash-command arguments plus permission hook reasons.
> …

### [cli-rs-v0.1.0-preview.8](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.8) — opencode-native 0.1.0-preview.8 _(pre-release)_
<sub>2026-12-22 · 10d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.7**
> - **Inline running scripts & code viewer in `Subagents`:** running Code Mode scripts now appear inline under their owning session in the `Subagents` popup (open by default with `agent()` children nested underneath and foldable with `space`). Pressing `Enter` on a running script opens the full `execute` code viewer (`Esc` returns to the popup), `ctrl+d` confirms before stopping a script with active child agents below it, open idle `agent.start()` workers stay visible in `Active`, and working subagents at depth ≥ 2 are discovered reliably.
> - **Held subagent tracking & parity updates:** keeps held `subagent_join` subagent jobs active across child execution end until `experimental.job.updated` settles them, deprecates the stale `model.dialog.usage` keybind, and updates generated flags and types for shipped named LiteLLM gateways.
> - **Bundled server:** `opencode 2.6.7` (up from `2.6.6` in `0.1.0-preview.7`).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [fix(server): tighten artifact view site check and skip cold location …](https://github.com/anomalyco/opencode/commit/2ecef5d18eee1d76602b6d5452fb870bbe7b99cc) | neriousy |
| 2027-01-01 | [fix(tui): keep the sidebar preference when closing the narrow overlay…](https://github.com/anomalyco/opencode/commit/1a22971a45a7438c7d0164cabd87e52be72371b0) | opencodejr[bot] |
| 2027-01-01 | [fix(cli): keep serve and run alive on SIGUSR2 (#77893)](https://github.com/anomalyco/opencode/commit/c2a7035b686115eb7d4e0176621a2a67554ec416) | opencodejr[bot] |
| 2027-01-01 | [feat(desktop): accept ui/message and ui/update-model-context from MCP…](https://github.com/anomalyco/opencode/commit/473cf45d582a5b6b58c54fce11e1543590297ca4) | neriousy |
| 2027-01-01 | [fix(core): refresh Claude Agent models when Claude Code is upgraded w…](https://github.com/anomalyco/opencode/commit/f55ebc34f64eb9ab0340426ac3bcbae61b167f08) | opencodejr[bot] |
| 2027-01-01 | [fix(desktop): sync model visibility and preferences across windows (#…](https://github.com/anomalyco/opencode/commit/192bcd8269d8714fd31f8bb91e82c71e783bf552) | Hona |
| 2027-01-01 | [fix(worker): preserve existing file mode on atomic writes (#77944)](https://github.com/anomalyco/opencode/commit/581e12159cfe9bf616429b6cf65f8aee4135d4e6) | rekram1-node |
| 2027-01-01 | [chore: update nix hashes (#77582)](https://github.com/anomalyco/opencode/commit/1ef0f63788ad88d238dcbd9dcccc24136859dd84) | github-actions[bot] |
| 2027-01-01 | [chore(ai): refresh models.dev catalogs (#77697)](https://github.com/anomalyco/opencode/commit/537c2ba9860efb9c7184da24a2fcbf1bd5cd0a15) | github-actions[bot] |
| 2027-01-01 | [fix(worker): inherit worker environment when starting processes (#77927)](https://github.com/anomalyco/opencode/commit/d2ace48764099b08451ccb6ffb7840fbfb9f26e8) | rekram1-node |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
