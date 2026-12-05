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
| 🍴 **Forks** | 808 |
| 🐞 **Open issues + PRs** | [24](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 48% · C 20% · Kotlin 17% · C++ 7% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [v1.0.15](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.15) — 2026-12-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.9 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [v1.0.15](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.15) — Handsy 1.0.15 (TestFlight)
<sub>2026-12-05 · today</sub>

> **Fewer wasted steps: the agent taps a screen that keeps moving instead of looking again, and it opens an app for real when it was switched away.**
> - A first target that keeps changing by itself (carousels, animations) is tapped instead of looked at again and again.
> - "Already open" is no longer taken on the steps' word alone: when the screen shows another app or the Home Screen, the model opens it again for real.
> - A lone button at the foot of the screen (Continue and the like) is tapped on its words; only a real tab bar's labels are lifted.
> - AssistiveTouch: a menu found open before a tap is closed first, and a faded button a tap already hit is moved aside. Moving it aside before strokes is in, behind a switch that is off for now.
> - App Store Get / Install is handled, and "already open" is said once per real open.
> …

### [cli-v0.1.6](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.6) — esp32agent 0.1.6
<sub>2026-12-05 · today</sub>

> esp32agent CLI 0.1.6. Install: see cli/README.md.

### [android-app-0.2.7](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.7) — Manina AI for Android 0.2.7 (open-source build)
<sub>2026-12-04 · yesterday</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model) or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Dark mode: tasks no longer stop with "this screen is protected" right after opening an app (an app starting in dark mode shows a black screen for a moment).
> - More accurate taps with the mouse pointer: a tap that landed on dark content (a calculator's digits) could hit the wrong spot and scramble a sum. The pointer now gets near the target first and looks again before clicking.
> Tested on a Redmi Note 11 5G (Android 13, HyperOS 1.0): pairing from scratch, then 15 different tasks, 14 passed. Also tested on Android 6, 11 and 12, see the table in the README.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> …

### [android-app-0.2.6](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.6) — Manina AI for Android 0.2.6 (open-source build)
<sub>2026-12-03 · yesterday</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model) or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Alarms and timers: "set an alarm for 7:30" or "start a 3-minute timer" now works. Manina opens the Clock's own editor with the time filled in and taps save or start, instead of stopping at the time wheels.
> - Apps open on their first page, so a task no longer stalls because an app came back where it was left (for example Settings scrolled down).
> - Step names read in your language.
> Tested on a Redmi Note 11 5G (Android 12, MIUI 13): 15 different tasks, 14 passed. Not yet: dragging a slider such as screen brightness.
> …

### [android-app-0.2.5](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.5) — Manina AI for Android 0.2.5 (open-source build)
<sub>2026-12-03 · yesterday</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model) or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Pairing in the app now finishes on Android 7–12 (before, it waited and said "cancelled" although the phone had paired).
> - Pairing shows what to do: confirm Android's prompt, and why it failed (the board takes a new phone only in the first 3 minutes after it turns on).
> - Xiaomi / Redmi / POCO: Home asks you to allow "Display pop-up windows while running in the background", so Manina opens apps directly. Without it, it now goes to the Home screen at once instead of retrying.
> Tested on a Redmi Note 11 5G (Android 11, MIUI 12.5, no Google services).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [App 1.0.15 · firmware 0.2.17 (#248)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/0824dc0d9b973b8b71cd1abe3a53ad40e89f7656) | onehumanbeing |
| 2026-12-05 | [CLI npm 0.1.7 (binary cli-v0.1.6), dsh-esp32agent 0.1.5 (#247)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/41dab9ed857b3443bff51057ac46a458469db0d1) | onehumanbeing |
| 2026-12-05 | [Chinese typing: no ' syllable mark, and a pause around each commit (#…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/76f0838a73412006fd611d305df0b16faaaae805) | Laurel-11 |
| 2026-12-05 | [Notifications: a tap on one no longer crashes the app (#245)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/da03d0b654ca35507228e4038bd52b962de715bf) | Laurel-11 |
| 2026-12-04 | [android 0.2.7: dark-mode launches, mouse taps on dark content (Androi…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/abaac922f89c86a0cb2c1da682da623e6990f0ce) | onehumanbeing |
| 2026-12-04 | [Tag manina.ai links with their source (ref=github / ref=skill / from=…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/502ec935b2cd2ef40f490f445c04faae9534ccba) | onehumanbeing |
| 2026-12-04 | [README: link the Midscene showcase to its manina.ai guide (#239)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/9856f937eafe3b1f11f841d17ad95d14520d72e8) | onehumanbeing |
| 2026-12-04 | [README: add Midscene E2E testing as a community integration (#238)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/e38c2376eaf2ac3aed8b2bbfb715e4341b88ea97) | onehumanbeing |
| 2026-12-03 | [android 0.2.6: alarms and timers, apps open on their first page (Andr…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/0cc0c93534ed7c61e94cb950e6d3ab1cf6972b2f) | onehumanbeing |
| 2026-12-03 | [feat(cli): resume the CLI's video from its last unit (stream on at <m…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/cd73c5a8bfe14938ab226bd1270997ad68531475) | kiwimaker |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
