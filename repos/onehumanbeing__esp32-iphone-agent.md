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
| ⭐ **Stars** | 6.2k |
| 🍴 **Forks** | 851 |
| 🐞 **Open issues + PRs** | [33](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 49% · C 19% · Kotlin 17% · C++ 7% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.15](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.15) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.3 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.15](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.15) — Manina AI for Android 0.2.15 (open-source build)
<sub>2026-12-16 · today</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Screen sharing stopping in the middle of a task (for example when the phone locks) no longer ends the task blind. The task waits and a notification asks you to share the screen again, then it carries on from the same step. Unattended tasks give up after the usual wait.
> - Some phones drop an app launch from the background without an error. When an app does not open, Manina now goes to the Home Screen and taps the app's icon instead of trying the same launch again.
> - A step like "open the app" that does not name the app now opens the app the task is about, instead of asking you to do it.
> - Text that is not plain ASCII (Chinese, Japanese and so on) goes in through the clipboard. The app now waits longer before pasting, checks that the text appeared and pastes once more if it did not. If it still did not, it asks you instead of carrying on as if it had been typed.
> …

### [android-app-0.2.14](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.14) — Manina AI for Android 0.2.14 (open-source build)
<sub>2026-12-16 · today</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Home no longer uses the Meta (Windows/Command) key. Newer Android versions and some vendor skins give that key system actions of their own (the assistant, all apps, the keyboard shortcut help), so going Home could open one of those instead. The board now presses Alt+Escape, which Android turns into Home. No board firmware update is needed.
> - At the start of a task, when Manina itself is on screen, the app goes to the Home Screen by itself without pressing a key.
> - Not the Google Play build. It has the same app id but a different signature, so uninstall one before installing the other.
> - See [android/README.md](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/android) for setup.
> …

### [android-app-0.2.13](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.13) — Manina AI for Android 0.2.13 (open-source build)
<sub>2026-12-16 · today</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Screen sharing: Manina now always shares the whole screen. From Android 14, Android's sharing dialog also offers "A single app", and Android 15 picks it by default. With only one app shared, Manina could not see the Home Screen or any other app, so a task that opened another app stopped as "protected". The dialog now offers only "Entire screen".
> - A run whose screen went black, or whose sharing was stopped, now keeps its steps in the run's record.
> - Not the Google Play build. It has the same app id but a different signature, so uninstall one before installing the other.
> - See [android/README.md](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/android) for setup.
> …

### [android-app-0.2.12](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.12) — Manina AI for Android 0.2.12 (open-source build)
<sub>2026-12-15 · yesterday</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Sign in: when Chrome is installed, the sign-in page opens in a Chrome tab inside the app instead of the phone's default browser. Some phones' built-in browsers are too old for the sign-in page. Without Chrome, the default browser opens as before.
> - Sign in: tapping Cancel while the app waits for the browser no longer shows "Socket closed".
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> - See [android/README.md](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/android) for setup.
> …

### [android-app-0.2.11](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.11) — Manina AI for Android 0.2.11 (open-source build)
<sub>2026-12-15 · yesterday</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Sign in: after you tap Allow on the sign-in page, the app shows your account right away. Before, on a slow network the app could keep saying "not signed in" until it was restarted, although the sign-in had worked.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> - See [android/README.md](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/android) for setup.
> 开源版安卓 App（Android 6.0 及以上），配你自己的模型服务商 key、manina.ai 账号或 Manina 密钥使用。板子需要刷安卓固件：`android/firmware/build.sh <端口>`。
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [android: use neutral sample text in tests (#300)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7b80ace73064b67764a5a2f2a73311c2a7fd94cb) | onehumanbeing |
| 2026-12-16 | [android 0.2.15: tasks survive a stopped share, a blocked launch and a…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/cfc6549597c86954576322927040191bb61c074a) | onehumanbeing |
| 2026-12-16 | [android 0.2.14: Home without the Meta key (#298)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/9ece3cac8148ab9908fbdc6cc26e597454843ec5) | onehumanbeing |
| 2026-12-16 | [android 0.2.13: screen sharing always covers the whole screen; blind …](https://github.com/onehumanbeing/esp32-iphone-agent/commit/288bd56fcfe7a79ad4b3976e8fd0cae4486e508c) | onehumanbeing |
| 2026-12-15 | [android 0.2.12: sign-in opens in a Chrome Custom Tab when Chrome is i…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5622b4f63419cceed17318d5a6afa6c360dc32d5) | onehumanbeing |
| 2026-12-15 | [android 0.2.11: signed in shows at once even when the token check is …](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5189ef5a431cbf9de110a0eee56ac75ec03f5b6f) | onehumanbeing |
| 2026-12-15 | [android 0.2.10: sign-in reopens the same page when tapped again; Chin…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/af541b438f6b37e4d0e2f2048e7de2511c78c1ec) | onehumanbeing |
| 2026-12-14 | [docs(readme): link App Store and Google Play releases (#293)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/a1d76cc81486d295c9c1f3661446edc3a7554f29) | onehumanbeing |
| 2026-12-13 | [README: add /llm link and 5-line locate quickstart (#292)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/de84d85333f201067469c103051ed5e483e07577) | onehumanbeing |
| 2026-12-11 | [android 0.2.9: name Xiaomi's screen sharing protection on a black scr…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/2c085935a90fe2bcbcabe1a73fb2e7b8268b815b) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
