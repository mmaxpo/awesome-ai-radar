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
| 🍴 **Forks** | 254 |
| 🐞 **Open issues + PRs** | [26](https://github.com/jacklandrin/OnlySwitch/issues) |
| 💻 **Languages** | Swift 80% · HTML 14% · JavaScript 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `macos` `swiftui` `statusbar` `menubar-app` `notch` `audioplayer` `dark-mode` `pomodoro-timer` `shortcuts` `composable-architecture` `stagemanager` `widgetkit` `widgets` `ai` `ai-agents` `remote-control` `systemmonitor` `claude-code` `codex` `screenshot` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2021-11-30 |
| 📦 **Latest release** | [release_3.9.2](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.2) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 63.8 MB |
| 🌐 **Website** | https://onlyswitch.click/ |

## 📦 Recent releases

### [release_3.9.2](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.2)
<sub>2026-12-19 · 4d ago</sub>

> OnlySwitch 3.9.2 fixes Screen Test and Stream Deck controls and adds more ways to use OnlySwitch Remote.
> - Screen Test now opens only once, even if you start it repeatedly. You can also end a running test from Remote.
> - The Stream Deck plugin now remembers the switch selected for each key. Install the updated plugin from the assets below.
> - In the companion Remote app, you can see the Pomodoro countdown and control Back Noises as a media player. Dragged controls stay visible after you drop them in Customize.
> Requires macOS 14 or later on Apple silicon or Intel. Remote interface changes require the corresponding companion app update.

### [release_3.9.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.1)
<sub>2026-12-12 · 11d ago</sub>

> OnlySwitch 3.9.1 improves status updates and the Customize experience for the companion Remote app.
> - Keep Customize control status fresh when switching pages or changing layouts.
> - Localize temperature values and improve the AI usage hint while editing Customize.
> - Include the OnlySwitch Stream Deck plugin as a download below for Keep Awake, Dark Mode, and Hide Desktop Icons.
> Requires macOS 14 or later. Supports Apple Silicon and Intel Macs. Remote app UI improvements require the corresponding companion app update.

### [release_3.9.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.0)
<sub>2026-12-10 · 13d ago</sub>

> OnlySwitch 3.9.0 introduces a customizable Control Center-style OnlyControl dashboard and improves everyday controls.
> - Add, reorder, and resize OnlyControl modules for switches, media, Sound Mixer, brightness, system stats, and AI usage, with improved content fitting.
> - Hide Notch now uses a black overlay with dynamic and video wallpapers without rewriting the wallpaper, and restores wallpapers left by the previous implementation.
> - Fix Stream Deck control-list delivery (#241).
> - Load available Ollama models live.
> - Fix display shades when switching Spaces (#240).
> …

### [release_3.8.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.1)
<sub>2026-12-07 · 17d ago</sub>

> Improvements and fixes：
> - Reliable shortcut notifications. Toggling a switch with a keyboard shortcut now shows a native macOS notification with the switch's new state. OnlySwitch asks for notification permission the first time, and no longer shows a notification when the switch action fails. (#239)
> - Steadier software dimming. Reduced brightness on displays using software dimming no longer flashes back to full brightness when you switch Spaces or enter and leave full-screen apps. (#240)
> Requires macOS 14.0 or later. Supports Apple Silicon and Intel Macs.

### [release_3.8.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.0)
<sub>2026-12-06 · 17d ago</sub>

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
| 2026-12-23 | [fix: recheck consent before sending and drop outdated Screen Guide hi…](https://github.com/jacklandrin/OnlySwitch/commit/4ca1f659b4a42fd59b25b6e09a740d8f31c172e2) | jacklandrin |
| 2026-12-23 | [fix: correct the Spanish name for capturing the whole display](https://github.com/jacklandrin/OnlySwitch/commit/37261752ad4b962b78db249d7e9a0fd06543ea4a) | jacklandrin |
| 2026-12-23 | [fix: send Ollama requests to the host the settings show](https://github.com/jacklandrin/OnlySwitch/commit/2dde1930bf1445ea392551bd801ec23971946807) | jacklandrin |
| 2026-12-23 | [fix: refresh the shared Codex session once across runtimes](https://github.com/jacklandrin/OnlySwitch/commit/a5671d7e4b96336190b802d9c50e86ecfaabf6c3) | jacklandrin |
| 2026-12-23 | [docs: describe Screen Guide in the architecture notes](https://github.com/jacklandrin/OnlySwitch/commit/842fc9a0ca3b01ed3980e659ee869eea59bf3e6b) | jacklandrin |
| 2026-12-23 | [feat: add Screen Guide settings](https://github.com/jacklandrin/OnlySwitch/commit/732243626245d89c38451994febf03cc91c275b9) | jacklandrin |
| 2026-12-23 | [feat: ask about the screen from a shortcut or the desktop pet](https://github.com/jacklandrin/OnlySwitch/commit/3226e49ea37863963eaeca330a2eca14792dfef0) | jacklandrin |
| 2026-12-23 | [feat: add the Screen Guide bubble and its translations](https://github.com/jacklandrin/OnlySwitch/commit/f85f14c871a5a9e3093322c07c76a13809d0009b) | jacklandrin |
| 2026-12-23 | [fix: bound every Screen Guide accessibility query with the messaging …](https://github.com/jacklandrin/OnlySwitch/commit/eebc0043b12450365c9860b25335b0e1f16025a1) | jacklandrin |
| 2026-12-23 | [feat: extend Sound Wave to Apple Music, Spotify and the macOS Dock](https://github.com/jacklandrin/OnlySwitch/commit/a628267eaa99cfa2ec18758c0329d78974fb4fc9) | jacklandrin |

[See all commits ↗](https://github.com/jacklandrin/OnlySwitch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jacklandrin/OnlySwitch.git
```
