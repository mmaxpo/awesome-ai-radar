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
| ⭐ **Stars** | 234.1k |
| 🍴 **Forks** | 32.2k |
| 🐞 **Open issues + PRs** | [4.4k](https://github.com/anomalyco/opencode/issues) |
| 💻 **Languages** | Rust 42% · TypeScript 33% · MDX 21% · JavaScript 1% · CSS 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2025-04-30 |
| 📦 **Latest release** | [v2.6.3](https://github.com/anomalyco/opencode/releases/tag/v2.6.3) — 2026-12-17 |
| 🌿 **Default branch** | `dev` |
| 💾 **Size** | 1019.8 MB |
| 🌐 **Website** | https://opencode.ai |

## 📦 Recent releases

### [v2.6.3](https://github.com/anomalyco/opencode/releases/tag/v2.6.3)
<sub>2026-12-17 · today</sub>

> **Highlights**
> - **Home is back**: Home returns to the Desktop sidebar and titlebar, listing every project's sessions by day, grouped by server, with `Alt+Home` / `Cmd+B` to open it. Settings now lives on Home instead of the sidebar and titlebar. ([#72242](https://github.com/anomalyco/opencode/pull/72242))
> - **Web UI auth and crash fixes**: Send same-origin credentials for reverse-proxy auth, guard startup Wasm warm-up, and fix a Firefox subagent crash. ([#72181](https://github.com/anomalyco/opencode/pull/72181), [#72165](https://github.com/anomalyco/opencode/pull/72165), [#72160](https://github.com/anomalyco/opencode/pull/72160))
> - **Wayland and Linux browser fixes**: Remember Wayland window size, maximized, and fullscreen state, and start the browser engine under `umask 0002`. ([#72136](https://github.com/anomalyco/opencode/pull/72136), [#72201](https://github.com/anomalyco/opencode/pull/72201))
> - **macOS accents and custom themes**: Restore the macOS press-and-hold accent picker and load custom desktop theme JSON files from config folders. ([#72227](https://github.com/anomalyco/opencode/pull/72227), [#72167](https://github.com/anomalyco/opencode/pull/72167))
> - **Taskbar badge and browser dialogs**: Exclude archived sessions from unread badges and fix delayed typing in browser Basic Auth and JS prompts. ([#72139](https://github.com/anomalyco/opencode/pull/72139), [#72200](https://github.com/anomalyco/opencode/pull/72200), [#72212](https://github.com/anomalyco/opencode/pull/72212), [#72186](https://github.com/anomalyco/opencode/pull/72186))
> …

### [v2.6.1](https://github.com/anomalyco/opencode/releases/tag/v2.6.1)
<sub>2026-12-17 · today</sub>

> **Highlights**
> - **Web UI upgrade fixes**: Restore `v2.5.1` web tabs and settings, show the real version and channel, and lazy-load secondary Wasm chunks. ([#72087](https://github.com/anomalyco/opencode/pull/72087), [#72078](https://github.com/anomalyco/opencode/pull/72078), [#72045](https://github.com/anomalyco/opencode/pull/72045), [#72081](https://github.com/anomalyco/opencode/pull/72081), [#72085](https://github.com/anomalyco/opencode/pull/72085), [#72092](https://github.com/anomalyco/opencode/pull/72092))
> - **WSL and Linux startup**: Fix WSL sidecar hangs on Windows and fall back to the bundled Linux CLI when staging fails. ([#72058](https://github.com/anomalyco/opencode/pull/72058), [#72096](https://github.com/anomalyco/opencode/pull/72096), [#72071](https://github.com/anomalyco/opencode/pull/72071))
> - **Browser cookies and crash fix**: Fix macOS `v2.5.1` cookie import retries and a crash typing non-ASCII text in the address bar. ([#72111](https://github.com/anomalyco/opencode/pull/72111), [#72064](https://github.com/anomalyco/opencode/pull/72064))
> - **Hex dictation and sounds**: Fix dropped Hex transcripts on Windows and restore 44.1 kHz notification sounds. ([#72112](https://github.com/anomalyco/opencode/pull/72112), [#72126](https://github.com/anomalyco/opencode/pull/72126), [#72103](https://github.com/anomalyco/opencode/pull/72103))
> - **Input and Firefox sharpness**: Fix Linux `fcitx5` IME, macOS double-space period and Russian `Ctrl+,/.`, `Ctrl+Insert` copy, and blurry 4K Firefox rendering. ([#72095](https://github.com/anomalyco/opencode/pull/72095), [#72119](https://github.com/anomalyco/opencode/pull/72119), [#72125](https://github.com/anomalyco/opencode/pull/72125))
> …

### [v2.6.0](https://github.com/anomalyco/opencode/releases/tag/v2.6.0)
<sub>2026-12-17 · yesterday</sub>

> **Highlights**
> - **Goodbye Electron: Native Desktop and Web on Rune**: Up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Windows Task Manager, and up to 40% smaller installers. We ditched Electron for Rust on Rune with fluid motion, zero Chromium at launch, automatic v2.5.1 migration, and the same app in your browser. ([#70567](https://github.com/anomalyco/opencode/pull/70567), [#70593](https://github.com/anomalyco/opencode/pull/70593))
> - **Experimental Psychoscript GUI Plugins**: Extend OpenCode Desktop with zero-build plain JavaScript (`.js`) plugins and a `plugin.toml` manifest, using the same contract our built-in browser, terminal, and review plugins run on. Install with `opencode plugin add`, approve permissions, and live-reload with `--plugin-hot`. ([#70596](https://github.com/anomalyco/opencode/pull/70596), [#70624](https://github.com/anomalyco/opencode/pull/70624))
> - **Automations Workbench and Live Edits**: Manage automations in a full-width workbench showing full scripts and arguments inline, and inspect a session's automations inside the **Details** side panel. Edit automations in place without losing history or state, and set an optional `timeout` now that the 30-second code cap is gone. ([#70829](https://github.com/anomalyco/opencode/pull/70829), [#69833](https://github.com/anomalyco/opencode/pull/69833), [#69595](https://github.com/anomalyco/opencode/pull/69595))
> - **Auto-Compaction Matches Official Providers**: Long sessions now compact before they grow slow and expensive. 1M-context Claude models auto-compact near 367k tokens (matching Anthropic's default instead of 850k), and direct OpenAI API keys cap GPT-6.1+ Sol and Terra at Codex's 500k window. Opt out anytime in config. ([#69198](https://github.com/anomalyco/opencode/pull/69198), [#70839](https://github.com/anomalyco/opencode/pull/70839))
> - **Two Levels of Subagents by Default**: Subagents can now delegate to their own subagents out of the box, with default nesting raised from 1 to 2 and `general` allowed to spawn child subagents. Local sessions can also create and message other sessions directly without enabling a flag. ([#70264](https://github.com/anomalyco/opencode/pull/70264), [#71503](https://github.com/anomalyco/opencode/pull/71503))
> …

### [process-daemon-v0.6.1](https://github.com/anomalyco/opencode/releases/tag/process-daemon-v0.6.1) — process-daemon v0.6.1
<sub>2026-12-11 · 6d ago</sub>

> opencode-pty 0.6.1 (protocol 9) from packages/process-daemon, published to npm as @opencode/pty@0.6.1.

### [cli-rs-v0.1.0-preview.6](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.6) — opencode-native 0.1.0-preview.6 _(pre-release)_
<sub>2026-12-11 · 6d ago</sub>

> `opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.
> **This is a preview.** We have run it on Linux x64. The macOS, Windows and Linux arm64 files are built the same way, but we have not tried this release on them. Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.
> **What's new since 0.1.0-preview.5**
> - **Unified subagent popup & child session chrome:** replaces the inline bottom drawer with a floating 4-tab popup (`Subagents`, `Shell`, `Scripts`, `Terminals`; `←`/`→` or `Tab`/`Shift+Tab`, `space` fold, live type-to-filter, `ctrl+f` failed / `ctrl+a` all, two-press `ctrl+d` deepest-first stop). Child sessions hide the prompt for a `Parent › Title` (`k/N`) breadcrumb on top and a half-cell padded status/model bar at the bottom; permission prompts and forms hoist requests from nested subagents at any depth; the footer collapses background work into one priority pill.
> - **Layout, scroll & throughput fixes:** moves footers onto the terminal's last row, fixes phantom blank bottom rows when switching back to a scrolled session (and wheel-up sticky scroll from message navigation), stops `tok/s` spiking on burst token delivery or hidden reasoning, avoids placeholder rows for zero-height plugin slots, and adds the `ctrl+b` background hint for running Code Mode script jobs.
> - **Plugins & runtime:** moves script plugins onto upstream `psychoscript 0.6.0` with no forks, shuts down an idle Bun plugin host after 10 seconds, moves `malloc_trim` off the UI thread, stops `Mount::draw` cloning unchanged frames, waits the full 11.5-second shutdown deadline before `SIGKILL`, and explains unsupported CPUs instead of a bare `Illegal instruction`.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [fix(core): send MCP headers on same-origin OAuth requests (#72662)](https://github.com/anomalyco/opencode/commit/b82cfd4a481e74033a806ab7ab717fe7d18becfe) | opencodejr[bot] |
| 2026-12-18 | [feat(desktop): add Kabyle (Taqbaylit) to the language picker (#72821)](https://github.com/anomalyco/opencode/commit/e9bf1a003a75241f386c55a2d409894edeba6993) | neriousy |
| 2026-12-18 | [feat(desktop): add Pin to the session header menu (#72819)](https://github.com/anomalyco/opencode/commit/2ae8b8e03f5078d57b2bfbd72771ed240a84d080) | neriousy |
| 2026-12-18 | [fix(desktop): yield Option/AltGr ASCII layout chars to focused text i…](https://github.com/anomalyco/opencode/commit/083c1f97ab396bb13582b4a004a3d16f483198ff) | Hona |
| 2026-12-18 | [fix(desktop): wire virtual_keep_mounted_up_to for native AT timeline …](https://github.com/anomalyco/opencode/commit/9959f2b1c8dd1693cd54d72fd24e3616269e42f3) | Hona |
| 2026-12-18 | [chore(desktop): bump rune pin to f63b03855a (#72812)](https://github.com/anomalyco/opencode/commit/1707173cba5312516c67d3be3811bdd9fa9a8039) | Hona |
| 2026-12-18 | [fix(desktop): inset fullscreen media preview close button clear of wi…](https://github.com/anomalyco/opencode/commit/51d8efbcb5a6e45b05d69588659f62ee7e5a8072) | Hona |
| 2026-12-18 | [fix(desktop): wire markdown heading offset, TabItem::close_label, and…](https://github.com/anomalyco/opencode/commit/d38b621aa96e6f40ecd46a96583534d3652397fd) | Hona |
| 2026-12-18 | [fix(desktop): use ghost button and align settings server switcher (#7…](https://github.com/anomalyco/opencode/commit/4e4552609bdc27ad25fe9b6d0536e680c40b55df) | usrnk1 |
| 2026-12-18 | [chore(desktop): bump rune pin to 0762f0724d (#72805)](https://github.com/anomalyco/opencode/commit/01b84af12c2cbc332990e0c39e8149acdb65721e) | Hona |

[See all commits ↗](https://github.com/anomalyco/opencode/commits)

## ⬇️ Get it

```bash
git clone https://github.com/anomalyco/opencode.git
```
