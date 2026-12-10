# onehumanbeing/esp32-iphone-agent

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/onehumanbeing/esp32-iphone-agent)

> Manina AI: let an AI model use a real iPhone with a $7 ESP32: AirPlay eyes, USB HID hands, any OpenAI-compatible vision model. No Mac, no developer account, no jailbreak.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🛠 Apps & other |
| **Project** | — |
| **Why it's worth a look** | AI controls a real iPhone via a $7 ESP32 |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 6.1k |
| 🍴 **Forks** | 825 |
| 🐞 **Open issues + PRs** | [31](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 49% · C 19% · Kotlin 17% · C++ 7% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [v1.0.16](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.16) — 2026-12-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.5 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [v1.0.16](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.16) — Handsy 1.0.16 (TestFlight)
<sub>2026-12-06 · 4d ago</sub>

> **The app talks to the nearer server (Singapore or US) and reaches buttons low on the screen sooner.**
> - Server: the app measures the round trip to the Singapore and US gateways and uses the faster one; when one cannot be reached it falls back to the other. Settings › Model shows the server in use ("Singapore · 86 ms").
> - Pointer (Bluetooth): after the pointer is reset (a run's start, a swipe), a target in the lower half is reached from the bottom-left corner: about 0.65 s quicker per such tap, and it lands closer.
> - Replayed swipes say which way the finger moves, so they are no longer replayed backwards.
> - After the app switcher, `open` opens the app for real instead of answering "already open"; the Home Screen is recognized in more languages.
> - A busy or slow moment on the line no longer pauses the run: a call refused with a 5xx is asked again up to five times over about 25 s (it was once).
> …

### [cli-v0.1.9](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.9) — esp32agent 0.1.9
<sub>2026-12-06 · 4d ago</sub>

> esp32agent CLI 0.1.9. Install: see cli/README.md.

### [cli-v0.1.8](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.8) — esp32agent 0.1.8
<sub>2026-12-05 · 5d ago</sub>

> esp32agent CLI 0.1.8. Install: see cli/README.md.

### [cli-v0.1.7](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.7) — esp32agent 0.1.7
<sub>2026-12-05 · 5d ago</sub>

> esp32agent CLI 0.1.7. Install: see cli/README.md.

### [v1.0.15](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.15) — Handsy 1.0.15 (TestFlight)
<sub>2026-12-05 · 5d ago</sub>

> **Fewer wasted steps: the agent taps a screen that keeps moving instead of looking again, and it opens an app for real when it was switched away.**
> - A first target that keeps changing by itself (carousels, animations) is tapped instead of looked at again and again.
> - "Already open" is no longer taken on the steps' word alone: when the screen shows another app or the Home Screen, the model opens it again for real.
> - A lone button at the foot of the screen (Continue and the like) is tapped on its words; only a real tab bar's labels are lifted.
> - AssistiveTouch: a menu found open before a tap is closed first, and a faded button a tap already hit is moved aside. Moving it aside before strokes is in, behind a switch that is off for now.
> - App Store Get / Install is handled, and "already open" is said once per real open.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [docs(readme): add Try Manina-4B in browser top-bar link (#286)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/b4e34476659014872e6ce8291e188b3bcbc91000) | onehumanbeing |
| 2026-12-09 | [feat(hardware): add screwless 3D-printable case (.3mf) for XIAO ESP32…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7d6e3f1c44c240d9f9868e410a05a1115ec1395e) | onehumanbeing |
| 2026-12-07 | [Merge pull request #276 from onehumanbeing/docs/readme-manina-cli](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5e47d3b53785354a2c74f130b2ea91f2cf08d41a) | onehumanbeing |
| 2026-12-07 | [docs(readme): point to the released Manina CLI](https://github.com/onehumanbeing/esp32-iphone-agent/commit/62cc5a949da6b7ba21da8d753911a561430c39bf) | onehumanbeing |
| 2026-12-07 | [Merge pull request #274 from onehumanbeing/fix/composed-send](https://github.com/onehumanbeing/esp32-iphone-agent/commit/54796902b219835ea034aaab04c6d93d0324bc93) | onehumanbeing |
| 2026-12-07 | [Settings: ask before sending words the agent wrote (off by default)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/1e15233d168389380d28dbc48d557151c3dc46b1) | onehumanbeing |
| 2026-12-07 | [Merge pull request #273 from onehumanbeing/fix/any-blank](https://github.com/onehumanbeing/esp32-iphone-agent/commit/173248c00a5e5b249887a3764e23dc18c7515076) | onehumanbeing |
| 2026-12-07 | [Intents: any [words] is a blank only in newly typed instructions](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5c8ec38c9b27138fd505b5a7ee37aa31877122a3) | onehumanbeing |
| 2026-12-07 | [Merge branch 'pr271' into fix/any-blank](https://github.com/onehumanbeing/esp32-iphone-agent/commit/fec54d1b0c69a754631fbc5e038fa26186ebc805) | onehumanbeing |
| 2026-12-07 | [Merge pull request #272 from onehumanbeing/intent/keepers](https://github.com/onehumanbeing/esp32-iphone-agent/commit/11ca48e309a8c4db45bf60c73177fd24bc83947c) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
