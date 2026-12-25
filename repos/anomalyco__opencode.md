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
| ⭐ **Stars** | 236.2k |
| 🍴 **Forks** | 32.6k |
| 🐞 **Open issues + PRs** | [4.0k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 46% · TypeScript 31% · MDX 20% · JavaScript 2% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7) — 2026-12-22 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1074.1 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [cli-rs-v0.1.0-preview.9](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.9) — opencode-native 0.1.0-preview.9 _(pre-release)_
<sub>2026-12-23 · yesterday</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64 and run the full test suite on Linux and Windows in CI. The macOS, Windows and Linux arm64/musl downloads are built and signed/verified in CI, but we have not interactively tested every platform yet. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.8**
> - **New release targets (8 platforms total):** adds static Linux musl builds (`x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl` for Alpine/musl systems) and signed Windows ARM64 (`aarch64-pc-windows-msvc`).
> - **Media viewer, plugins & slash commands:** backs the media viewer gallery lazily with the server's `session_asset` index (with `503`/`404` fallback on older servers), caches script plugin `models`/`providers`/`sessions`/`tabs` read snapshots and fixes `host.sessions()` returning empty for script plugins, adds the `/restart` slash command, and honors `NODE_EXTRA_CA_CERTS` in the API TLS trust store.
> - **TUI, Mini & ACP parity:** full-page `PageUp`/`PageDown` and half-page scrolling, attaching skills typed directly as `@skill-id` without opening the popup, keeping background subagent activity summaries active while their child runs, stopping pending prompts left by failed runs from keeping tabs busy, hiding staged revert prompts in the fork dialog, applying only the newest queued TUI config save, preserving Mini's active file search when editing `#line` ranges, and preserving verbatim ACP slash-command arguments plus permission hook reasons.
> …

### [cli-rs-v0.1.0-preview.8](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.8) — opencode-native 0.1.0-preview.8 _(pre-release)_
<sub>2026-12-22 · 2d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.7**
> - **Inline running scripts & code viewer in `Subagents`:** running Code Mode scripts now appear inline under their owning session in the `Subagents` popup (open by default with `agent()` children nested underneath and foldable with `space`). Pressing `Enter` on a running script opens the full `execute` code viewer (`Esc` returns to the popup), `ctrl+d` confirms before stopping a script with active child agents below it, open idle `agent.start()` workers stay visible in `Active`, and working subagents at depth ≥ 2 are discovered reliably.
> - **Held subagent tracking & parity updates:** keeps held `subagent_join` subagent jobs active across child execution end until `experimental.job.updated` settles them, deprecates the stale `model.dialog.usage` keybind, and updates generated flags and types for shipped named LiteLLM gateways.
> - **Bundled server:** `opencode 2.6.7` (up from `2.6.6` in `0.1.0-preview.7`).
> …

### [v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7)
<sub>2026-12-22 · 3d ago</sub>

