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
| ⭐ **Stars** | 235.5k |
| 🍴 **Forks** | 32.5k |
| 🐞 **Open issues + PRs** | [4.7k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 46% · TypeScript 31% · MDX 20% · JavaScript 2% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7) — 2026-12-22 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1062.9 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [cli-rs-v0.1.0-preview.8](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.8) — opencode-native 0.1.0-preview.8 _(pre-release)_
<sub>2026-12-22 · today</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.7**
> - **Inline running scripts & code viewer in `Subagents`:** running Code Mode scripts now appear inline under their owning session in the `Subagents` popup (open by default with `agent()` children nested underneath and foldable with `space`). Pressing `Enter` on a running script opens the full `execute` code viewer (`Esc` returns to the popup), `ctrl+d` confirms before stopping a script with active child agents below it, open idle `agent.start()` workers stay visible in `Active`, and working subagents at depth ≥ 2 are discovered reliably.
> - **Held subagent tracking & parity updates:** keeps held `subagent_join` subagent jobs active across child execution end until `experimental.job.updated` settles them, deprecates the stale `model.dialog.usage` keybind, and updates generated flags and types for shipped named LiteLLM gateways.
> - **Bundled server:** `opencode 2.6.7` (up from `2.6.6` in `0.1.0-preview.7`).
> …

### [v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7)
<sub>2026-12-22 · yesterday</sub>

