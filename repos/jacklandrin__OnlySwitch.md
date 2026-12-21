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
| 🍴 **Forks** | 255 |
| 🐞 **Open issues + PRs** | [26](https://github.com/jacklandrin/OnlySwitch/issues) |
| 💻 **Languages** | Swift 79% · HTML 15% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `macos` `swiftui` `statusbar` `menubar-app` `notch` `audioplayer` `dark-mode` `pomodoro-timer` `shortcuts` `composable-architecture` `stagemanager` `widgetkit` `widgets` `ai` `ai-agents` `remote-control` `systemmonitor` `claude-code` `codex` `screenshot` |
| 🕒 **Last activity** | 2026-12-20 (yesterday) |
| 📅 **Created** | 2021-11-30 |
| 📦 **Latest release** | [release_3.9.2](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.2) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.7 MB |
| 🌐 **Website** | https://onlyswitch.click/ |

## 📦 Recent releases

### [release_3.9.2](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.2)
<sub>2026-12-19 · yesterday</sub>

> OnlySwitch 3.9.2 fixes Screen Test and Stream Deck controls and adds more ways to use OnlySwitch Remote.
> - Screen Test now opens only once, even if you start it repeatedly. You can also end a running test from Remote.
> - The Stream Deck plugin now remembers the switch selected for each key. Install the updated plugin from the assets below.
> - In the companion Remote app, you can see the Pomodoro countdown and control Back Noises as a media player. Dragged controls stay visible after you drop them in Customize.
> Requires macOS 14 or later on Apple silicon or Intel. Remote interface changes require the corresponding companion app update.

### [release_3.9.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.1)
<sub>2026-12-12 · 8d ago</sub>

> OnlySwitch 3.9.1 improves status updates and the Customize experience for the companion Remote app.
> - Keep Customize control status fresh when switching pages or changing layouts.
> - Localize temperature values and improve the AI usage hint while editing Customize.
> - Include the OnlySwitch Stream Deck plugin as a download below for Keep Awake, Dark Mode, and Hide Desktop Icons.
> Requires macOS 14 or later. Supports Apple Silicon and Intel Macs. Remote app UI improvements require the corresponding companion app update.

### [release_3.9.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.0)
<sub>2026-12-10 · 10d ago</sub>

> OnlySwitch 3.9.0 introduces a customizable Control Center-style OnlyControl dashboard and improves everyday controls.
> - Add, reorder, and resize OnlyControl modules for switches, media, Sound Mixer, brightness, system stats, and AI usage, with improved content fitting.
> - Hide Notch now uses a black overlay with dynamic and video wallpapers without rewriting the wallpaper, and restores wallpapers left by the previous implementation.
> - Fix Stream Deck control-list delivery (#241).
> - Load available Ollama models live.
> - Fix display shades when switching Spaces (#240).
> …

### [release_3.8.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.1)
<sub>2026-12-07 · 14d ago</sub>

> Improvements and fixes：
> - Reliable shortcut notifications. Toggling a switch with a keyboard shortcut now shows a native macOS notification with the switch's new state. OnlySwitch asks for notification permission the first time, and no longer shows a notification when the switch action fails. (#239)
> - Steadier software dimming. Reduced brightness on displays using software dimming no longer flashes back to full brightness when you switch Spaces or enter and leave full-screen apps. (#240)
> Requires macOS 14.0 or later. Supports Apple Silicon and Intel Macs.

### [release_3.8.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.0)
<sub>2026-12-06 · 14d ago</sub>

> New features
> - Stream Deck integration. Toggle Keep Awake, Dark Mode, and Hide Desktop Icons from your Stream Deck. Each key shows the current state, including changes made from the OnlySwitch menu bar or macOS. Requires Stream Deck 7.1 or later and the separately installed OnlySwitch plugin.
> - Clearer widget states. Built-in and Evolution widgets now show whether each switch is on or off.
> - Auto-close for Screenshots & Record. Enable this option from the tab’s menu to dismiss the window when you click outside it or successfully copy or open a screenshot. The window stays open by default.
> - OnlyRemote trackpad support. Use your iPhone or iPad to move the pointer, click, drag, scroll, and perform multi-finger gestures on your Mac. Requires a compatible version of OnlyRemote and Accessibility permission for OnlySwitch.
> Improvements and fixes
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/ea87aa0c450ce604fa2f74a649f364c951e44980) | jacklandrin |
| 2026-12-19 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/266b6d1b65b2063fe3d41db48e3dffc5dbbfdd4a) | jacklandrin |
| 2026-12-19 | [StreamDeck: persist per-key switch selections using the inspector UUI…](https://github.com/jacklandrin/OnlySwitch/commit/50bcd9e1f3dba0c847e07feb25c2f2297fc8cb7f) | jacklandrin |
| 2026-12-19 | [fix: prevent duplicate Screen Test sessions and allow remote shutdown](https://github.com/jacklandrin/OnlySwitch/commit/1f2cd24865298cb70430252155dca6a44bd5fac7) | jacklandrin |
| 2026-12-12 | [feat: show Pomodoro countdown on the Remote](https://github.com/jacklandrin/OnlySwitch/commit/35ca0f0f1e419be813aa24da4266d5844d5a8136) | jacklandrin |
| 2026-12-12 | [feat: show Back Noises as a remote media player](https://github.com/jacklandrin/OnlySwitch/commit/df877d5a621d8c0009bc8d0c0c26e2377acf03f7) | jacklandrin |
| 2026-12-12 | [fix: keep dragged Customize control visible after drop](https://github.com/jacklandrin/OnlySwitch/commit/c09dd74f3d55d3e7c9da9253b944ed370b577664) | jacklandrin |
| 2026-12-12 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/f7cb58ea39e5ba36ba1fc196d9584d73dffaff7a) | jacklandrin |
| 2026-12-12 | [test: silence never-mutated warning in debug bypass forwarding test](https://github.com/jacklandrin/OnlySwitch/commit/41d32ffcb433764f188e6cc482fdcd7670f9317a) | jacklandrin |
| 2026-12-12 | [feat: react live to debug Plus paywall bypass toggle](https://github.com/jacklandrin/OnlySwitch/commit/7235ff491b2e16ad30e04d08a5ea142d2a7dc7c4) | jacklandrin |

[See all commits ↗](https://github.com/jacklandrin/OnlySwitch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jacklandrin/OnlySwitch.git
```
