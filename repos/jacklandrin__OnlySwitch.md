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
| 🍴 **Forks** | 260 |
| 🐞 **Open issues + PRs** | [23](https://github.com/jacklandrin/OnlySwitch/issues) |
| 💻 **Languages** | Swift 79% · HTML 17% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `macos` `swiftui` `statusbar` `menubar-app` `notch` `audioplayer` `dark-mode` `pomodoro-timer` `shortcuts` `composable-architecture` `stagemanager` `widgetkit` `ai` `ai-agents` `remote-control` `systemmonitor` `claude-code` `codex` `screenshot` `home-assistant` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2021-11-30 |
| 📦 **Latest release** | [release_3.11.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.11.0) — 2027-01-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 69.6 MB |
| 🌐 **Website** | https://onlyswitch.click/ |

## 📦 Recent releases

### [release_3.11.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.11.0)
<sub>2027-01-01 · today</sub>

> OnlySwitch 3.11.0 brings Home Assistant to your menu bar, adds menu bar spacing and makes System Monitor more detailed.
> - **Home Assistant:** connect to your server and choose which devices to show in a new tab or place in the Only Control layout. You can operate lights, switches, fans, scenes, scripts and buttons. Other devices show their state.
> - **Menu Bar Spacing** lets you adjust the space between menu bar icons.
> - **System Monitor** shows the usage of each CPU core, more GPU details and the apps using the most memory, in a more compact layout. Its menu bar metrics now share one item.
> - **Hide Menu Bar Icons:** the second row stays open after you choose an icon, and menus open below the icon where possible. If icons can't be hidden, OnlySwitch now explains why.
> - **Model Providers** now supports AI/ML API in the OpenAI-compatible settings. Thanks to @Lookoff-AIMLAPI and @afzalsag for contributing.
> …

### [release_3.10.3](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.10.3)
<sub>2026-12-28 · 4d ago</sub>

> OnlySwitch 3.10.3 keeps hidden menu bar icons hidden after sleep and adds two OpenAI-compatible services.
> - **Hide Menu Bar Icons:** on macOS 27, hidden icons could reappear after your Mac slept, its lid closed or its screen locked. They now stay hidden.
> - **Model Providers** now supports TrustedRouter and MartLLM in the OpenAI-compatible settings. Thanks to @jperla and @al-global-tech for contributing.
> OnlySwitch supports Apple silicon and Intel Macs running macOS 14 or later. The Stream Deck plugin is unchanged from 3.10.2 and requires Stream Deck 7.1 or later.

### [release_3.10.2](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.10.2)
<sub>2026-12-27 · 6d ago</sub>

> OnlySwitch 3.10.2 improves Only Control in full-screen Spaces and fixes how Hide Windows restores your apps.
> - **Full-screen apps:** Only Control now opens over other apps in full screen. After you use Hide Windows, the classic popover also continues to open over them.
> - **Hide Windows** now brings apps back in their previous order, with the app you were using in front.
> - **Screenshots:** when a new screenshot opens Only Control, your typing stays in the app you're using.
> OnlySwitch supports Apple silicon and Intel Macs running macOS 14 or later. The Stream Deck plugin is unchanged from 3.10.1 and requires Stream Deck 7.1 or later.

### [release_3.10.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.10.1)
<sub>2026-12-26 · 6d ago</sub>

> OnlySwitch 3.10.1 adds continuous conversation to Skywalk and fixes issues with model selection and settings.
> - **Continuous conversation** is available with Codex and Ollama and is off by default. Once enabled, tap the talk shortcut to start listening and tap again to stop. You can interrupt a spoken reply when echo cancellation is working. Holding the shortcut still works as before.
> - **Coding tools** now work with Skywalk actions in editors and coding apps such as Xcode, VS Code and Codex. With the optional Orca integration enabled, review a proposed task and click Create to start it in Orca.
> - **Web scrolling** works on more pages, including in Safari. Skywalk also recognizes more scrolling requests without calling a model.
> - **Model Providers** fixes model selection and API key saving, explains failed checks and lists models from OpenAI-compatible services.
> - **Settings** pages now reflect changes immediately.
> …

### [release_3.10.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.10.0)
<sub>2026-12-25 · 7d ago</sub>

> OnlySwitch 3.10.0 introduces Skywalk and adds new ways to find settings, monitor your Mac, and use your menu bar.
> - **Skywalk (macOS 26 or later)** lets you ask about the screen by voice or text and get step-by-step guidance. Enable actions to run or resume tasks across apps. Risky steps ask for confirmation, and you approve anything Skywalk saves to memory.
> - **Settings search** finds settings from the sidebar and jumps to the matching page.
> - **System Monitor** shows charge, charging status, and estimated time remaining on Macs with a built-in battery.
> - **A second menu bar row (macOS 15 or later)** gives hidden menu bar icons a separate row.
> - **Sound Wave** visualizes Apple Music and Spotify playback, with a Dock visualization on macOS 26 or later.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [update README](https://github.com/jacklandrin/OnlySwitch/commit/587b090c66edb1349a124926ce6d62ece60ede8d) | jacklandrin |
| 2027-01-01 | [fix: show the real brightness soon after a slider is released](https://github.com/jacklandrin/OnlySwitch/commit/13ab1c90bac0e781853d0253d68bbbbee49fc5c3) | jacklandrin |
| 2027-01-01 | [bump OnlyRemote version](https://github.com/jacklandrin/OnlySwitch/commit/f4474c2061f9d06067e26113cdad527fc1e869ed) | jacklandrin |
| 2027-01-01 | [Keep parallel tests from refreshing each other's Only Control](https://github.com/jacklandrin/OnlySwitch/commit/d28e00bd052caa5d1a6ad847478111c382b30505) | jacklandrin |
| 2027-01-01 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/07575f19a5b5cbe6b6542231006895ce55806120) | jacklandrin |
| 2027-01-01 | [docs: thank recent contributors in the READMEs](https://github.com/jacklandrin/OnlySwitch/commit/2d23b40d358c145f6f22517fe55fbc601399d667) | jacklandrin |
| 2027-01-01 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/723f342c80964f1fb68cd5b1e57bbc001aff102b) | jacklandrin |
| 2027-01-01 | [Bring Home Assistant devices to OnlyRemote](https://github.com/jacklandrin/OnlySwitch/commit/04de86ee9482c4cba8d14276d3bab57c234fe98e) | jacklandrin |
| 2027-01-01 | [Draw the Dock sound wave at 20 frames per second](https://github.com/jacklandrin/OnlySwitch/commit/7a726978bd5a59a05285c74726193ac2176b4cdd) | jacklandrin |
| 2027-01-01 | [Reduce the polling cost of the desktop pet](https://github.com/jacklandrin/OnlySwitch/commit/077e113ec5f91e2d88336d1198340f73066a6399) | jacklandrin |

[See all commits ↗](https://github.com/jacklandrin/OnlySwitch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jacklandrin/OnlySwitch.git
```
