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
| 🍴 **Forks** | 848 |
| 🐞 **Open issues + PRs** | [33](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 49% · C 19% · Kotlin 17% · C++ 7% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.12](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.12) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.7 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.12](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.12) — Manina AI for Android 0.2.12 (open-source build)
<sub>2026-12-15 · today</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Sign in: when Chrome is installed, the sign-in page opens in a Chrome tab inside the app instead of the phone's default browser. Some phones' built-in browsers are too old for the sign-in page. Without Chrome, the default browser opens as before.
> - Sign in: tapping Cancel while the app waits for the browser no longer shows "Socket closed".
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> - See [android/README.md](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/android) for setup.
> …

### [android-app-0.2.11](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.11) — Manina AI for Android 0.2.11 (open-source build)
<sub>2026-12-15 · today</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Sign in: after you tap Allow on the sign-in page, the app shows your account right away. Before, on a slow network the app could keep saying "not signed in" until it was restarted, although the sign-in had worked.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> - See [android/README.md](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/android) for setup.
> 开源版安卓 App（Android 6.0 及以上），配你自己的模型服务商 key、manina.ai 账号或 Manina 密钥使用。板子需要刷安卓固件：`android/firmware/build.sh <端口>`。
> …

### [android-app-0.2.10](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.10) — Manina AI for Android 0.2.10 (open-source build)
<sub>2026-12-15 · today</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Sign in: tapping Sign in again while the app is waiting for the browser now reopens the same sign-in page. Before, the page that was already open stopped working, and tapping Allow there ended on a "can't reach this page" error.
> - Sign in: on a phone set to Chinese, the sign-in page opens in Chinese.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> - See [android/README.md](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/android) for setup.
> …

### [android-app-0.2.9](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.9) — Manina AI for Android 0.2.9 (open-source build)
<sub>2026-12-11 · 4d ago</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Xiaomi, Redmi and POCO phones: the system's screen sharing protection can hide apps like WeChat while the screen is shared, so Manina may see only a black screen. The stop message on these phones now says how to keep sharing: tap the shield chip in the status bar and choose Continue sharing. Other phones show the same message as before.
> - The Report sheet (on a run or a step) no longer picks a reason for you. Send turns on once you choose one.
> Reproduced on our test phone, a Redmi Note 11 5G (Android 13): with WeChat in front during a run, the status bar chip changes from sharing to protecting, and its dialog says the app won't be shared unless you choose Continue sharing. WeChat's own windows don't block capture.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> …

### [android-app-0.2.8](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.8) — Manina AI for Android 0.2.8 (open-source build)
<sub>2026-12-11 · 4d ago</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Signing in with a manina.ai email or GitHub account now finishes in the app. Before, the sign-in page stopped with "this version of the Manina Android app does not hand back email or GitHub sign-ins". Google and Apple sign-ins work as before.
> - The sign-in link tells the page it comes from the Android app and how the app was installed (Google Play, an APK, or unknown). Nothing about you or your phone is sent.
> Reproduced and tested on our test phone, a Redmi Note 11 5G (Android 13, HyperOS 1.0): with 0.2.7 an email sign-in ended on that page; with 0.2.8 the same sign-in completes and the app shows the account.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [android 0.2.12: sign-in opens in a Chrome Custom Tab when Chrome is i…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5622b4f63419cceed17318d5a6afa6c360dc32d5) | onehumanbeing |
| 2026-12-15 | [android 0.2.11: signed in shows at once even when the token check is …](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5189ef5a431cbf9de110a0eee56ac75ec03f5b6f) | onehumanbeing |
| 2026-12-15 | [android 0.2.10: sign-in reopens the same page when tapped again; Chin…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/af541b438f6b37e4d0e2f2048e7de2511c78c1ec) | onehumanbeing |
| 2026-12-14 | [docs(readme): link App Store and Google Play releases (#293)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/a1d76cc81486d295c9c1f3661446edc3a7554f29) | onehumanbeing |
| 2026-12-13 | [README: add /llm link and 5-line locate quickstart (#292)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/de84d85333f201067469c103051ed5e483e07577) | onehumanbeing |
| 2026-12-11 | [android 0.2.9: name Xiaomi's screen sharing protection on a black scr…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/2c085935a90fe2bcbcabe1a73fb2e7b8268b815b) | onehumanbeing |
| 2026-12-11 | [CLI npm 0.1.11: verify the binary against SHA-256 embedded in the npm…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/716d217b9fa7b0aa3a27db7069652ecc8e7a2e2b) | onehumanbeing |
| 2026-12-11 | [android 0.2.8: email and GitHub sign-ins finish in the app (#289)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/ae8d95ff2ee92195cdd2bed72d89f6d5a47ef901) | onehumanbeing |
| 2026-12-10 | [docs(readme): add Try Manina-4B in browser top-bar link (#286)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/b4e34476659014872e6ce8291e188b3bcbc91000) | onehumanbeing |
| 2026-12-09 | [feat(hardware): add screwless 3D-printable case (.3mf) for XIAO ESP32…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7d6e3f1c44c240d9f9868e410a05a1115ec1395e) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
