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
| 💻 **Languages** | Swift 78% · HTML 16% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `macos` `swiftui` `statusbar` `menubar-app` `notch` `audioplayer` `dark-mode` `pomodoro-timer` `shortcuts` `composable-architecture` `stagemanager` `widgetkit` `widgets` `ai` `ai-agents` `remote-control` `systemmonitor` `claude-code` `codex` `screenshot` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2021-11-30 |
| 📦 **Latest release** | [release_3.9.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 61.5 MB |
| 🌐 **Website** | https://onlyswitch.click/ |

## 📦 Recent releases

### [release_3.9.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.0)
<sub>2026-12-10 · today</sub>

> OnlySwitch 3.9.0 introduces a customizable Control Center-style OnlyControl dashboard and improves everyday controls.
> - Add, reorder, and resize OnlyControl modules for switches, media, Sound Mixer, brightness, system stats, and AI usage, with improved content fitting.
> - Hide Notch now uses a black overlay with dynamic and video wallpapers without rewriting the wallpaper, and restores wallpapers left by the previous implementation.
> - Fix Stream Deck control-list delivery (#241).
> - Load available Ollama models live.
> - Fix display shades when switching Spaces (#240).
> …

### [release_3.8.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.1)
<sub>2026-12-07 · 4d ago</sub>

> Improvements and fixes：
> - Reliable shortcut notifications. Toggling a switch with a keyboard shortcut now shows a native macOS notification with the switch's new state. OnlySwitch asks for notification permission the first time, and no longer shows a notification when the switch action fails. (#239)
> - Steadier software dimming. Reduced brightness on displays using software dimming no longer flashes back to full brightness when you switch Spaces or enter and leave full-screen apps. (#240)
> Requires macOS 14.0 or later. Supports Apple Silicon and Intel Macs.

### [release_3.8.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.0)
<sub>2026-12-06 · 5d ago</sub>

> New features
> - Stream Deck integration. Toggle Keep Awake, Dark Mode, and Hide Desktop Icons from your Stream Deck. Each key shows the current state, including changes made from the OnlySwitch menu bar or macOS. Requires Stream Deck 7.1 or later and the separately installed OnlySwitch plugin.
> - Clearer widget states. Built-in and Evolution widgets now show whether each switch is on or off.
> - Auto-close for Screenshots & Record. Enable this option from the tab’s menu to dismiss the window when you click outside it or successfully copy or open a screenshot. The window stays open by default.
> - OnlyRemote trackpad support. Use your iPhone or iPad to move the pointer, click, drag, scroll, and perform multi-finger gestures on your Mac. Requires a compatible version of OnlyRemote and Accessibility permission for OnlySwitch.
> Improvements and fixes
> …

### [beta_3.8.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/beta_3.8.0) _(pre-release)_
<sub>2026-11-16 · 25d ago</sub>

> New features:
> * Added a Display Brightness master switch in Settings → Display. Turn brightness controls off or back on without restarting OnlySwitch.
> * Added an opt-in “Control External Displays via DDC” setting, off by default. Displays without native brightness control use software dimming while DDC is off.
> Improvement:
> * Include both new display settings in settings backups.
> Bugfix:
> …

### [release_3.7.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.7.0) — 3.7.0
<sub>2026-11-16 · 25d ago</sub>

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
| 2026-12-11 | [bump plugin version](https://github.com/jacklandrin/OnlySwitch/commit/21ac33d78cf86b03683cc1e1afb2996ed297229f) | jacklandrin |
| 2026-12-11 | [docs: record Control Center editing plan and verification](https://github.com/jacklandrin/OnlySwitch/commit/3bc102e1ffba173de98d8893d99e270440104d8a) | jacklandrin |
| 2026-12-11 | [feat: adopt Control Center editing and categorized Customize gallery](https://github.com/jacklandrin/OnlySwitch/commit/581a47cca5ed4a7169c191b05bb65441a58dc3ca) | jacklandrin |
| 2026-12-11 | [docs: record Customize status and usage plan and verification](https://github.com/jacklandrin/OnlySwitch/commit/73176c50c9703c0d5e7a72cac98e4b28a568cce1) | jacklandrin |
| 2026-12-11 | [feat: add system status and agent usage to OnlyRemote Customize](https://github.com/jacklandrin/OnlySwitch/commit/f028bfb129067412d6f69088180e497b12d62c27) | jacklandrin |
| 2026-12-11 | [fix: keep Customize glass behind tile content](https://github.com/jacklandrin/OnlySwitch/commit/08364bee1b3373d18dc730a6c0a32665d10018b8) | jacklandrin |
| 2026-12-11 | [OnlyRemote Customize: scope save results and cancellation to their Ma…](https://github.com/jacklandrin/OnlySwitch/commit/6e0d70c950695729dfda4aba13a4d358e10b956d) | jacklandrin |
| 2026-12-11 | [docs: add the OnlyRemote Customize implementation plan](https://github.com/jacklandrin/OnlySwitch/commit/9985d71edd10c1beffdc5dd58d07af2fbcfb925f) | jacklandrin |
| 2026-12-11 | [OnlyRemote Customize: make edit actions reachable by VoiceOver on sli…](https://github.com/jacklandrin/OnlySwitch/commit/08dfcd312b0e36277323f9f99d7b701e6fc7ceaf) | jacklandrin |
| 2026-12-11 | [OnlyRemote: keep a slider release from changing the Mac after Plus la…](https://github.com/jacklandrin/OnlySwitch/commit/2a2cfe7a9bff18843ef0b8a27dfc502eac62f500) | jacklandrin |

[See all commits ↗](https://github.com/jacklandrin/OnlySwitch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jacklandrin/OnlySwitch.git
```
