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
| ⭐ **Stars** | 235.2k |
| 🍴 **Forks** | 32.4k |
| 🐞 **Open issues + PRs** | [4.6k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 46% · TypeScript 31% · MDX 20% · JavaScript 2% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7) — 2026-12-22 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1062.0 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7)
<sub>2026-12-22 · today</sub>

> **Highlights**
> - **Persistent mode on more models**: The `Persistent` variant is now available on Responses API models that support it, keeping the agent working through a task to a verified result. ([#74258](https://github.com/anomalyco/opencode/pull/74258))
> - **Export sessions as Markdown**: Export full transcripts as Markdown or JSON from the `Export` menu or command palette on Desktop and OpenCode Web. ([#74448](https://github.com/anomalyco/opencode/pull/74448))
> - **Inline HTML previews**: Preview local HTML files right inside `Files` instead of leaving the panel, with live CSS, JS, assets, and links on Desktop. ([#72714](https://github.com/anomalyco/opencode/pull/72714))
> - **Screen-reader mode**: Choose `Auto`, `On`, or `Off` under `Settings → Appearance → Screen reader` for native browse mode and thinking or stopping cues. ([#74793](https://github.com/anomalyco/opencode/pull/74793), [#74804](https://github.com/anomalyco/opencode/pull/74804))
> **Core**
> …

### [cli-rs-v0.1.0-preview.7](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.7) — opencode-native 0.1.0-preview.7 _(pre-release)_
<sub>2026-12-21 · today</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.6**
> - **Quiet transcript & `Living 3×3` activity indicator:** `Low` verbosity is now Quiet — a prose-first transcript with a single live activity line while work runs, a scrolled-away pill in the footer and child strip, and `<leader>d` to reveal hidden work and full turn footers (`Medium` and `High` shift by one level; compaction summaries are collapsible by default). Adds the single-cell Kitty graphics `Living 3×3` spinner on Ghostty, kitty `>= 0.28`, and tmux passthrough, with Braille fallback elsewhere and a `terminal.spinner` (`auto` / `braille`) opt-out under **Settings → Terminal → Spinner**.
> - **Subagents, background jobs & telemetry:** counts working subagents at any depth (`N agents`), streamlines popup rows (drops `</> Script` wrappers, fold triangles, and right-side spinners while keeping each row's clock and spend), adds running image and video jobs with live progress to the composer `Jobs` tab, and shows prompt cache hit rate and subagent spend in the indicator hover tooltip and sidebar (keeping both out of the inline prompt footer).
> - **Navigation, clipboard & completions:** adds `primary` and `both` modes to `terminal.copy` (default `both` on Linux, via OSC 52 `p`), `Ctrl+Shift+P`/`Super+K` palette aliases and `Super+Alt+[/]` message stepping, nested file completion in configured references, immediate-open session Timeline with background history loading, a delayed startup loading overlay for `--continue`, per-server session tabs, shared prompt stash, and OSC 7501 unread status reporting.
> …

### [v2.6.6](https://github.com/anomalyco/opencode/releases/tag/v2.6.6)
<sub>2026-12-20 · 2d ago</sub>

> **Highlights**
> - **GUI plugins on Web and remote servers**: Experimental GUI plugins now work in OpenCode Web and with remote servers in Desktop, isolated per server while your host server's plugins stay loaded. ([#73679](https://github.com/anomalyco/opencode/pull/73679), [#73713](https://github.com/anomalyco/opencode/pull/73713))
> - **Refined sidebar headers and grouping**: Collapsible **Pinned** and **Projects** headers, indented rows with a subtle guide rail, cleaner headers without inline chevrons, and **Show on row** shortened to **Show**. ([#73717](https://github.com/anomalyco/opencode/pull/73717))
> - **Infinite scroll in the Media panel**: Browse large sessions in one continuous list instead of clicking Newer and Older. Pages load as you scroll and stay cached when you scroll back up. ([#73639](https://github.com/anomalyco/opencode/pull/73639))
> **Core**
> **Improvements**
> …

### [v2.6.5](https://github.com/anomalyco/opencode/releases/tag/v2.6.5)
<sub>2026-12-19 · 2d ago</sub>

> **Highlights**
> - **Configurable Prompt Shortcuts**: In **Settings › Shortcuts › Prompt**, you can rebind all five send and newline actions, including using `Mod+Enter` to send and `Enter` for a newline. ([#73023](https://github.com/anomalyco/opencode/pull/73023))
> - **Project Sidebar Actions**: Hover a project group’s header to start a session in that project, or right-click it for bulk actions such as marking sessions read, hiding them, or closing tabs. ([#72958](https://github.com/anomalyco/opencode/pull/72958))
> - **Full-Width File Previews**: Use the new **Full width** toolbar button in rendered Markdown and HTML previews to fill the file panel; your choice persists across restarts. ([#72826](https://github.com/anomalyco/opencode/pull/72826))
> - **Gemini Helium by Default**: New Google AI plan sessions and native TUI sign-ins now select Gemini Helium at `high` effort by default, while preserving your configured default. ([#73058](https://github.com/anomalyco/opencode/pull/73058))
> **Core**
> …

### [v2.6.4](https://github.com/anomalyco/opencode/releases/tag/v2.6.4)
<sub>2026-12-18 · 4d ago</sub>

> **Highlights**
> - **Sessions sidebar is back and consolidated**: Set it up your way: stick with top Tabs, or flip to the sidebar for a clean, ungrouped list of open tabs in your own order (or all recent sessions). Want more structure? Group open tabs by project, add shared sections, or group Recent by status (Unread, Running, Recent) with Hide — all optional. ([#72596](https://github.com/anomalyco/opencode/pull/72596))
> - **Broader browser support on Web**: OpenCode Web now works on Safari and iOS 17.4+, Firefox 112+, and Chrome/Edge 114+, bringing the web app to more desktop and mobile browsers. The unsupported-browser notice is also localized across all 62 locales. ([#72249](https://github.com/anomalyco/opencode/pull/72249), [#72396](https://github.com/anomalyco/opencode/pull/72396))
> - **Unified model picker by default**: Desktop now opens Favorites, Recent, and the model catalog together by default, retiring the experimental Model favorites toggle while preserving your saved favorites and order. Rows show effort beside the model, hover reveals clipped labels and offer expiry dates, and Free appears once. ([#72366](https://github.com/anomalyco/opencode/pull/72366), [#72372](https://github.com/anomalyco/opencode/pull/72372))
> - **Expanded GUI plugin SDK**: Desktop expands its experimental GUI plugin SDK with zero-build TypeScript and JSX, new slots and menus, `ui.canvas`, `ui.chart`, six new widgets, and WGSL shaders and color filters. Also adds cross-plugin registries, confined 64 MiB storage, and scoped command permissions. ([#72499](https://github.com/anomalyco/opencode/pull/72499))
> - **Performance and reliability fixes**: Faster rendering and networking, plus fixes for web drafts, terminals, WSL paths, lexer hangs, and accessibility. ([#72509](https://github.com/anomalyco/opencode/pull/72509), [#72717](https://github.com/anomalyco/opencode/pull/72717), [#72420](https://github.com/anomalyco/opencode/pull/72420), [#72359](https://github.com/anomalyco/opencode/pull/72359), [#72624](https://github.com/anomalyco/opencode/pull/72624), [#72350](https://github.com/anomalyco/opencode/pull/72350), [#72429](https://github.com/anomalyco/opencode/pull/72429))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [fix(desktop): let plugin markdown select across blocks (#75176)](https://github.com/anomalyco/opencode/commit/ed9e18c678d60fb2d76ec1f21ee32579a0ca7ff6) | opencodejr[bot] |
| 2026-12-22 | [perf(desktop): inject rune grapheme segmenter into opencode-search on…](https://github.com/anomalyco/opencode/commit/1bd98e59921faa04e68c8c61fb1b9e99d681feb6) | Hona |
| 2026-12-22 | [perf(desktop): call automations mutate directly on wasm32 without ins…](https://github.com/anomalyco/opencode/commit/e870651d6c91f005b9361b9a2e182fe9d9c324bb) | Hona |
| 2026-12-22 | [feat(cli-rs): show running scripts inline in subagents popup with cod…](https://github.com/anomalyco/opencode/commit/3d1d6f48a50a4ff02008e1e62f93970d7b331b34) | simonklee |
| 2026-12-22 | [test(cli-rs): wait for timeline history load before P-COMP assertion …](https://github.com/anomalyco/opencode/commit/899f062675978738c46d2b032d35e57a9ad4d335) | simonklee |
| 2026-12-22 | [fix(cli-rs): keep held subagent jobs active across child execution en…](https://github.com/anomalyco/opencode/commit/44f9fc9226200c78de4e0e58edcc1063f4a187b8) | simonklee |
| 2026-12-22 | [fix(core): do not advertise native TUI script plugins as GUI plugins …](https://github.com/anomalyco/opencode/commit/2a94e597f3f2b5922e9f7430fa8900ce75b622e3) | simonklee |
| 2026-12-22 | [perf(desktop): speed up cold Zig bootstrap and parallelize wasm-opt (…](https://github.com/anomalyco/opencode/commit/1aaeb0b62a5a88669d125eebaf2b5648aaaa759a) | Hona |
| 2026-12-22 | [perf(desktop): avoid redundant String allocations in plugin data-disp…](https://github.com/anomalyco/opencode/commit/b1ac53056426d6c91e6b33f0cc19742f5330a24a) | Hona |
| 2026-12-22 | [perf(desktop): encode Browser.SessionLinks and DiffDocument directly …](https://github.com/anomalyco/opencode/commit/6781a0806ea63767d31abe02feed7722e2f183d8) | Hona |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
