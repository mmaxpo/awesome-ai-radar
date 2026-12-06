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
| ⭐ **Stars** | 5.9k |
| 🍴 **Forks** | 811 |
| 🐞 **Open issues + PRs** | [27](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 48% · C 20% · Kotlin 17% · C++ 7% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [cli-v0.1.9](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.9) — 2026-12-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.0 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [cli-v0.1.9](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.9) — esp32agent 0.1.9
<sub>2026-12-06 · today</sub>

> esp32agent CLI 0.1.9. Install: see cli/README.md.

### [cli-v0.1.8](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.8) — esp32agent 0.1.8
<sub>2026-12-05 · today</sub>

> esp32agent CLI 0.1.8. Install: see cli/README.md.

### [cli-v0.1.7](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.7) — esp32agent 0.1.7
<sub>2026-12-05 · today</sub>

> esp32agent CLI 0.1.7. Install: see cli/README.md.

### [v1.0.15](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.15) — Handsy 1.0.15 (TestFlight)
<sub>2026-12-05 · yesterday</sub>

> **Fewer wasted steps: the agent taps a screen that keeps moving instead of looking again, and it opens an app for real when it was switched away.**
> - A first target that keeps changing by itself (carousels, animations) is tapped instead of looked at again and again.
> - "Already open" is no longer taken on the steps' word alone: when the screen shows another app or the Home Screen, the model opens it again for real.
> - A lone button at the foot of the screen (Continue and the like) is tapped on its words; only a real tab bar's labels are lifted.
> - AssistiveTouch: a menu found open before a tap is closed first, and a faded button a tap already hit is moved aside. Moving it aside before strokes is in, behind a switch that is off for now.
> - App Store Get / Install is handled, and "already open" is said once per real open.
> …

### [cli-v0.1.6](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.6) — esp32agent 0.1.6
<sub>2026-12-05 · yesterday</sub>

> esp32agent CLI 0.1.6. Install: see cli/README.md.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Replay says the finger's direction; open after the app switcher opens…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/4ed4c00f724535380eef908bccab712673322634) | onehumanbeing |
| 2026-12-06 | [CLI 0.1.9: no blind second swipe Home; serve keeps the daemon up (#252)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7b1c539b672dafdd3f08c80a5770aa21a4c600ae) | onehumanbeing |
| 2026-12-05 | [CLI 0.1.8: go Home over Bluetooth without Cmd+H; swipe flick (#251)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7eef5d1a005a9179e169142529612d092b8818a1) | onehumanbeing |
| 2026-12-05 | [CLI npm 0.1.8 (binary cli-v0.1.7: esp32agent serve), dsh-esp32agent 0…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/da96933dd019c472343f0909fe549ae6b761a047) | onehumanbeing |
| 2026-12-05 | [cli: esp32agent serve, the MCP tools for an agent on another computer…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/a5bea00d7f6dfa7eae0e09392a8c4e6d10faab81) | onehumanbeing |
| 2026-12-05 | [App 1.0.15 · firmware 0.2.17 (#248)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/0824dc0d9b973b8b71cd1abe3a53ad40e89f7656) | onehumanbeing |
| 2026-12-05 | [CLI npm 0.1.7 (binary cli-v0.1.6), dsh-esp32agent 0.1.5 (#247)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/41dab9ed857b3443bff51057ac46a458469db0d1) | onehumanbeing |
| 2026-12-05 | [Chinese typing: no ' syllable mark, and a pause around each commit (#…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/76f0838a73412006fd611d305df0b16faaaae805) | Laurel-11 |
| 2026-12-05 | [Notifications: a tap on one no longer crashes the app (#245)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/da03d0b654ca35507228e4038bd52b962de715bf) | Laurel-11 |
| 2026-12-04 | [android 0.2.7: dark-mode launches, mouse taps on dark content (Androi…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/abaac922f89c86a0cb2c1da682da623e6990f0ce) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
