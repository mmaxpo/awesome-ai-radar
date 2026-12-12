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
| 🍴 **Forks** | 838 |
| 🐞 **Open issues + PRs** | [33](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 49% · C 19% · Kotlin 17% · C++ 7% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-11 (yesterday) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.9](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.9) — 2026-12-11 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.6 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.9](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.9) — Manina AI for Android 0.2.9 (open-source build)
<sub>2026-12-11 · yesterday</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Xiaomi, Redmi and POCO phones: the system's screen sharing protection can hide apps like WeChat while the screen is shared, so Manina may see only a black screen. The stop message on these phones now says how to keep sharing: tap the shield chip in the status bar and choose Continue sharing. Other phones show the same message as before.
> - The Report sheet (on a run or a step) no longer picks a reason for you. Send turns on once you choose one.
> Reproduced on our test phone, a Redmi Note 11 5G (Android 13): with WeChat in front during a run, the status bar chip changes from sharing to protecting, and its dialog says the app won't be shared unless you choose Continue sharing. WeChat's own windows don't block capture.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> …

### [android-app-0.2.8](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.8) — Manina AI for Android 0.2.8 (open-source build)
<sub>2026-12-11 · yesterday</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model), a manina.ai account or a Manina key. The board needs the Android firmware: `android/firmware/build.sh <port>`.
> **What's new**
> - Signing in with a manina.ai email or GitHub account now finishes in the app. Before, the sign-in page stopped with "this version of the Manina Android app does not hand back email or GitHub sign-ins". Google and Apple sign-ins work as before.
> - The sign-in link tells the page it comes from the Android app and how the app was installed (Google Play, an APK, or unknown). Nothing about you or your phone is sent.
> Reproduced and tested on our test phone, a Redmi Note 11 5G (Android 13, HyperOS 1.0): with 0.2.7 an email sign-in ended on that page; with 0.2.8 the same sign-in completes and the app shows the account.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> …

### [v1.0.16](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.16) — Handsy 1.0.16 (TestFlight)
<sub>2026-12-06 · 6d ago</sub>

> **The app talks to the nearer server (Singapore or US) and reaches buttons low on the screen sooner.**
> - Server: the app measures the round trip to the Singapore and US gateways and uses the faster one; when one cannot be reached it falls back to the other. Settings › Model shows the server in use ("Singapore · 86 ms").
> - Pointer (Bluetooth): after the pointer is reset (a run's start, a swipe), a target in the lower half is reached from the bottom-left corner: about 0.65 s quicker per such tap, and it lands closer.
> - Replayed swipes say which way the finger moves, so they are no longer replayed backwards.
> - After the app switcher, `open` opens the app for real instead of answering "already open"; the Home Screen is recognized in more languages.
> - A busy or slow moment on the line no longer pauses the run: a call refused with a 5xx is asked again up to five times over about 25 s (it was once).
> …

### [cli-v0.1.9](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.9) — esp32agent 0.1.9
<sub>2026-12-06 · 6d ago</sub>

> esp32agent CLI 0.1.9. Install: see cli/README.md.

### [cli-v0.1.8](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.8) — esp32agent 0.1.8
<sub>2026-12-05 · 7d ago</sub>

> esp32agent CLI 0.1.8. Install: see cli/README.md.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [android 0.2.9: name Xiaomi's screen sharing protection on a black scr…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/2c085935a90fe2bcbcabe1a73fb2e7b8268b815b) | onehumanbeing |
| 2026-12-11 | [CLI npm 0.1.11: verify the binary against SHA-256 embedded in the npm…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/716d217b9fa7b0aa3a27db7069652ecc8e7a2e2b) | onehumanbeing |
| 2026-12-11 | [android 0.2.8: email and GitHub sign-ins finish in the app (#289)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/ae8d95ff2ee92195cdd2bed72d89f6d5a47ef901) | onehumanbeing |
| 2026-12-10 | [docs(readme): add Try Manina-4B in browser top-bar link (#286)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/b4e34476659014872e6ce8291e188b3bcbc91000) | onehumanbeing |
| 2026-12-09 | [feat(hardware): add screwless 3D-printable case (.3mf) for XIAO ESP32…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7d6e3f1c44c240d9f9868e410a05a1115ec1395e) | onehumanbeing |
| 2026-12-07 | [Merge pull request #276 from onehumanbeing/docs/readme-manina-cli](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5e47d3b53785354a2c74f130b2ea91f2cf08d41a) | onehumanbeing |
| 2026-12-07 | [docs(readme): point to the released Manina CLI](https://github.com/onehumanbeing/esp32-iphone-agent/commit/62cc5a949da6b7ba21da8d753911a561430c39bf) | onehumanbeing |
| 2026-12-07 | [Merge pull request #274 from onehumanbeing/fix/composed-send](https://github.com/onehumanbeing/esp32-iphone-agent/commit/54796902b219835ea034aaab04c6d93d0324bc93) | onehumanbeing |
| 2026-12-07 | [Settings: ask before sending words the agent wrote (off by default)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/1e15233d168389380d28dbc48d557151c3dc46b1) | onehumanbeing |
| 2026-12-07 | [Merge pull request #273 from onehumanbeing/fix/any-blank](https://github.com/onehumanbeing/esp32-iphone-agent/commit/173248c00a5e5b249887a3764e23dc18c7515076) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