> **Highlights**
> - **Persistent mode on more models**: The `Persistent` variant is now available on Responses API models that support it, keeping the agent working through a task to a verified result. ([#74258](https://github.com/anomalyco/opencode/pull/74258))
> - **Export sessions as Markdown**: Export full transcripts as Markdown or JSON from the `Export` menu or command palette on Desktop and OpenCode Web. ([#74448](https://github.com/anomalyco/opencode/pull/74448))
> - **Inline HTML previews**: Preview local HTML files right inside `Files` instead of leaving the panel, with live CSS, JS, assets, and links on Desktop. ([#72714](https://github.com/anomalyco/opencode/pull/72714))
> - **Screen-reader mode**: Choose `Auto`, `On`, or `Off` under `Settings → Appearance → Screen reader` for native browse mode and thinking or stopping cues. ([#74793](https://github.com/anomalyco/opencode/pull/74793), [#74804](https://github.com/anomalyco/opencode/pull/74804))
> **Core**
> …

### [cli-rs-v0.1.0-preview.7](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.7) — opencode-native 0.1.0-preview.7 _(pre-release)_
<sub>2026-12-21 · 3d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.6**
> - **Quiet transcript & `Living 3×3` activity indicator:** `Low` verbosity is now Quiet — a prose-first transcript with a single live activity line while work runs, a scrolled-away pill in the footer and child strip, and `<leader>d` to reveal hidden work and full turn footers (`Medium` and `High` shift by one level; compaction summaries are collapsible by default). Adds the single-cell Kitty graphics `Living 3×3` spinner on Ghostty, kitty `>= 0.28`, and tmux passthrough, with Braille fallback elsewhere and a `terminal.spinner` (`auto` / `braille`) opt-out under **Settings → Terminal → Spinner**.
> - **Subagents, background jobs & telemetry:** counts working subagents at any depth (`N agents`), streamlines popup rows (drops `</> Script` wrappers, fold triangles, and right-side spinners while keeping each row's clock and spend), adds running image and video jobs with live progress to the composer `Jobs` tab, and shows prompt cache hit rate and subagent spend in the indicator hover tooltip and sidebar (keeping both out of the inline prompt footer).
> - **Navigation, clipboard & completions:** adds `primary` and `both` modes to `terminal.copy` (default `both` on Linux, via OSC 52 `p`), `Ctrl+Shift+P`/`Super+K` palette aliases and `Super+Alt+[/]` message stepping, nested file completion in configured references, immediate-open session Timeline with background history loading, a delayed startup loading overlay for `--continue`, per-server session tabs, shared prompt stash, and OSC 7501 unread status reporting.
> …

### [v2.6.6](https://github.com/anomalyco/opencode/releases/tag/v2.6.6)
<sub>2026-12-20 · 5d ago</sub>

> **Highlights**
> - **GUI plugins on Web and remote servers**: Experimental GUI plugins now work in OpenCode Web and with remote servers in Desktop, isolated per server while your host server's plugins stay loaded. ([#73679](https://github.com/anomalyco/opencode/pull/73679), [#73713](https://github.com/anomalyco/opencode/pull/73713))
> - **Refined sidebar headers and grouping**: Collapsible **Pinned** and **Projects** headers, indented rows with a subtle guide rail, cleaner headers without inline chevrons, and **Show on row** shortened to **Show**. ([#73717](https://github.com/anomalyco/opencode/pull/73717))
> - **Infinite scroll in the Media panel**: Browse large sessions in one continuous list instead of clicking Newer and Older. Pages load as you scroll and stay cached when you scroll back up. ([#73639](https://github.com/anomalyco/opencode/pull/73639))
> **Core**
> **Improvements**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [fix(core): read only recent user messages for trigger compaction (#76…](https://github.com/anomalyco/opencode/commit/cb809c34099e2242d71ac6196bf372b024f5506b) | opencodejr[bot] |
| 2026-12-25 | [fix(desktop): keep readable prose aligned and tighten table detection…](https://github.com/anomalyco/opencode/commit/2b6fbdf18b0f65b3a5026aebc717a3bf419064fa) | neriousy |
| 2026-12-25 | [fix(desktop): scale Ctrl+wheel zoom immediately per notch (#76146)](https://github.com/anomalyco/opencode/commit/bd20c389414c3eca26dcaf7583e6701df2bf8e6b) | neriousy |
| 2026-12-25 | [fix(pty): keep the program's cursor shape in terminal checkpoints (#7…](https://github.com/anomalyco/opencode/commit/ed1e84abcafeac695685ce6f9a42bbbdd42ead4b) | opencodejr[bot] |
| 2026-12-25 | [fix(process-daemon): SIGKILL a PTY child that survives the SIGHUP of …](https://github.com/anomalyco/opencode/commit/371df757f506a14f817f5ff2ebb46105b1ab7d3d) | opencodejr[bot] |
| 2026-12-25 | [fix(util): respect case-insensitive environment overrides on Windows …](https://github.com/anomalyco/opencode/commit/674e1301b3acca1885ec9994291db50188ea75ca) | Rishav5505 |
| 2026-12-25 | [fix(tui): hide a disposed plugin slot in the native sidebar (#75893)](https://github.com/anomalyco/opencode/commit/68c4a66a44749c7f3014bfa0b3a4584fbde8f6a3) | opencodejr[bot] |
| 2026-12-25 | [fix(desktop): bring back a section with no open tabs on Add to sectio…](https://github.com/anomalyco/opencode/commit/fe8458b1c53105c8a0808ca148994026a1775201) | opencodejr[bot] |
| 2026-12-25 | [fix(core): skip native compactions from another credential when bound…](https://github.com/anomalyco/opencode/commit/95d80be0d60353cf0d5650cbadd5b6f21e47bfe5) | opencodejr[bot] |
| 2026-12-25 | [fix(desktop): show maker logos for MiMo, Muse, Nemotron and other mod…](https://github.com/anomalyco/opencode/commit/18f2f6ebb6baee400ad564185ceab92e6400ec3b) | opencodejr[bot] |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
