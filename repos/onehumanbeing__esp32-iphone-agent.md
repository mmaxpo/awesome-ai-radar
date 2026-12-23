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
| ⭐ **Stars** | 6.4k |
| 🍴 **Forks** | 881 |
| 🐞 **Open issues + PRs** | [29](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 50% · Kotlin 19% · C 18% · C++ 6% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.32](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.32) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.2 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.32](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.32) — Manina AI for Android 0.2.32 (open-source build)
<sub>2026-12-22 · today</sub>

> Manina finds the pointer in more places, opens the browser you use, and gives a step back to the model before asking you.
> - **Pointer**: Android draws the mouse pointer as a text cursor over a text box and as a hand over a web link. Manina now finds both, so taps in a notes editor or on a web page no longer stop with "the pointer can't be seen". A pointer Android has hidden is moved once and looked for again.
> - **Return key**: when a search needs Return, Manina presses it through the board.
> - **Browser**: "Browser" (or "Safari") opens the phone's default browser when more than one browser is installed.
> - **Back to the model first**: when the model is unsure of a step, doesn't recognize the screen, or repeats a move that changes nothing, it is told so and tries again. Manina asks you only when the same thing comes back (the third time, or the second round of four repeats). It no longer plans again on every step on a screen it doesn't recognize.
> - **Black screens**: an app's black start-up screen is no longer taken for a protected screen. Manina waits up to 8 seconds for the app to draw.
> …

### [android-app-0.2.31](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.31) — Manina AI for Android 0.2.31 (open-source build)
<sub>2026-12-22 · today</sub>

> Manina can now check what is on the phone by asking Android, instead of only reading the screen picture.
> - **Screen check (optional, open-source build only)**: turn it on in Settings, under Keyboard. Manina then reads which app is in front and what the text field holds, so it can tell when typing went in, when a field is a password, and when an app opened. It only reads; it never taps or types through it.
> - **Usage access (optional)**: with usage access allowed, Manina can tell which app is in front even without the screen check.
> - **Manina keyboard**: switching to the Manina keyboard picks the right row in the keyboard list, and with the screen check on it switches without opening the list.
> - **Home screen**: pressing Home while already on the Home screen no longer counts as a failed step.
> Manina still stops and asks you for passwords, codes, system prompts and payments, and when the same step fails three times in a run.
> …

### [android-app-0.2.30](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.30) — Manina AI for Android 0.2.30 (open-source build)
<sub>2026-12-22 · today</sub>

> When Manina can't do a step, it now tells the model what went wrong and keeps going, instead of stopping to ask you.
> - **Opening apps**: if the phone blocks an app from starting (Xiaomi phones do this until you allow "Display pop-up windows while running in the background"), Manina goes to the Home screen and taps the app's icon. After pairing, a Xiaomi phone asks you once for that permission.
> - **Typing**: a search whose results repeat what was typed no longer counts as a typing failure, and text Manina can't read back is checked by the model instead of handed to you.
> - **Moving screens**: a search box with a rotating hint, or another small part that keeps moving, no longer stops a tap.
> - **Account messages**: an account that can't be charged now says so, instead of "try again in a few minutes".
> Manina still stops and asks you for passwords, codes, system prompts and payments, and when the same step fails three times in a run.
> …

### [android-app-0.2.29](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.29) — Manina AI for Android 0.2.29 (open-source build)
<sub>2026-12-22 · today</sub>

> Manina now tells you when a newer version is out. When you open the app, it checks for the newest Android release here on GitHub. If there is a newer one, a line above Manina's face says so, and a tap opens the download in your browser. The app never installs anything by itself: Android asks you, as for any APK. The line stays hidden while a task runs.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.28](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.28) — Manina AI for Android 0.2.28 (open-source build)
<sub>2026-12-22 · yesterday</sub>

> Taps in games and other landscape screens go through. Before, Manina compared too wide a strip around the point it was about to tap, so anything moving beside a button (a game's animated background) looked like the button moving, and the tap was held back until the run gave up. Now it checks only the button itself, the same size on the screen in portrait or landscape.
> Manina no longer mistakes a still screen for a hidden one. When a run started or an app opened, the screen could flash black for a moment and then stay still. Manina kept looking at that black picture and, after a few seconds, asked you to do the step yourself because the screen seemed hidden from screen sharing. Now it asks the phone for a fresh picture and goes on. A screen an app really keeps private is still handed to you as before.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [Merge pull request #340 from onehumanbeing/onehumanbeing/android-round2](https://github.com/onehumanbeing/esp32-iphone-agent/commit/98454450bd697c054a50bece6c24d78400ae9629) | onehumanbeing |
| 2026-12-22 | [Android: String.toUri for the browser check (lint)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/db9587310e04cc32af2b1cdb808fab023b192dfb) | onehumanbeing |
| 2026-12-22 | [Android 0.2.32 (vc39)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/4e38145cd8142bec1638e561f78d691591c382b4) | onehumanbeing |
| 2026-12-22 | [Android: a model lost on one screen doesn't replan to the step limit](https://github.com/onehumanbeing/esp32-iphone-agent/commit/72faa7a130ce0a40674924259fad08696b970d53) | onehumanbeing |
| 2026-12-22 | [Android: text and link pointers, the default browser, unsure steps ba…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/a1285c2146bf33985606870f6757739d8b8b2b36) | onehumanbeing |
| 2026-12-22 | [Android: Return key, a pointer seen again, and black screens that are…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/d74b2bf17e55fa7948d05be2fcc562a04700873b) | onehumanbeing |
| 2026-12-22 | [Stop mDNS before replacing Wi-Fi interfaces (#341)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/f797886a70f951ea25db12a24bbca5218bd09e96) | onehumanbeing |
| 2026-12-22 | [Merge pull request #338 from onehumanbeing/onehumanbeing/android-scre…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/c6306f5c07ffd05edfaae4c0ce9eb7ec8dece742) | onehumanbeing |
| 2026-12-22 | [Merge branch 'main' into onehumanbeing/android-screen-check](https://github.com/onehumanbeing/esp32-iphone-agent/commit/56ae8734d4a865a122735f6395b73caa7f954e08) | onehumanbeing |
| 2026-12-22 | [Recheck the Home Screen when an app open stops before Spotlight (#336)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/e4b7cf07bf456edb1210987abda0b3d497937460) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
