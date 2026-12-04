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
| 🍴 **Forks** | 801 |
| 🐞 **Open issues + PRs** | [23](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 48% · C 20% · Kotlin 17% · C++ 7% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.7](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.7) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.7 MB |
| 🌐 **Website** | https://manina.ai?ref=github |

## 📦 Recent releases

### [android-app-0.2.7](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.7) — Manina AI for Android 0.2.7 (open-source build)
<sub>2026-12-04 · today</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model) or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Dark mode: tasks no longer stop with "this screen is protected" right after opening an app (an app starting in dark mode shows a black screen for a moment).
> - More accurate taps with the mouse pointer: a tap that landed on dark content (a calculator's digits) could hit the wrong spot and scramble a sum. The pointer now gets near the target first and looks again before clicking.
> Tested on a Redmi Note 11 5G (Android 13, HyperOS 1.0): pairing from scratch, then 15 different tasks, 14 passed. Also tested on Android 6, 11 and 12, see the table in the README.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> …

### [android-app-0.2.6](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.6) — Manina AI for Android 0.2.6 (open-source build)
<sub>2026-12-03 · today</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model) or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Alarms and timers: "set an alarm for 7:30" or "start a 3-minute timer" now works. Manina opens the Clock's own editor with the time filled in and taps save or start, instead of stopping at the time wheels.
> - Apps open on their first page, so a task no longer stalls because an app came back where it was left (for example Settings scrolled down).
> - Step names read in your language.
> Tested on a Redmi Note 11 5G (Android 12, MIUI 13): 15 different tasks, 14 passed. Not yet: dragging a slider such as screen brightness.
> …

### [android-app-0.2.5](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.5) — Manina AI for Android 0.2.5 (open-source build)
<sub>2026-12-03 · today</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model) or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Pairing in the app now finishes on Android 7–12 (before, it waited and said "cancelled" although the phone had paired).
> - Pairing shows what to do: confirm Android's prompt, and why it failed (the board takes a new phone only in the first 3 minutes after it turns on).
> - Xiaomi / Redmi / POCO: Home asks you to allow "Display pop-up windows while running in the background", so Manina opens apps directly. Without it, it now goes to the Home screen at once instead of retrying.
> Tested on a Redmi Note 11 5G (Android 11, MIUI 12.5, no Google services).
> …

### [v1.0.14](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.14) — Handsy 1.0.14 (TestFlight)
<sub>2026-12-02 · yesterday</sub>

> **Long tasks keep going, Safari opens reliably, and on iOS 27 the app can see the screen itself (Screen Recording), with no Mirroring.**
> - Screen Recording (iOS 27): Settings › Screen Source and the setup's See page offer Screen Recording beside Screen Mirroring. The app reads the screen on the phone itself, so steps start sooner; each run asks once to Share Entire Screen.
> - Long saved intents: a part with no step count no longer stops at 12 steps. It runs while the screen keeps changing and hands the rest of the task to the model when it stalls, instead of failing ("scroll Douyin for 15 minutes" stopped after about 3).
> - Safari and other apps are no longer called "not installed" when Spotlight's top hit is misread: it is read again at 3x (Safari tasks went from failing after 173 to 192 s to finishing in 43 to 94 s on an iPhone 13 Pro).
> - Feeds and lists: swiping on through videos or a list is not treated as going back and forth; like then swipe up on each video goes on.
> - `wait N full` lets the model wait the whole N seconds while the screen moves; after going Home, an app is no longer taken as already open.
> …

### [v1.0.13.1](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.13.1) — Handsy 1.0.13 build 29 (TestFlight)
<sub>2026-11-30 · 3d ago</sub>

> **Bring your own AI key and Manina AI still clicks for you; over USB the board taps exactly where it aims, with no calibration.**
> - Your own model (API key): Manina AI takes the plain steps (open, tap, type) by default and your model plans and checks, so runs on your own key are faster. A Manina AI key that is refused or out of credit is said once, and your model then takes every step of that run.
> - Faster own-model runs with DeepSeek: the screenshot goes after the text (DeepSeek answered in the step format far more often), plans keep their finished steps, Calculator is typed as one expression, and Chinese typed with a Latin word in it is read back.
> - Opening apps over Bluetooth is faster (about 11 s instead of 15 s at the median): the swipe home is judged by frames from after it, so it is no longer done twice for nothing.
> - A `clear` right after typing that went into no field says so, instead of "or it was already empty", so the model taps the field instead of clearing and typing again.
> - Firmware · App: the standard board's image has USB and Bluetooth HID in one (Settings › Board › Input), and over USB the absolute pointer: taps land where they are aimed, with no calibration (AssistiveTouch on). Settings › Board › Pointer (Absolute / Relative) or `ptrmode abs|rel` switches it over USB; switching restarts the board. Bluetooth mode keeps the relative pointer for now: the absolute one over Bluetooth could leave the screen stuck (#203).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [android 0.2.7: dark-mode launches, mouse taps on dark content (Androi…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/abaac922f89c86a0cb2c1da682da623e6990f0ce) | onehumanbeing |
| 2026-12-04 | [Tag manina.ai links with their source (ref=github / ref=skill / from=…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/502ec935b2cd2ef40f490f445c04faae9534ccba) | onehumanbeing |
| 2026-12-04 | [README: link the Midscene showcase to its manina.ai guide (#239)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/9856f937eafe3b1f11f841d17ad95d14520d72e8) | onehumanbeing |
| 2026-12-04 | [README: add Midscene E2E testing as a community integration (#238)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/e38c2376eaf2ac3aed8b2bbfb715e4341b88ea97) | onehumanbeing |
| 2026-12-03 | [android 0.2.6: alarms and timers, apps open on their first page (Andr…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/0cc0c93534ed7c61e94cb950e6d3ab1cf6972b2f) | onehumanbeing |
| 2026-12-03 | [feat(cli): resume the CLI's video from its last unit (stream on at <m…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/cd73c5a8bfe14938ab226bd1270997ad68531475) | kiwimaker |
| 2026-12-03 | [android README: tested phones (Android 6 Mi Note, Android 11 Redmi No…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/d025290120c5dde9959caaf668435f1c7286c731) | onehumanbeing |
| 2026-12-03 | [android 0.2.5 (9): in-app pairing finishes on Android 7-12; Xiaomi ap…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5b2b43c07a7b5bfd2be61fa838e6458787c0a66c) | onehumanbeing |
| 2026-12-03 | [docs: add Papers with Code iOSWorld (Vision-only) and ScreenSpot-v2 b…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/36938b18f0799d868b0c4cf25ca9abcf71f1532a) | onehumanbeing |
| 2026-12-02 | [App 1.0.14 · firmware 0.2.16 (TestFlight) (#228)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/4786f426f9d5ca6765b55a5e3ff20d3bde9f0bcf) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
