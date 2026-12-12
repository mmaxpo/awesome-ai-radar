# jacklandrin/OnlySwitch

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/jacklandrin/OnlySwitch)

> 👑 The all-in-one macOS menu bar companion: customizable controls, system monitor, AI Agent, Shortcuts, widgets, remote control, and more.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | All-in-one toggles for Mac settings in the menu bar |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 6.1k |
| 🍴 **Forks** | 257 |
| 🐞 **Open issues + PRs** | [26](https://github.com/jacklandrin/OnlySwitch/issues) |
| 💻 **Languages** | Swift 79% · HTML 15% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `macos` `swiftui` `statusbar` `menubar-app` `notch` `audioplayer` `dark-mode` `pomodoro-timer` `shortcuts` `composable-architecture` `stagemanager` `widgetkit` `widgets` `ai` `ai-agents` `remote-control` `systemmonitor` `claude-code` `codex` `screenshot` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2021-11-30 |
| 📦 **Latest release** | [release_3.9.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.1 MB |
| 🌐 **Website** | https://onlyswitch.click/ |

## 📦 Recent releases

### [release_3.9.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.0)
<sub>2026-12-10 · yesterday</sub>

> OnlySwitch 3.9.0 introduces a customizable Control Center-style OnlyControl dashboard and improves everyday controls.
> - Add, reorder, and resize OnlyControl modules for switches, media, Sound Mixer, brightness, system stats, and AI usage, with improved content fitting.
> - Hide Notch now uses a black overlay with dynamic and video wallpapers without rewriting the wallpaper, and restores wallpapers left by the previous implementation.
> - Fix Stream Deck control-list delivery (#241).
> - Load available Ollama models live.
> - Fix display shades when switching Spaces (#240).
> …

### [release_3.8.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.1)
<sub>2026-12-07 · 5d ago</sub>

> Improvements and fixes：
> - Reliable shortcut notifications. Toggling a switch with a keyboard shortcut now shows a native macOS notification with the switch's new state. OnlySwitch asks for notification permission the first time, and no longer shows a notification when the switch action fails. (#239)
> - Steadier software dimming. Reduced brightness on displays using software dimming no longer flashes back to full brightness when you switch Spaces or enter and leave full-screen apps. (#240)
> Requires macOS 14.0 or later. Supports Apple Silicon and Intel Macs.

### [release_3.8.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.0)
<sub>2026-12-06 · 6d ago</sub>

> New features
> - Stream Deck integration. Toggle Keep Awake, Dark Mode, and Hide Desktop Icons from your Stream Deck. Each key shows the current state, including changes made from the OnlySwitch menu bar or macOS. Requires Stream Deck 7.1 or later and the separately installed OnlySwitch plugin.
> - Clearer widget states. Built-in and Evolution widgets now show whether each switch is on or off.
> - Auto-close for Screenshots & Record. Enable this option from the tab’s menu to dismiss the window when you click outside it or successfully copy or open a screenshot. The window stays open by default.
> - OnlyRemote trackpad support. Use your iPhone or iPad to move the pointer, click, drag, scroll, and perform multi-finger gestures on your Mac. Requires a compatible version of OnlyRemote and Accessibility permission for OnlySwitch.
> Improvements and fixes
> …

### [beta_3.8.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/beta_3.8.0) _(pre-release)_
<sub>2026-11-16 · 26d ago</sub>

> New features:
> * Added a Display Brightness master switch in Settings → Display. Turn brightness controls off or back on without restarting OnlySwitch.
> * Added an opt-in “Control External Displays via DDC” setting, off by default. Displays without native brightness control use software dimming while DDC is off.
> Improvement:
> * Include both new display settings in settings backups.
> Bugfix:
> …

### [release_3.7.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.7.0) — 3.7.0
<sub>2026-11-16 · 26d ago</sub>

> New features:
> * Added a Browser tab with bookmarks, a mobile viewport, and automatic light/dark appearance.
> * Added Desktop Pet settings with configurable click actions and Codex/Claude Code activity monitoring.
> * Added desktop pet hunger, feeding, and petting, with an option to turn hunger off.
> * Create, preview, select, and edit custom desktop pet skins with AI.
> Improvement:
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/db7547e3d486890e159d8fd0a5bad124ff4ea889) | jacklandrin |
| 2026-12-12 | [fix: polish Customize player and control tile sizing](https://github.com/jacklandrin/OnlySwitch/commit/8b7e2b482389d348461d24699ef11b815cb7953d) | jacklandrin |
| 2026-12-12 | [fix: always show previous/next and now-playing info in wide Remote pl…](https://github.com/jacklandrin/OnlySwitch/commit/153936adf755e1c67adbda753fff9656841fd6a4) | jacklandrin |
| 2026-12-12 | [docs: record Remote media wide module plan and defaults plan updates](https://github.com/jacklandrin/OnlySwitch/commit/f75f5933f341c97a333aa613f69e26b8a712c1d6) | jacklandrin |
| 2026-12-12 | [feat: show now playing and transport controls in wide Remote player m…](https://github.com/jacklandrin/OnlySwitch/commit/ab361246f75d033e9e43f9808e5d3bbf70e59d17) | jacklandrin |
| 2026-12-12 | [feat: add first-run remote controls and editing guidance](https://github.com/jacklandrin/OnlySwitch/commit/2d653f2c35032fbd680f76fd7242ee8fd7ea7e45) | jacklandrin |
| 2026-12-12 | [fix: animate Customize controls as a single visual layer](https://github.com/jacklandrin/OnlySwitch/commit/db0c1fe1204be8bf61a4c14d81f7b202f1366339) | jacklandrin |
| 2026-12-12 | [fix: keep slider Plus badges above Customize glass](https://github.com/jacklandrin/OnlySwitch/commit/122883da29ffdb5100226073c7c0823f644fbfc3) | jacklandrin |
| 2026-12-12 | [docs: record Customize free quota plan and verification](https://github.com/jacklandrin/OnlySwitch/commit/524b30b71523e50854aeebec4dfce6b7808e65b4) | jacklandrin |
| 2026-12-12 | [feat: gate Customize additions after 12 free controls](https://github.com/jacklandrin/OnlySwitch/commit/82b48113f81a2a7396b71849ad3366569ce633e9) | jacklandrin |

[See all commits ↗](https://github.com/jacklandrin/OnlySwitch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jacklandrin/OnlySwitch.git
```
