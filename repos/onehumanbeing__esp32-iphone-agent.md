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
| ⭐ **Stars** | 6.3k |
| 🍴 **Forks** | 866 |
| 🐞 **Open issues + PRs** | [34](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 51% · C 18% · Kotlin 17% · C++ 6% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.20](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.20) — 2026-12-19 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.1 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.20](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.20) — Manina AI for Android 0.2.20 (open-source build)
<sub>2026-12-19 · today</sub>

> **Android APK 0.2.20**
> - Reduces repeated taps on animated screens and checks whether an app opened.
> - Improves reconnection and Stop handling when the board disconnects.
> - Keeps gestures aligned after rotation or renewed screen sharing. You may need to recalibrate the mouse.
> - Explains when instructions are too long and keeps optional context within the planning limit.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.19](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.19) — Manina AI for Android 0.2.19 (open-source build)
<sub>2026-12-18 · yesterday</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - A run's steps now show while it runs: open it from Runs or tap the Now card on Home, and each new step appears as it is taken. Before, a run opened while it was going on showed "No steps were taken" until it was closed and opened again.
> - Once the run ends, its replay has every step, without reopening it.
> - In Runs, the run going on shows its steps so far, the time since it began and its newest screen.
> - A run that stops before its first step (for example, when the board can't be reached) now says so, next to the reason, instead of pointing to an empty replay.
> …

### [android-app-0.2.18](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.18) — Manina AI for Android 0.2.18 (open-source build)
<sub>2026-12-17 · 3d ago</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Mouse calibration no longer reads every click one status bar too low on phones where the app sits below the status bar, so taps after calibration land where Manina aims.
> - When Back or Home does nothing on a screen (an app that keeps the Back key for itself, or three-button navigation), Manina is pointed at the app's own back arrow or the navigation bar's buttons.
> - Typing that didn't reach a field (keys sent while it was still taking focus, such as a browser's address bar) is typed again over the field, then pasted. If nothing still shows, Manina asks you.
> - A screen the phone blurs for screen sharing is now noticed. Manina asks you to turn that protection off or do the step yourself, instead of acting on a screen it can't read.
> …

### [android-app-0.2.17](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.17) — Manina AI for Android 0.2.17 (open-source build)
<sub>2026-12-17 · 3d ago</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Signing in no longer gives up after 10 minutes. On a slow network, waiting for the emailed code could take longer, and Allow then ended on "can't reach this page". The app now waits until you finish or tap Cancel.
> - Not the Google Play build. It has the same app id but a different signature, so uninstall one before installing the other.
> - See [android/README.md](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/android) for setup.
> 开源版安卓 App（Android 6.0 及以上），配你自己的模型服务商 key、manina.ai 账号或 Manina 密钥使用。板子需要刷安卓固件：`android/firmware/build.sh <端口>`。
> …

### [android-app-0.2.16](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.16) — Manina AI for Android 0.2.16 (open-source build)
<sub>2026-12-17 · 3d ago</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Home works on phones whose system ignores the board's Home key: after the key, Manina also opens the launcher itself where the phone allows it.
> - When an app launch doesn't show on screen, Manina no longer turns every later "open" in the task into a Home press. It tells the model, which can go Home and tap the icon; if the same app fails to open a second time, Manina asks you to open it.
> - A step like "Open Clock, then tap Alarm" opens Clock, not an app named after the whole line.
> - A screen hidden from screen sharing (a password field, a protected app, or the phone's own screen-sharing protection) no longer ends the task. Manina asks you to do that step yourself, then carries on when you tap Continue.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [Clarify MIT notices and voluntary attribution in both READMEs](https://github.com/onehumanbeing/esp32-iphone-agent/commit/b099a8e6e64b85419bf837d68852e52b5011f7a6) | onehumanbeing |
| 2026-12-19 | [Check iPhone and iPad builds and tests on README changes](https://github.com/onehumanbeing/esp32-iphone-agent/commit/57934c8fba7102d097301e0a10e1fac4faf07547) | onehumanbeing |
| 2026-12-19 | [Link to the Manina CLI guide for Skydive for phones](https://github.com/onehumanbeing/esp32-iphone-agent/commit/c8e98133242140deb293e30a1bf39675c0617f74) | onehumanbeing |
| 2026-12-19 | [Merge pull request #308 from onehumanbeing/ios-1.0.25](https://github.com/onehumanbeing/esp32-iphone-agent/commit/31a6e35fe602d00428e17497704f52cf9cafe66c) | onehumanbeing |
| 2026-12-19 | [Merge branch 'main' into ios-1.0.25](https://github.com/onehumanbeing/esp32-iphone-agent/commit/920c0ed9492e3a221ce46307e3734993bbbc8c9a) | onehumanbeing |
| 2026-12-19 | [Improve Android input reliability for 0.2.20 (#309)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/3329171eabef25941d1e09ca4113c092d8b54eed) | onehumanbeing |
| 2026-12-19 | [iOS 1.0.25: add the optional Manina keyboard and update the agent and…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/2b29f2b8f9dc6d56f68ad43639237d576100a913) | onehumanbeing |
| 2026-12-18 | [Link the Manina API in new Android and iOS GitHub releases](https://github.com/onehumanbeing/esp32-iphone-agent/commit/72a079336eed90a0de51de4cc8e7b10c2cf28ebf) | onehumanbeing |
| 2026-12-18 | [Link the Manina APIs and testing plugins from the READMEs and include…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/b56f9cc7003c0d1887a495addb42ffe077f538d0) | onehumanbeing |
| 2026-12-18 | [android 0.2.19: a run's steps show while it runs and stay after it en…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/6c79c50d527b61f862943f9142478866fda36813) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
