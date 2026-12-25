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
| 💻 **Languages** | Swift 83% · HTML 13% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `macos` `swiftui` `statusbar` `menubar-app` `notch` `audioplayer` `dark-mode` `pomodoro-timer` `shortcuts` `composable-architecture` `stagemanager` `widgetkit` `widgets` `ai` `ai-agents` `remote-control` `systemmonitor` `claude-code` `codex` `screenshot` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2021-11-30 |
| 📦 **Latest release** | [release_3.9.2](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.2) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 66.3 MB |
| 🌐 **Website** | https://onlyswitch.click/ |

## 📦 Recent releases

### [release_3.9.2](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.2)
<sub>2026-12-19 · 5d ago</sub>

> OnlySwitch 3.9.2 fixes Screen Test and Stream Deck controls and adds more ways to use OnlySwitch Remote.
> - Screen Test now opens only once, even if you start it repeatedly. You can also end a running test from Remote.
> - The Stream Deck plugin now remembers the switch selected for each key. Install the updated plugin from the assets below.
> - In the companion Remote app, you can see the Pomodoro countdown and control Back Noises as a media player. Dragged controls stay visible after you drop them in Customize.
> Requires macOS 14 or later on Apple silicon or Intel. Remote interface changes require the corresponding companion app update.

### [release_3.9.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.1)
<sub>2026-12-12 · 12d ago</sub>

> OnlySwitch 3.9.1 improves status updates and the Customize experience for the companion Remote app.
> - Keep Customize control status fresh when switching pages or changing layouts.
> - Localize temperature values and improve the AI usage hint while editing Customize.
> - Include the OnlySwitch Stream Deck plugin as a download below for Keep Awake, Dark Mode, and Hide Desktop Icons.
> Requires macOS 14 or later. Supports Apple Silicon and Intel Macs. Remote app UI improvements require the corresponding companion app update.

### [release_3.9.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.0)
<sub>2026-12-10 · 14d ago</sub>

> OnlySwitch 3.9.0 introduces a customizable Control Center-style OnlyControl dashboard and improves everyday controls.
> - Add, reorder, and resize OnlyControl modules for switches, media, Sound Mixer, brightness, system stats, and AI usage, with improved content fitting.
> - Hide Notch now uses a black overlay with dynamic and video wallpapers without rewriting the wallpaper, and restores wallpapers left by the previous implementation.
> - Fix Stream Deck control-list delivery (#241).
> - Load available Ollama models live.
> - Fix display shades when switching Spaces (#240).
> …

### [release_3.8.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.1)
<sub>2026-12-07 · 18d ago</sub>

> Improvements and fixes：
> - Reliable shortcut notifications. Toggling a switch with a keyboard shortcut now shows a native macOS notification with the switch's new state. OnlySwitch asks for notification permission the first time, and no longer shows a notification when the switch action fails. (#239)
> - Steadier software dimming. Reduced brightness on displays using software dimming no longer flashes back to full brightness when you switch Spaces or enter and leave full-screen apps. (#240)
> Requires macOS 14.0 or later. Supports Apple Silicon and Intel Macs.

### [release_3.8.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.8.0)
<sub>2026-12-06 · 18d ago</sub>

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
| 2026-12-25 | [feat: let Skywalk ask again when a spoken confirmation is unclear](https://github.com/jacklandrin/OnlySwitch/commit/66cb29c36ab46ecde89f3f8926f959c65dddc339) | jacklandrin |
| 2026-12-25 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/e6e2f0599248153236d85782b248548469bd4876) | jacklandrin |
| 2026-12-25 | [feat: confirm Skywalk steps by voice and finish erasing with small mo…](https://github.com/jacklandrin/OnlySwitch/commit/2d405790b57012f826a8b28cb45bc5a19aa4eb15) | jacklandrin |
| 2026-12-25 | [fix: read Tailscale's status when launched outside a terminal](https://github.com/jacklandrin/OnlySwitch/commit/65aeb892bc74b67e08e6a0633bab5d0eb05c7339) | jacklandrin |
| 2026-12-25 | [fix: let Skywalk erase under Freeform's open tool popover](https://github.com/jacklandrin/OnlySwitch/commit/a75a0a66456ad907617532fea3baad6eef976ea7) | jacklandrin |
| 2026-12-25 | [fix: keep small models from going in circles with Skywalk's eraser](https://github.com/jacklandrin/OnlySwitch/commit/4ab9c465681dc4ffa762a5d06e2c81376347c4ca) | jacklandrin |
| 2026-12-24 | [fix: stop crashing on Apple Music covers](https://github.com/jacklandrin/OnlySwitch/commit/7627fd618a977624552113bc5f0924604366bb41) | jacklandrin |
| 2026-12-24 | [fix: let local models draw with Skywalk](https://github.com/jacklandrin/OnlySwitch/commit/bc9585582922d91a1f294da7b209d83904ac976e) | jacklandrin |
| 2026-12-24 | [fix: keep Skywalk runs going when the model is busy and name used-up …](https://github.com/jacklandrin/OnlySwitch/commit/19d649277df7d58053df520b4551065f1b2d1876) | jacklandrin |
| 2026-12-24 | [feat: let Skywalk erase after a confirmation and see the desktop pet](https://github.com/jacklandrin/OnlySwitch/commit/248b7e9a895d1c0c0d6b13fffff8189ab8edf3fa) | jacklandrin |

[See all commits ↗](https://github.com/jacklandrin/OnlySwitch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jacklandrin/OnlySwitch.git
```
