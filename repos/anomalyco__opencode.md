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
| ⭐ **Stars** | 234.4k |
| 🍴 **Forks** | 32.2k |
| 🐞 **Open issues + PRs** | [4.5k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 43% · TypeScript 33% · MDX 21% · JavaScript 1% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.6.4](https://github.com/anomalyco/opencode/releases/tag/v2.6.4) — 2026-12-18 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1028.2 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [v2.6.4](https://github.com/anomalyco/opencode/releases/tag/v2.6.4)
<sub>2026-12-18 · today</sub>

> **Highlights**
> - **Sessions sidebar is back and consolidated**: Set it up your way: stick with top Tabs, or flip to the sidebar for a clean, ungrouped list of open tabs in your own order (or all recent sessions). Want more structure? Group open tabs by project, add shared sections, or group Recent by status (Unread, Running, Recent) with Hide — all optional. ([#72596](https://github.com/anomalyco/opencode/pull/72596))
> - **Broader browser support on Web**: OpenCode Web now works on Safari and iOS 17.4+, Firefox 112+, and Chrome/Edge 114+, bringing the web app to more desktop and mobile browsers. The unsupported-browser notice is also localized across all 62 locales. ([#72249](https://github.com/anomalyco/opencode/pull/72249), [#72396](https://github.com/anomalyco/opencode/pull/72396))
> - **Unified model picker by default**: Desktop now opens Favorites, Recent, and the model catalog together by default, retiring the experimental Model favorites toggle while preserving your saved favorites and order. Rows show effort beside the model, hover reveals clipped labels and offer expiry dates, and Free appears once. ([#72366](https://github.com/anomalyco/opencode/pull/72366), [#72372](https://github.com/anomalyco/opencode/pull/72372))
> - **Expanded GUI plugin SDK**: Desktop expands its experimental GUI plugin SDK with zero-build TypeScript and JSX, new slots and menus, `ui.canvas`, `ui.chart`, six new widgets, and WGSL shaders and color filters. Also adds cross-plugin registries, confined 64 MiB storage, and scoped command permissions. ([#72499](https://github.com/anomalyco/opencode/pull/72499))
> - **Performance and reliability fixes**: Faster rendering and networking, plus fixes for web drafts, terminals, WSL paths, lexer hangs, and accessibility. ([#72509](https://github.com/anomalyco/opencode/pull/72509), [#72717](https://github.com/anomalyco/opencode/pull/72717), [#72420](https://github.com/anomalyco/opencode/pull/72420), [#72359](https://github.com/anomalyco/opencode/pull/72359), [#72624](https://github.com/anomalyco/opencode/pull/72624), [#72350](https://github.com/anomalyco/opencode/pull/72350), [#72429](https://github.com/anomalyco/opencode/pull/72429))
> …

### [v2.6.3](https://github.com/anomalyco/opencode/releases/tag/v2.6.3)
<sub>2026-12-17 · yesterday</sub>

> **Highlights**
> - **Home is back**: Home returns to the Desktop sidebar and titlebar, listing every project's sessions by day, grouped by server, with `Alt+Home` / `Cmd+B` to open it. Settings now lives on Home instead of the sidebar and titlebar. ([#72242](https://github.com/anomalyco/opencode/pull/72242))
> - **Web UI auth and crash fixes**: Send same-origin credentials for reverse-proxy auth, guard startup Wasm warm-up, and fix a Firefox subagent crash. ([#72181](https://github.com/anomalyco/opencode/pull/72181), [#72165](https://github.com/anomalyco/opencode/pull/72165), [#72160](https://github.com/anomalyco/opencode/pull/72160))
> - **Wayland and Linux browser fixes**: Remember Wayland window size, maximized, and fullscreen state, and start the browser engine under `umask 0002`. ([#72136](https://github.com/anomalyco/opencode/pull/72136), [#72201](https://github.com/anomalyco/opencode/pull/72201))
> - **macOS accents and custom themes**: Restore the macOS press-and-hold accent picker and load custom desktop theme JSON files from config folders. ([#72227](https://github.com/anomalyco/opencode/pull/72227), [#72167](https://github.com/anomalyco/opencode/pull/72167))
> - **Taskbar badge and browser dialogs**: Exclude archived sessions from unread badges and fix delayed typing in browser Basic Auth and JS prompts. ([#72139](https://github.com/anomalyco/opencode/pull/72139), [#72200](https://github.com/anomalyco/opencode/pull/72200), [#72212](https://github.com/anomalyco/opencode/pull/72212), [#72186](https://github.com/anomalyco/opencode/pull/72186))
> …

### [v2.6.1](https://github.com/anomalyco/opencode/releases/tag/v2.6.1)
<sub>2026-12-17 · yesterday</sub>

> **Highlights**
> - **Web UI upgrade fixes**: Restore `v2.5.1` web tabs and settings, show the real version and channel, and lazy-load secondary Wasm chunks. ([#72087](https://github.com/anomalyco/opencode/pull/72087), [#72078](https://github.com/anomalyco/opencode/pull/72078), [#72045](https://github.com/anomalyco/opencode/pull/72045), [#72081](https://github.com/anomalyco/opencode/pull/72081), [#72085](https://github.com/anomalyco/opencode/pull/72085), [#72092](https://github.com/anomalyco/opencode/pull/72092))
> - **WSL and Linux startup**: Fix WSL sidecar hangs on Windows and fall back to the bundled Linux CLI when staging fails. ([#72058](https://github.com/anomalyco/opencode/pull/72058), [#72096](https://github.com/anomalyco/opencode/pull/72096), [#72071](https://github.com/anomalyco/opencode/pull/72071))
> - **Browser cookies and crash fix**: Fix macOS `v2.5.1` cookie import retries and a crash typing non-ASCII text in the address bar. ([#72111](https://github.com/anomalyco/opencode/pull/72111), [#72064](https://github.com/anomalyco/opencode/pull/72064))
> - **Hex dictation and sounds**: Fix dropped Hex transcripts on Windows and restore 44.1 kHz notification sounds. ([#72112](https://github.com/anomalyco/opencode/pull/72112), [#72126](https://github.com/anomalyco/opencode/pull/72126), [#72103](https://github.com/anomalyco/opencode/pull/72103))
> - **Input and Firefox sharpness**: Fix Linux `fcitx5` IME, macOS double-space period and Russian `Ctrl+,/.`, `Ctrl+Insert` copy, and blurry 4K Firefox rendering. ([#72095](https://github.com/anomalyco/opencode/pull/72095), [#72119](https://github.com/anomalyco/opencode/pull/72119), [#72125](https://github.com/anomalyco/opencode/pull/72125))
> …

### [v2.6.0](https://github.com/anomalyco/opencode/releases/tag/v2.6.0)
<sub>2026-12-17 · 2d ago</sub>

> **Highlights**
> - **Goodbye Electron: Native Desktop and Web on Rune**: Up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Windows Task Manager, and up to 40% smaller installers. We ditched Electron for Rust on Rune with fluid motion, zero Chromium at launch, automatic v2.5.1 migration, and the same app in your browser. ([#70567](https://github.com/anomalyco/opencode/pull/70567), [#70593](https://github.com/anomalyco/opencode/pull/70593))
> - **Experimental Psychoscript GUI Plugins**: Extend OpenCode Desktop with zero-build plain JavaScript (`.js`) plugins and a `plugin.toml` manifest, using the same contract our built-in browser, terminal, and review plugins run on. Install with `opencode plugin add`, approve permissions, and live-reload with `--plugin-hot`. ([#70596](https://github.com/anomalyco/opencode/pull/70596), [#70624](https://github.com/anomalyco/opencode/pull/70624))
> - **Automations Workbench and Live Edits**: Manage automations in a full-width workbench showing full scripts and arguments inline, and inspect a session's automations inside the **Details** side panel. Edit automations in place without losing history or state, and set an optional `timeout` now that the 30-second code cap is gone. ([#70829](https://github.com/anomalyco/opencode/pull/70829), [#69833](https://github.com/anomalyco/opencode/pull/69833), [#69595](https://github.com/anomalyco/opencode/pull/69595))
> - **Auto-Compaction Matches Official Providers**: Long sessions now compact before they grow slow and expensive. 1M-context Claude models auto-compact near 367k tokens (matching Anthropic's default instead of 850k), and direct OpenAI API keys cap GPT-6.1+ Sol and Terra at Codex's 500k window. Opt out anytime in config. ([#69198](https://github.com/anomalyco/opencode/pull/69198), [#70839](https://github.com/anomalyco/opencode/pull/70839))
> - **Two Levels of Subagents by Default**: Subagents can now delegate to their own subagents out of the box, with default nesting raised from 1 to 2 and `general` allowed to spawn child subagents. Local sessions can also create and message other sessions directly without enabling a flag. ([#70264](https://github.com/anomalyco/opencode/pull/70264), [#71503](https://github.com/anomalyco/opencode/pull/71503))
> …

### [process-daemon-v0.6.1](https://github.com/anomalyco/opencode/releases/tag/process-daemon-v0.6.1) — process-daemon v0.6.1
<sub>2026-12-11 · 7d ago</sub>

> opencode-pty 0.6.1 (protocol 9) from packages/process-daemon, published to npm as @opencode/pty@0.6.1.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [fix(desktop): restrict explicit-script zh regions to matching Han fal…](https://github.com/anomalyco/opencode/commit/22c4dcc9b77aa7a3983f35b590e4d19625fd76aa) | Hona |
| 2026-12-19 | [fix(desktop): preserve OS Chinese regional subtag for text shaping (#…](https://github.com/anomalyco/opencode/commit/76b9b65294e9e72800a8d7cebaa230bff4e85e99) | Hona |
| 2026-12-19 | [perf(desktop): borrow wire tool text and narrow output and prose flag…](https://github.com/anomalyco/opencode/commit/b10daad8a236f913af26afc4e0cda962996138a2) | Hona |
| 2026-12-19 | [fix(desktop): track ui.dropZone bounds with drawn_rect_into (#73474)](https://github.com/anomalyco/opencode/commit/1c7bb7febc16b3003ceae04b56be87ae3eff90b4) | Hona |
| 2026-12-19 | [perf(desktop): widen tick::poll fast exit and trim miss preamble (#73…](https://github.com/anomalyco/opencode/commit/b0198aaf0369da467f8395a626fd654b4e081793) | Hona |
| 2026-12-19 | [perf(updater): forward install_with_click_epoch_us in LocalizedPlatfo…](https://github.com/anomalyco/opencode/commit/17886c3648bcf0493b5963d9a9876e68d4469b91) | Hona |
| 2026-12-19 | [fix(desktop): include all free models when searching "free" in model …](https://github.com/anomalyco/opencode/commit/32564b70e18e3ae732e03348642a536e8c7c3f07) | Hona |
| 2026-12-19 | [fix(desktop): keep sticky group header backing square to prevent corn…](https://github.com/anomalyco/opencode/commit/5de4b9da3b89f5e2aac28a6d3c6c6f23a3e8ab9c) | Hona |
| 2026-12-19 | [chore(ai): refresh models.dev catalogs (#73442)](https://github.com/anomalyco/opencode/commit/7adddcfc348d115db5777a279de193bf4266dc38) | github-actions[bot] |
| 2026-12-19 | [perf(desktop): default Rewind frame recording to opt-in (#73458)](https://github.com/anomalyco/opencode/commit/6b4b874a86e1752377a1e3d8997e9718a28764da) | Hona |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
