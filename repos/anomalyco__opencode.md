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
| ⭐ **Stars** | 238.8k |
| 🍴 **Forks** | 33.2k |
| 🐞 **Open issues + PRs** | [3.9k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 46% · TypeScript 31% · MDX 19% · JavaScript 2% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0) — 2026-12-29 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1098.0 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [cli-rs-v0.1.0-preview.12](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.12) — opencode-native 0.1.0-preview.12 _(pre-release)_
<sub>2027-01-01 · today</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.11**
> - **Sign-in & OpenCode Go:** finishes sign-in without waiting for usage limits to reload, bounds the post-login account label lookup so `auth login` does not hang, and offers model selection when OpenCode Go is active without an eligible model.
> - **TUI:** renders `generate_text`, `generate_image`, `generate_video` (including `generate.*`), and `classify` calls natively (both direct and inside `execute`), skips leading `@input` heredocs in `execute` script previews, keeps the saved sidebar preference when opening or closing the narrow-terminal overlay, and resolves `@` file-reference symlinks by target type.
> - **Device pairing (experimental):** replaces the experimental `machine` subcommand with `device` (matching TypeScript's `list` columns and details, `remove` warnings and interactive confirmation prompt, `update` filtering including linked desktop workers, and policy/conflict errors) and supports four-word pairing codes (plus `words` responses and bold code text) in `pair` and the TUI Pair dialog. Note: `device` and four-word codes require a newer `dev`/upcoming server with `/api/experimental/device`; standard URL/QR pairing continues to work with the bundled `opencode 2.7.0`.
> …

### [cli-rs-v0.1.0-preview.11](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.11) — opencode-native 0.1.0-preview.11 _(pre-release)_
<sub>2026-12-30 · 2d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.10**
> - **Sign-in, onboarding & OpenCode Go:** improves the OpenCode connect picker and device auth flow (search keywords, `Recommended` OAuth badge, console API-key link, automatic browser open outside SSH/headless Linux, `opencode-tui` surface `client_id`, and ignoring MCP/errored connections when checking for a connected provider), adds the Claude Agent setup dialog and readiness check, adds a signed-out `/connect` tip on Home, `· Free` and clickable model labels in prompt metadata, a `sign in` action in `/usage`, updated `Free usage limit reached` and balance copy, and fixes the Go upsell checkout race with waiting/polling states, retry, and tagged Console links.
> - **TUI & side-thread compatibility:** shows finished reply text while tools in the same step are still running, lets you revert messages while keeping file changes, scrolls always-allow permission patterns instead of collapsing them, formats `opencode_api` and `handoff` permissions (showing the handoff message), titles stash entries by their first nonblank line, keeps UI storage in memory when the storage directory cannot be created, accepts `/side` as an alias for `/btw`, and keeps server-created `/btw` side threads out of session lists, `/open`, and pins while sharing the main tab and trimming copied parent history.
> - **CLI, service & plugins:** unhides `opencode login` and improves `auth` discoverability and output (`console`/`zen`/`go` aliases, credential labels, `active` and `re-auth required` markers, browser-open fallback warning), keeps secret flag values out of logs, keeps a retried step's partial text out of `run` output, honors explicit `--title` when `run` forks a session, fails instead of printing a partial catalog when plugins time out loading, picks `stats` number units after rounding, sends the update-check `User-Agent` only to `opencode.ai`, times out when the standalone server never reports readiness, gives the Windows background service a hidden console, and resolves/reloads local TUI plugins cleanly through symlinked directories and retargeted links.
> …

### [v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0)
<sub>2026-12-29 · 4d ago</sub>

> **Highlights**
> - **Call OpenCode from Code Mode**: Scripts can now call allowlisted OpenCode API routes with `fetch("opencode:///api/...")`, controlled by the new `opencode_api` permission. ([#76688](https://github.com/anomalyco/opencode/pull/76688), [#76081](https://github.com/anomalyco/opencode/pull/76081), [#77067](https://github.com/anomalyco/opencode/pull/77067), [#77072](https://github.com/anomalyco/opencode/pull/77072))
> - **Web fetching moves into Code Mode**: Replaced the standalone `webfetch` tool with `fetch()` inside Code Mode, still gated by the `webfetch` permission, and enabled `execute` on `explore` by default. ([#75741](https://github.com/anomalyco/opencode/pull/75741), [#75480](https://github.com/anomalyco/opencode/pull/75480), [#77063](https://github.com/anomalyco/opencode/pull/77063))
> - **Subagents and background jobs stay in sync**: Subagents now wait for their background work before reporting, `persistent: true` keeps servers running, and compaction checkpoints retain subagents and active jobs. ([#75744](https://github.com/anomalyco/opencode/pull/75744), [#75467](https://github.com/anomalyco/opencode/pull/75467))
> - **Cleaner Markdown tables on Desktop**: Tables now use balanced column sizing, break out of narrow prose columns with soft edge fades, and reflow live as you resize panes. ([#75195](https://github.com/anomalyco/opencode/pull/75195), [#76767](https://github.com/anomalyco/opencode/pull/76767), [#77029](https://github.com/anomalyco/opencode/pull/77029))
> **Upgrade notes**
> …

### [cli-rs-v0.1.0-preview.10](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.10) — opencode-native 0.1.0-preview.10 _(pre-release)_
<sub>2026-12-26 · 7d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.9**
> - **Plugins & TUI:** expands `~/` (and `~\`) in global `opencode.json` / `opencode.jsonc` plugin paths so user-configured local plugins are recognized without prompting for project-plugin approval, hides disposed plugin slots in the sidebar, matches Google AI Ultra plan when searching `antigravity`, `agy`, or `gemini`, and updates the `/usage` dialog placeholder to `Search limits`.
> - **CLI, service & ACP:** appends a trailing newline to `opencode api` output only when stdout is a terminal (keeping piped or redirected output byte-for-byte), falls back to asking the running service for its PID when the Linux process start-time check fails, and forwards ACP text and reasoning that arrive only in `ended` events.
> - **Generated API & flag sync:** updates generated types, plugin declarations, and flags for `subagent_join`, uncapped Code Mode shell timeouts, MCP event poll delivery docs, voice token `expiresAt` docs, and removal of `no_project` / `location.scratch`.
> …

### [cli-rs-v0.1.0-preview.9](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.9) — opencode-native 0.1.0-preview.9 _(pre-release)_
<sub>2026-12-23 · 9d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.8**
> - **New release targets (8 platforms total):** adds static Linux musl builds (`x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl` for Alpine/musl systems) and signed Windows ARM64 (`aarch64-pc-windows-msvc`).
> - **Media viewer, plugins & slash commands:** backs the media viewer gallery lazily with the server's `session_asset` index (with `503`/`404` fallback on older servers), caches script plugin `models`/`providers`/`sessions`/`tabs` read snapshots and fixes `host.sessions()` returning empty for script plugins, adds the `/restart` slash command, and honors `NODE_EXTRA_CA_CERTS` in the API TLS trust store.
> - **TUI, Mini & ACP parity:** full-page `PageUp`/`PageDown` and half-page scrolling, attaching skills typed directly as `@skill-id` without opening the popup, keeping background subagent activity summaries active while their child runs, stopping pending prompts left by failed runs from keeping tabs busy, hiding staged revert prompts in the fork dialog, applying only the newest queued TUI config save, preserving Mini's active file search when editing `#line` ranges, and preserving verbatim ACP slash-command arguments plus permission hook reasons.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [feat(desktop): add terminal font size and line height settings (#78204)](https://github.com/anomalyco/opencode/commit/47172f6fcebd04c282eb96129657e99b3de056f0) | neriousy |
| 2027-01-02 | [fix(core): refresh stale snapshot alternates on reuse (#78230)](https://github.com/anomalyco/opencode/commit/976f08a85359106de2994f9c05cdee3654c6fffd) | rekram1-node |
| 2027-01-02 | [fix(cli-rs): trim and ignore blank OTEL service env vars (#78085)](https://github.com/anomalyco/opencode/commit/657bf3e1f281431090fb1e530d97c7e5f5b42f3c) | simonklee |
| 2027-01-02 | [test(cli-rs): update invalid-config parity scenario for link rename (…](https://github.com/anomalyco/opencode/commit/8be474fe5ac575c1d9a0b92f7b115d7887469f8f) | simonklee |
| 2027-01-02 | [chore: update nix hashes (#78202)](https://github.com/anomalyco/opencode/commit/3d460e63a2454e5037f830c89d29cc3ed770cf2d) | github-actions[bot] |
| 2027-01-02 | [fix(cli): only preview files inside the workspace in ACP permission a…](https://github.com/anomalyco/opencode/commit/fbb146572d305de93bcabd2b3c632287f8703e25) | opencodejr[bot] |
| 2027-01-02 | [fix(core): save a rotated OAuth token when the process shuts down (#7…](https://github.com/anomalyco/opencode/commit/76786310091bf6fc5626dc259bf4649b1bf9af3c) | opencodejr[bot] |
| 2027-01-02 | [fix(core): store an agent selection that matches the last reply (#77657)](https://github.com/anomalyco/opencode/commit/9cd1d9e7a9f24de9f916a3d079e6c0740ef53f3f) | opencodejr[bot] |
| 2027-01-02 | [fix(acp): remove MCP servers a session load or resume no longer suppl…](https://github.com/anomalyco/opencode/commit/0bacdac51ae0a0e62ba10c39cece4395450bb2f6) | opencodejr[bot] |
| 2027-01-02 | [fix(cli): revoke ACP grants for symlinked additional directories (#77…](https://github.com/anomalyco/opencode/commit/32c6014f65d9683568c9f14391ab9db21af31f61) | opencodejr[bot] |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
