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
| ⭐ **Stars** | 234.6k |
| 🍴 **Forks** | 32.3k |
| 🐞 **Open issues + PRs** | [4.5k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 44% · TypeScript 33% · MDX 21% · JavaScript 1% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.6.6](https://github.com/anomalyco/opencode/releases/tag/v2.6.6) — 2026-12-20 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1031.8 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [v2.6.6](https://github.com/anomalyco/opencode/releases/tag/v2.6.6)
<sub>2026-12-20 · today</sub>

> **Highlights**
> - **GUI plugins on Web and remote servers**: Experimental GUI plugins now work in OpenCode Web and with remote servers in Desktop, isolated per server while your host server's plugins stay loaded. ([#73679](https://github.com/anomalyco/opencode/pull/73679), [#73713](https://github.com/anomalyco/opencode/pull/73713))
> - **Refined sidebar headers and grouping**: Collapsible **Pinned** and **Projects** headers, indented rows with a subtle guide rail, cleaner headers without inline chevrons, and **Show on row** shortened to **Show**. ([#73717](https://github.com/anomalyco/opencode/pull/73717))
> - **Infinite scroll in the Media panel**: Browse large sessions in one continuous list instead of clicking Newer and Older. Pages load as you scroll and stay cached when you scroll back up. ([#73639](https://github.com/anomalyco/opencode/pull/73639))
> **Core**
> **Improvements**
> …

### [v2.6.5](https://github.com/anomalyco/opencode/releases/tag/v2.6.5)
<sub>2026-12-19 · today</sub>

> **Highlights**
> - **Configurable Prompt Shortcuts**: In **Settings › Shortcuts › Prompt**, you can rebind all five send and newline actions, including using `Mod+Enter` to send and `Enter` for a newline. ([#73023](https://github.com/anomalyco/opencode/pull/73023))
> - **Project Sidebar Actions**: Hover a project group’s header to start a session in that project, or right-click it for bulk actions such as marking sessions read, hiding them, or closing tabs. ([#72958](https://github.com/anomalyco/opencode/pull/72958))
> - **Full-Width File Previews**: Use the new **Full width** toolbar button in rendered Markdown and HTML previews to fill the file panel; your choice persists across restarts. ([#72826](https://github.com/anomalyco/opencode/pull/72826))
> - **Gemini Helium by Default**: New Google AI plan sessions and native TUI sign-ins now select Gemini Helium at `high` effort by default, while preserving your configured default. ([#73058](https://github.com/anomalyco/opencode/pull/73058))
> **Core**
> …

### [v2.6.4](https://github.com/anomalyco/opencode/releases/tag/v2.6.4)
<sub>2026-12-18 · yesterday</sub>

> **Highlights**
> - **Sessions sidebar is back and consolidated**: Set it up your way: stick with top Tabs, or flip to the sidebar for a clean, ungrouped list of open tabs in your own order (or all recent sessions). Want more structure? Group open tabs by project, add shared sections, or group Recent by status (Unread, Running, Recent) with Hide — all optional. ([#72596](https://github.com/anomalyco/opencode/pull/72596))
> - **Broader browser support on Web**: OpenCode Web now works on Safari and iOS 17.4+, Firefox 112+, and Chrome/Edge 114+, bringing the web app to more desktop and mobile browsers. The unsupported-browser notice is also localized across all 62 locales. ([#72249](https://github.com/anomalyco/opencode/pull/72249), [#72396](https://github.com/anomalyco/opencode/pull/72396))
> - **Unified model picker by default**: Desktop now opens Favorites, Recent, and the model catalog together by default, retiring the experimental Model favorites toggle while preserving your saved favorites and order. Rows show effort beside the model, hover reveals clipped labels and offer expiry dates, and Free appears once. ([#72366](https://github.com/anomalyco/opencode/pull/72366), [#72372](https://github.com/anomalyco/opencode/pull/72372))
> - **Expanded GUI plugin SDK**: Desktop expands its experimental GUI plugin SDK with zero-build TypeScript and JSX, new slots and menus, `ui.canvas`, `ui.chart`, six new widgets, and WGSL shaders and color filters. Also adds cross-plugin registries, confined 64 MiB storage, and scoped command permissions. ([#72499](https://github.com/anomalyco/opencode/pull/72499))
> - **Performance and reliability fixes**: Faster rendering and networking, plus fixes for web drafts, terminals, WSL paths, lexer hangs, and accessibility. ([#72509](https://github.com/anomalyco/opencode/pull/72509), [#72717](https://github.com/anomalyco/opencode/pull/72717), [#72420](https://github.com/anomalyco/opencode/pull/72420), [#72359](https://github.com/anomalyco/opencode/pull/72359), [#72624](https://github.com/anomalyco/opencode/pull/72624), [#72350](https://github.com/anomalyco/opencode/pull/72350), [#72429](https://github.com/anomalyco/opencode/pull/72429))
> …

### [v2.6.3](https://github.com/anomalyco/opencode/releases/tag/v2.6.3)
<sub>2026-12-17 · 2d ago</sub>

> **Highlights**
> - **Home is back**: Home returns to the Desktop sidebar and titlebar, listing every project's sessions by day, grouped by server, with `Alt+Home` / `Cmd+B` to open it. Settings now lives on Home instead of the sidebar and titlebar. ([#72242](https://github.com/anomalyco/opencode/pull/72242))
> - **Web UI auth and crash fixes**: Send same-origin credentials for reverse-proxy auth, guard startup Wasm warm-up, and fix a Firefox subagent crash. ([#72181](https://github.com/anomalyco/opencode/pull/72181), [#72165](https://github.com/anomalyco/opencode/pull/72165), [#72160](https://github.com/anomalyco/opencode/pull/72160))
> - **Wayland and Linux browser fixes**: Remember Wayland window size, maximized, and fullscreen state, and start the browser engine under `umask 0002`. ([#72136](https://github.com/anomalyco/opencode/pull/72136), [#72201](https://github.com/anomalyco/opencode/pull/72201))
> - **macOS accents and custom themes**: Restore the macOS press-and-hold accent picker and load custom desktop theme JSON files from config folders. ([#72227](https://github.com/anomalyco/opencode/pull/72227), [#72167](https://github.com/anomalyco/opencode/pull/72167))
> - **Taskbar badge and browser dialogs**: Exclude archived sessions from unread badges and fix delayed typing in browser Basic Auth and JS prompts. ([#72139](https://github.com/anomalyco/opencode/pull/72139), [#72200](https://github.com/anomalyco/opencode/pull/72200), [#72212](https://github.com/anomalyco/opencode/pull/72212), [#72186](https://github.com/anomalyco/opencode/pull/72186))
> …

### [v2.6.1](https://github.com/anomalyco/opencode/releases/tag/v2.6.1)
<sub>2026-12-17 · 2d ago</sub>

> **Highlights**
> - **Web UI upgrade fixes**: Restore `v2.5.1` web tabs and settings, show the real version and channel, and lazy-load secondary Wasm chunks. ([#72087](https://github.com/anomalyco/opencode/pull/72087), [#72078](https://github.com/anomalyco/opencode/pull/72078), [#72045](https://github.com/anomalyco/opencode/pull/72045), [#72081](https://github.com/anomalyco/opencode/pull/72081), [#72085](https://github.com/anomalyco/opencode/pull/72085), [#72092](https://github.com/anomalyco/opencode/pull/72092))
> - **WSL and Linux startup**: Fix WSL sidecar hangs on Windows and fall back to the bundled Linux CLI when staging fails. ([#72058](https://github.com/anomalyco/opencode/pull/72058), [#72096](https://github.com/anomalyco/opencode/pull/72096), [#72071](https://github.com/anomalyco/opencode/pull/72071))
> - **Browser cookies and crash fix**: Fix macOS `v2.5.1` cookie import retries and a crash typing non-ASCII text in the address bar. ([#72111](https://github.com/anomalyco/opencode/pull/72111), [#72064](https://github.com/anomalyco/opencode/pull/72064))
> - **Hex dictation and sounds**: Fix dropped Hex transcripts on Windows and restore 44.1 kHz notification sounds. ([#72112](https://github.com/anomalyco/opencode/pull/72112), [#72126](https://github.com/anomalyco/opencode/pull/72126), [#72103](https://github.com/anomalyco/opencode/pull/72103))
> - **Input and Firefox sharpness**: Fix Linux `fcitx5` IME, macOS double-space period and Russian `Ctrl+,/.`, `Ctrl+Insert` copy, and blurry 4K Firefox rendering. ([#72095](https://github.com/anomalyco/opencode/pull/72095), [#72119](https://github.com/anomalyco/opencode/pull/72119), [#72125](https://github.com/anomalyco/opencode/pull/72125))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [perf(web): code-split automations surface out of initial wasm bundle …](https://github.com/anomalyco/opencode/commit/14ea7a001ab291ca5ecd492a79ef7f40e12453eb) | Hona |
| 2026-12-20 | [chore(desktop): bump rune to b91bd9890f (Wave 14 perf bundle) (#73866)](https://github.com/anomalyco/opencode/commit/089a9678e42d168d49f887f7e16539389dd9d172) | Hona |
| 2026-12-20 | [perf(office-engine): replace 500 Hz D3D12 release-fence polling with …](https://github.com/anomalyco/opencode/commit/2db28e22cd916ae4f4969d70971d0add0fafa21b) | Hona |
| 2026-12-20 | [perf(desktop): pre-bake browser plugin dormant record with determinis…](https://github.com/anomalyco/opencode/commit/b56f20ec564de1b20c7dcfa418f8e960d0ab4d20) | Hona |
| 2026-12-20 | [perf(desktop): skip AppKit icon and notification init in headless run…](https://github.com/anomalyco/opencode/commit/0c248ff5791eafea56ff54ccadafa49196a9b0d4) | Hona |
| 2026-12-20 | [chore(desktop): bump rune pin to 2b5f1cb9b4 (#73855)](https://github.com/anomalyco/opencode/commit/ed368addb557ca8b2c38d7ac5b81aacb82e3dd93) | Hona |
| 2026-12-20 | [perf(desktop): type-erase wasm32 async task runners and outline perf …](https://github.com/anomalyco/opencode/commit/f7243b1a126fc879bc1e5391a3198efc045cfddd) | Hona |
| 2026-12-20 | [perf(kit): accelerate wire JSON framing with SWAR, erase reader gener…](https://github.com/anomalyco/opencode/commit/d2898bd3ae70d289e612deea39af90b5cceecf79) | Hona |
| 2026-12-20 | [fix(pickers): render GO badge in wide composer preset model trigger (…](https://github.com/anomalyco/opencode/commit/b2f6691d652a8f3136ca6a274d3ba5f0220ccf4c) | Hona |
| 2026-12-20 | [perf(desktop): externalize themes.min.json on packaged macOS builds (…](https://github.com/anomalyco/opencode/commit/f89151fb49ccaff823770fec694e754325a31d48) | Hona |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