> **Highlights**
> - **Persistent mode on more models**: The `Persistent` variant is now available on Responses API models that support it, keeping the agent working through a task to a verified result. ([#74258](https://github.com/anomalyco/opencode/pull/74258))
> - **Export sessions as Markdown**: Export full transcripts as Markdown or JSON from the `Export` menu or command palette on Desktop and OpenCode Web. ([#74448](https://github.com/anomalyco/opencode/pull/74448))
> - **Inline HTML previews**: Preview local HTML files right inside `Files` instead of leaving the panel, with live CSS, JS, assets, and links on Desktop. ([#72714](https://github.com/anomalyco/opencode/pull/72714))
> - **Screen-reader mode**: Choose `Auto`, `On`, or `Off` under `Settings → Appearance → Screen reader` for native browse mode and thinking or stopping cues. ([#74793](https://github.com/anomalyco/opencode/pull/74793), [#74804](https://github.com/anomalyco/opencode/pull/74804))
> **Core**
> …

### [cli-rs-v0.1.0-preview.7](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.7) — opencode-native 0.1.0-preview.7 _(pre-release)_
<sub>2026-12-21 · yesterday</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.6**
> - **Quiet transcript & `Living 3×3` activity indicator:** `Low` verbosity is now Quiet — a prose-first transcript with a single live activity line while work runs, a scrolled-away pill in the footer and child strip, and `<leader>d` to reveal hidden work and full turn footers (`Medium` and `High` shift by one level; compaction summaries are collapsible by default). Adds the single-cell Kitty graphics `Living 3×3` spinner on Ghostty, kitty `>= 0.28`, and tmux passthrough, with Braille fallback elsewhere and a `terminal.spinner` (`auto` / `braille`) opt-out under **Settings → Terminal → Spinner**.
> - **Subagents, background jobs & telemetry:** counts working subagents at any depth (`N agents`), streamlines popup rows (drops `</> Script` wrappers, fold triangles, and right-side spinners while keeping each row's clock and spend), adds running image and video jobs with live progress to the composer `Jobs` tab, and shows prompt cache hit rate and subagent spend in the indicator hover tooltip and sidebar (keeping both out of the inline prompt footer).
> - **Navigation, clipboard & completions:** adds `primary` and `both` modes to `terminal.copy` (default `both` on Linux, via OSC 52 `p`), `Ctrl+Shift+P`/`Super+K` palette aliases and `Super+Alt+[/]` message stepping, nested file completion in configured references, immediate-open session Timeline with background history loading, a delayed startup loading overlay for `--continue`, per-server session tabs, shared prompt stash, and OSC 7501 unread status reporting.
> …

### [v2.6.6](https://github.com/anomalyco/opencode/releases/tag/v2.6.6)
<sub>2026-12-20 · 3d ago</sub>

> **Highlights**
> - **GUI plugins on Web and remote servers**: Experimental GUI plugins now work in OpenCode Web and with remote servers in Desktop, isolated per server while your host server's plugins stay loaded. ([#73679](https://github.com/anomalyco/opencode/pull/73679), [#73713](https://github.com/anomalyco/opencode/pull/73713))
> - **Refined sidebar headers and grouping**: Collapsible **Pinned** and **Projects** headers, indented rows with a subtle guide rail, cleaner headers without inline chevrons, and **Show on row** shortened to **Show**. ([#73717](https://github.com/anomalyco/opencode/pull/73717))
> - **Infinite scroll in the Media panel**: Browse large sessions in one continuous list instead of clicking Newer and Older. Pages load as you scroll and stay cached when you scroll back up. ([#73639](https://github.com/anomalyco/opencode/pull/73639))
> **Core**
> **Improvements**
> …

### [v2.6.5](https://github.com/anomalyco/opencode/releases/tag/v2.6.5)
<sub>2026-12-19 · 3d ago</sub>

> **Highlights**
> - **Configurable Prompt Shortcuts**: In **Settings › Shortcuts › Prompt**, you can rebind all five send and newline actions, including using `Mod+Enter` to send and `Enter` for a newline. ([#73023](https://github.com/anomalyco/opencode/pull/73023))
> - **Project Sidebar Actions**: Hover a project group’s header to start a session in that project, or right-click it for bulk actions such as marking sessions read, hiding them, or closing tabs. ([#72958](https://github.com/anomalyco/opencode/pull/72958))
> - **Full-Width File Previews**: Use the new **Full width** toolbar button in rendered Markdown and HTML previews to fill the file panel; your choice persists across restarts. ([#72826](https://github.com/anomalyco/opencode/pull/72826))
> - **Gemini Helium by Default**: New Google AI plan sessions and native TUI sign-ins now select Gemini Helium at `high` effort by default, while preserving your configured default. ([#73058](https://github.com/anomalyco/opencode/pull/73058))
> **Core**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [feat(cli-rs): wire in-TUI updater, unified upgrade delegation, and Wi…](https://github.com/anomalyco/opencode/commit/0ba8cb07adf79ac1efe4325ba65aa33279d6b28e) | simonklee |
| 2026-12-23 | [fix(cli-rs): fix Windows test and PATH lookup failures from check-cli…](https://github.com/anomalyco/opencode/commit/f84772902995142eea927ae5fc05282dc5ab91fe) | simonklee |
| 2026-12-23 | [fix(core): match absolute path rules against relative file resources …](https://github.com/anomalyco/opencode/commit/4abc48888704d1ee85360c3edaae51b3cdf97eb3) | neriousy |
| 2026-12-23 | [fix(core): retry MCP connects on Node fetch failures that carry their…](https://github.com/anomalyco/opencode/commit/a258b4aceb3fbf8db1320445545d0a7ebd911a4b) | opencodejr[bot] |
| 2026-12-23 | [chore(cli-rs): align check-cli-rs with check-test and wire release ga…](https://github.com/anomalyco/opencode/commit/346f1674dc9eb674dc0a2b46c37c2713d7dd4ee4) | simonklee |
| 2026-12-23 | [fix(desktop): keep the launching terminal's identity out of integrate…](https://github.com/anomalyco/opencode/commit/fa417c6cd474e4f5eb7d2c7c42643457fa41cf74) | opencodejr[bot] |
| 2026-12-23 | [fix(site): stop a malformed URL fragment from breaking docs search (#…](https://github.com/anomalyco/opencode/commit/febfd09fe5fc8f0a77197437c03b2e48eacb5cb2) | opencodejr[bot] |
| 2026-12-23 | [fix(tui): scroll a full page on page up/down and half a page on half-…](https://github.com/anomalyco/opencode/commit/2c56953546d5a2d3d35c07d8f2d2a496a7e42640) | opencodejr[bot] |
| 2026-12-23 | [fix(core): treat command arguments as text, not shell blocks (#69806)](https://github.com/anomalyco/opencode/commit/1d5b54dd6c4cd48827d7484fcb0caa46fa4ac6f9) | opencodejr[bot] |
| 2026-12-23 | [fix(cli): honor OPENCODE_EXPERIMENTAL_DISABLE_FILEWATCHER (#69915)](https://github.com/anomalyco/opencode/commit/f5cf0140b8fe55a88fd940670d81c0954d22863d) | opencodejr[bot] |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
