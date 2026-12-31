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
| 🍴 **Forks** | 259 |
| 🐞 **Open issues + PRs** | [28](https://github.com/jacklandrin/OnlySwitch/issues) |
| 💻 **Languages** | Swift 77% · HTML 19% · JavaScript 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `macos` `swiftui` `statusbar` `menubar-app` `notch` `audioplayer` `dark-mode` `pomodoro-timer` `shortcuts` `composable-architecture` `stagemanager` `widgetkit` `widgets` `ai` `ai-agents` `remote-control` `systemmonitor` `claude-code` `codex` `screenshot` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2021-11-30 |
| 📦 **Latest release** | [release_3.10.3](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.10.3) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 65.2 MB |
| 🌐 **Website** | https://onlyswitch.click/ |

## 📦 Recent releases

### [release_3.10.3](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.10.3)
<sub>2026-12-28 · 2d ago</sub>

> OnlySwitch 3.10.3 keeps hidden menu bar icons hidden after sleep and adds two OpenAI-compatible services.
> - **Hide Menu Bar Icons:** on macOS 27, hidden icons could reappear after your Mac slept, its lid closed or its screen locked. They now stay hidden.
> - **Model Providers** now supports TrustedRouter and MartLLM in the OpenAI-compatible settings. Thanks to @jperla and @al-global-tech for contributing.
> OnlySwitch supports Apple silicon and Intel Macs running macOS 14 or later. The Stream Deck plugin is unchanged from 3.10.2 and requires Stream Deck 7.1 or later.

### [release_3.10.2](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.10.2)
<sub>2026-12-27 · 4d ago</sub>

> OnlySwitch 3.10.2 improves Only Control in full-screen Spaces and fixes how Hide Windows restores your apps.
> - **Full-screen apps:** Only Control now opens over other apps in full screen. After you use Hide Windows, the classic popover also continues to open over them.
> - **Hide Windows** now brings apps back in their previous order, with the app you were using in front.
> - **Screenshots:** when a new screenshot opens Only Control, your typing stays in the app you're using.
> OnlySwitch supports Apple silicon and Intel Macs running macOS 14 or later. The Stream Deck plugin is unchanged from 3.10.1 and requires Stream Deck 7.1 or later.

### [release_3.10.1](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.10.1)
<sub>2026-12-26 · 4d ago</sub>

> OnlySwitch 3.10.1 adds continuous conversation to Skywalk and fixes issues with model selection and settings.
> - **Continuous conversation** is available with Codex and Ollama and is off by default. Once enabled, tap the talk shortcut to start listening and tap again to stop. You can interrupt a spoken reply when echo cancellation is working. Holding the shortcut still works as before.
> - **Coding tools** now work with Skywalk actions in editors and coding apps such as Xcode, VS Code and Codex. With the optional Orca integration enabled, review a proposed task and click Create to start it in Orca.
> - **Web scrolling** works on more pages, including in Safari. Skywalk also recognizes more scrolling requests without calling a model.
> - **Model Providers** fixes model selection and API key saving, explains failed checks and lists models from OpenAI-compatible services.
> - **Settings** pages now reflect changes immediately.
> …

### [release_3.10.0](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.10.0)
<sub>2026-12-25 · 5d ago</sub>

> OnlySwitch 3.10.0 introduces Skywalk and adds new ways to find settings, monitor your Mac, and use your menu bar.
> - **Skywalk (macOS 26 or later)** lets you ask about the screen by voice or text and get step-by-step guidance. Enable actions to run or resume tasks across apps. Risky steps ask for confirmation, and you approve anything Skywalk saves to memory.
> - **Settings search** finds settings from the sidebar and jumps to the matching page.
> - **System Monitor** shows charge, charging status, and estimated time remaining on Macs with a built-in battery.
> - **A second menu bar row (macOS 15 or later)** gives hidden menu bar icons a separate row.
> - **Sound Wave** visualizes Apple Music and Spotify playback, with a Dock visualization on macOS 26 or later.
> …

### [release_3.9.2](https://github.com/jacklandrin/OnlySwitch/releases/tag/release_3.9.2)
<sub>2026-12-19 · 11d ago</sub>

> OnlySwitch 3.9.2 fixes Screen Test and Stream Deck controls and adds more ways to use OnlySwitch Remote.
> - Screen Test now opens only once, even if you start it repeatedly. You can also end a running test from Remote.
> - The Stream Deck plugin now remembers the switch selected for each key. Install the updated plugin from the assets below.
> - In the companion Remote app, you can see the Pomodoro countdown and control Back Noises as a media player. Dragged controls stay visible after you drop them in Customize.
> Requires macOS 14 or later on Apple silicon or Intel. Remote interface changes require the corresponding companion app update.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [Show voice-controlled drawing in the OnlyRemote 1.11.0 launch campaign](https://github.com/jacklandrin/OnlySwitch/commit/141622afb5af2f3026218ec91f6dd57c4c24c8d3) | jacklandrin |
| 2026-12-28 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/687d9fea0007638a51f1c54daccf42e2aec8fce9) | jacklandrin |
| 2026-12-28 | [docs: describe model providers and OpenAI-compatible services](https://github.com/jacklandrin/OnlySwitch/commit/257f5932e2f08e3052539ae62da7653c8a570672) | jacklandrin |
| 2026-12-28 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/383848a24ce752d791c2a3e7966eb4ba24457492) | jacklandrin |
| 2026-12-28 | [Keep menu bar icons hidden across sleep and lock](https://github.com/jacklandrin/OnlySwitch/commit/0d4fb04d472b4c0fdde31421a4c99b3c8aba6083) | jacklandrin |
| 2026-12-28 | [Merge pull request #247 from al-global-tech/add-martllm](https://github.com/jacklandrin/OnlySwitch/commit/d16beeec6d8beac51564721c50eff66e965c4a62) | jacklandrin |
| 2026-12-27 | [Support MartLLM in the OpenAI-compatible settings](https://github.com/jacklandrin/OnlySwitch/commit/3032e1a9f940019a72e7b705494dd36623bd4e72) | al-global-tech |
| 2026-12-27 | [bump version](https://github.com/jacklandrin/OnlySwitch/commit/6cfe0556e1b8e97d01c23c5b1f5364e6346d6d15) | jacklandrin |
| 2026-12-27 | [Merge pull request #246 from jperla/add-trustedrouter](https://github.com/jacklandrin/OnlySwitch/commit/582bb6a5e4131d6d26bc2f14148b0e1325ee1af5) | jacklandrin |
| 2026-12-27 | [Support TrustedRouter in the OpenAI-compatible settings](https://github.com/jacklandrin/OnlySwitch/commit/5ce81c23694507dd18ca56d92192c45543c2b64d) | jperla |

[See all commits ↗](https://github.com/jacklandrin/OnlySwitch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/jacklandrin/OnlySwitch.git
```
