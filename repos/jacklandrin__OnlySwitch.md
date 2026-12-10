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
| 💻 **Languages** | Swift 81% · HTML 13% · JavaScript 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `macos` `swiftui` `statusbar` `menubar-app` `notch` `audioplayer` `dark-mode` `pomodoro-timer` `shortcuts` `composable-architecture` `stagemanager` `widgetkit` `widgets` `ai` `ai-agents` `remote-control` `systemmonitor` `claude-code` `codex` `screenshot` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2021-11-30 |
| 📦 **Latest release** | [release_3.8.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.1) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 61.5 MB |
| 🌐 **Website** | https://onlyswitch.click/ |

## 📦 Recent releases

### [release_3.8.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.1)
<sub>2026-12-07 · 3d ago</sub>

> Improvements and fixes：
> - Reliable shortcut notifications. Toggling a switch with a keyboard shortcut now shows a native macOS notification with the switch's new state. OnlySwitch asks for notification permission the first time, and no longer shows a notification when the switch action fails. (#239)
> - Steadier software dimming. Reduced brightness on displays using software dimming no longer flashes back to full brightness when you switch Spaces or enter and leave full-screen apps. (#240)
> Requires macOS 14.0 or later. Supports Apple Silicon and Intel Macs.

### [release_3.8.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.0)
<sub>2026-12-06 · 4d ago</sub>

> New features
> - Stream Deck integration. Toggle Keep Awake, Dark Mode, and Hide Desktop Icons from your Stream Deck. Each key shows the current state, including changes made from the OnlySwitch menu bar or macOS. Requires Stream Deck 7.1 or later and the separately installed OnlySwitch plugin.
> - Clearer widget states. Built-in and Evolution widgets now show whether each switch is on or off.
> - Auto-close for Screenshots & Record. Enable this option from the tab’s menu to dismiss the window when you click outside it or successfully copy or open a screenshot. The window stays open by default.
> - OnlyRemote trackpad support. Use your iPhone or iPad to move the pointer, click, drag, scroll, and perform multi-finger gestures on your Mac. Requires a compatible version of OnlyRemote and Accessibility permission for OnlySwitch.
> Improvements and fixes
> …

### [beta_3.8.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/beta_3.8.0) _(pre-release)_
<sub>2026-11-16 · 24d ago</sub>

> New features:
> * Added a Display Brightness master switch in Settings → Display. Turn brightness controls off or back on without restarting OnlySwitch.
> * Added an opt-in “Control External Displays via DDC” setting, off by default. Displays without native brightness control use software dimming while DDC is off.
> Improvement:
> * Include both new display settings in settings backups.
> Bugfix:
> …

### [release_3.7.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.7.0) — 3.7.0
<sub>2026-11-16 · 24d ago</sub>

> New features:
> * Added a Browser tab with bookmarks, a mobile viewport, and automatic light/dark appearance.
> * Added Desktop Pet settings with configurable click actions and Codex/Claude Code activity monitoring.
> * Added desktop pet hunger, feeding, and petting, with an option to turn hunger off.
> * Create, preview, select, and edit custom desktop pet skins with AI.
> Improvement:
> …

### [beta_3.7.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/beta_3.7.0) _(pre-release)_
<sub>2026-11-15 · 25d ago</sub>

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
| 2026-12-10 | [refactor radio](https://github.com/jacklandrin/OnlySwitch/commit/5f1adf88216787b6e2673e5b0bdf968cafab2897) | jacklandrin |
| 2026-12-10 | [fix display shade flashing on Space switches (#240)](https://github.com/jacklandrin/OnlySwitch/commit/ff544aa14b3995af26e3732291f08990bc374d4d) | jacklandrin |
| 2026-12-10 | [StreamDeck: deliver control list via global settings (#241)](https://github.com/jacklandrin/OnlySwitch/commit/b21bcaf022a81e4e5fc9b2d379c12e38eb93d32f) | jacklandrin |
| 2026-12-10 | [OnlyAgent: load Ollama models live instead of from cache](https://github.com/jacklandrin/OnlySwitch/commit/cca1be1ddeeff8fac4cfb41de4d4f51bbad6786e) | jacklandrin |
| 2026-12-09 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/9e5e9be6156f62c45a8bd1f3699c9946cc7bf071) | jacklandrin |
| 2026-12-09 | [OnlyControl: customizable Control Center-style Controls page](https://github.com/jacklandrin/OnlySwitch/commit/3834dad47f85207a6e255fa8fc6d93e77785e926) | jacklandrin |
| 2026-12-07 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/2cc10b8b99748943e62d23a5a19ee4fbed623073) | jacklandrin |
| 2026-12-07 | [fix display brightness issue(#240)](https://github.com/jacklandrin/OnlySwitch/commit/ef03c2632141e6d804c78b9b68c959930399aaf3) | jacklandrin |
| 2026-12-07 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/983b1db5a17ce17b771c17287bf54f1f8bbeaac3) | jacklandrin |
| 2026-12-06 | [OnlyRemote: reveal page tab bar on iPad pointer hover](https://github.com/jacklandrin/OnlySwitch/commit/59d0f2047829a7bfa58c3f191152ff538cc27ce3) | jacklandrin |

[See all commits ↗](https://github.com/jacklandrin/OnlySwitch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jacklandrin/OnlySwitch.git
```
