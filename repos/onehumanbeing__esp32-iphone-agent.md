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
| 🍴 **Forks** | 886 |
| 🐞 **Open issues + PRs** | [28](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 49% · Kotlin 19% · C 18% · C++ 6% · Go 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.34](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.34) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.2 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.34](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.34) — Manina AI for Android 0.2.34 (open-source build)
<sub>2026-12-23 · today</sub>

> Manina now notices when a swipe at the end of a list did nothing, so it stops repeating it. Each request to the model is logged with an id you can quote when you report a problem.
> - **Swipes at the end of a list**: on phones where a list springs back past its end, Manina used to read the bounce as "the screen changed" and kept swiping. It now waits until the list is at rest before comparing, and tells the model when a swipe changed nothing, so the model tries another way.
> - **The mouse pointer**: in mouse mode, the pointer moving on its own no longer counts as a change on the screen.
> - **Request ids**: each model request is listed with its id and time on its step in the run review (CALLS) and in the app log. Keys and tokens are never shown there.
> Manina still stops and asks you for passwords, codes, system prompts and payments.
> On our test phone (Android 13), in the same session: a "scroll Settings to the end" task finished on both versions, and the same 11 tasks finished 9 and 7 of 11 on 0.2.34 against 6 and 7 of 11 on 0.2.33. Two Settings tasks still failed on most runs of both versions.
> …

### [android-app-0.2.33](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.33) — Manina AI for Android 0.2.33 (open-source build)
<sub>2026-12-23 · today</sub>

> Manina types into a field that already has focus, leaves its own screen the right way, opens the notification shade from the top, and gives more failures back to the model before asking you.
> - **Typing**: a field that already has a blinking cursor gets the text, even when Manina didn't tap it just before. Text that looks like a password or a code is still never typed: the model is told first, and you are asked only if it comes back to it. A keyboard's suggestion bar on the screen no longer stops typing.
> - **Opening apps from Manina's own screen**: when an app doesn't come up, Manina goes to the Home screen and taps the app's icon, instead of asking you to open it.
> - **Home and Back from Manina's own screen**: Manina checks that it really left its screen. If the phone ignored the request, it presses the board's Home key. Back on a Manina page leaves the page.
> - **Background pop-ups**: the one-time ask to allow opening apps in the background now also appears on OPPO, realme, OnePlus and vivo phones, and opens their own permission page (or the app's settings page).
> - **Notification shade**: when a step means the notification shade or quick settings, the swipe starts at the top edge of the screen.
> …

### [android-app-0.2.32](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.32) — Manina AI for Android 0.2.32 (open-source build)
<sub>2026-12-22 · yesterday</sub>

> Manina finds the pointer in more places, opens the browser you use, and gives a step back to the model before asking you.
> - **Pointer**: Android draws the mouse pointer as a text cursor over a text box and as a hand over a web link. Manina now finds both, so taps in a notes editor or on a web page no longer stop with "the pointer can't be seen". A pointer Android has hidden is moved once and looked for again.
> - **Return key**: when a search needs Return, Manina presses it through the board.
> - **Browser**: "Browser" (or "Safari") opens the phone's default browser when more than one browser is installed.
> - **Back to the model first**: when the model is unsure of a step, doesn't recognize the screen, or repeats a move that changes nothing, it is told so and tries again. Manina asks you only when the same thing comes back (the third time, or the second round of four repeats). It no longer plans again on every step on a screen it doesn't recognize.
> - **Black screens**: an app's black start-up screen is no longer taken for a protected screen. Manina waits up to 8 seconds for the app to draw.
> …

### [android-app-0.2.31](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.31) — Manina AI for Android 0.2.31 (open-source build)
<sub>2026-12-22 · yesterday</sub>

> Manina can now check what is on the phone by asking Android, instead of only reading the screen picture.
> - **Screen check (optional, open-source build only)**: turn it on in Settings, under Keyboard. Manina then reads which app is in front and what the text field holds, so it can tell when typing went in, when a field is a password, and when an app opened. It only reads; it never taps or types through it.
> - **Usage access (optional)**: with usage access allowed, Manina can tell which app is in front even without the screen check.
> - **Manina keyboard**: switching to the Manina keyboard picks the right row in the keyboard list, and with the screen check on it switches without opening the list.
> - **Home screen**: pressing Home while already on the Home screen no longer counts as a failed step.
> Manina still stops and asks you for passwords, codes, system prompts and payments, and when the same step fails three times in a run.
> …

### [android-app-0.2.30](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.30) — Manina AI for Android 0.2.30 (open-source build)
<sub>2026-12-22 · yesterday</sub>

> When Manina can't do a step, it now tells the model what went wrong and keeps going, instead of stopping to ask you.
> - **Opening apps**: if the phone blocks an app from starting (Xiaomi phones do this until you allow "Display pop-up windows while running in the background"), Manina goes to the Home screen and taps the app's icon. After pairing, a Xiaomi phone asks you once for that permission.
> - **Typing**: a search whose results repeat what was typed no longer counts as a typing failure, and text Manina can't read back is checked by the model instead of handed to you.
> - **Moving screens**: a search box with a rotating hint, or another small part that keeps moving, no longer stops a tap.
> - **Account messages**: an account that can't be charged now says so, instead of "try again in a few minutes".
> Manina still stops and asks you for passwords, codes, system prompts and payments, and when the same step fails three times in a run.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [CI: firmware keeps the ESP32 core between runs and retries a broken d…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/c90e229d4e7dc4766a52eacb3eafd8bf9bd4441d) | onehumanbeing |
| 2026-12-23 | [Merge pull request #344 from onehumanbeing/onehumanbeing/android-round5](https://github.com/onehumanbeing/esp32-iphone-agent/commit/68d12e2bbb5a004d78ea23757560930d4ef05efd) | onehumanbeing |
| 2026-12-23 | [Android 0.2.34 (vc41): a swipe that only bounced or moved the pointer…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/1dcc41f82327b4f2e6aabc85c3fa1c519f504634) | onehumanbeing |
| 2026-12-23 | [Merge pull request #343 from onehumanbeing/onehumanbeing/android-round4](https://github.com/onehumanbeing/esp32-iphone-agent/commit/2a3497467745c6e30c95cc8d4102cffb28388ff4) | onehumanbeing |
| 2026-12-23 | [Android 0.2.33 (vc40)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/dfda47acb117c96229841296fc3780445bda0dae) | onehumanbeing |
| 2026-12-23 | [Android: Home from Manina's own screen starts the launcher and checks…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/8079de992acf14f21ae938414bd8d3f068666d7d) | onehumanbeing |
| 2026-12-23 | [Android: typing and opens go back to the model, Back with the board o…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/c76a4fb0ab05340025db0a19a7e869b63a43006f) | onehumanbeing |
| 2026-12-22 | [Merge pull request #340 from onehumanbeing/onehumanbeing/android-round2](https://github.com/onehumanbeing/esp32-iphone-agent/commit/98454450bd697c054a50bece6c24d78400ae9629) | onehumanbeing |
| 2026-12-22 | [Android: String.toUri for the browser check (lint)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/db9587310e04cc32af2b1cdb808fab023b192dfb) | onehumanbeing |
| 2026-12-22 | [Android 0.2.32 (vc39)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/4e38145cd8142bec1638e561f78d691591c382b4) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
