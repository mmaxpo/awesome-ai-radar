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
| 🍴 **Forks** | 875 |
| 🐞 **Open issues + PRs** | [32](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 50% · Kotlin 18% · C 18% · C++ 6% · Go 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.28](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.28) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.7 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.28](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.28) — Manina AI for Android 0.2.28 (open-source build)
<sub>2026-12-22 · today</sub>

> Taps in games and other landscape screens go through. Before, Manina compared too wide a strip around the point it was about to tap, so anything moving beside a button (a game's animated background) looked like the button moving, and the tap was held back until the run gave up. Now it checks only the button itself, the same size on the screen in portrait or landscape.
> Manina no longer mistakes a still screen for a hidden one. When a run started or an app opened, the screen could flash black for a moment and then stay still. Manina kept looking at that black picture and, after a few seconds, asked you to do the step yourself because the screen seemed hidden from screen sharing. Now it asks the phone for a fresh picture and goes on. A screen an app really keeps private is still handed to you as before.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.27](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.27) — Manina AI for Android 0.2.27 (open-source build)
<sub>2026-12-22 · today</sub>

> Turning the phone in the middle of a task no longer stops the run. Before, a turn that the phone reported in two parts could leave Manina without a picture of the screen; after a few seconds it asked you to do the step yourself. Now Manina keeps seeing the screen through the turn and goes on.
> When the model chose to tap and the step read like "wait for …", Manina waited instead of tapping. It taps now.
> Opening an app works in more cases:
> - A name with or without the maker's name in front ("Store" for "Galaxy Store") finds the app.
> - An app whose usual start Android refuses is started another way.
> - When an app start doesn't show and the app's icon is on the screen, Manina taps the icon once before asking you.
> …

### [android-app-0.2.26](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.26) — Manina AI for Android 0.2.26 (open-source build)
<sub>2026-12-22 · today</sub>

> Taps on games and other screens that never hold still now go through. Before, the app compared the whole screen with the one the model saw before each tap. On a game with a moving backdrop, or a playing video, that never matched, so the run stopped as if the model had failed. Now it checks only the control under the tap.
> Opening an app works in more cases:
> - An app that keeps moving after it opens counts as open, and so does one that turns the screen to landscape.
> - A name in another language ("Calculator", "Photos") finds the phone's own app.
> When a step can't be done on the phone side (the mouse pointer can't be seen, or the screen keeps changing), Manina asks you to do that step and then continues, instead of ending the run. A run that ends on an error in the app itself is no longer reported as a model error.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.25](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.25) — Manina AI for Android 0.2.25 (open-source build)
<sub>2026-12-21 · yesterday</sub>

> A task to open an app by the name an iPhone gives it, such as "Open Photos", now opens the phone's own gallery (相册, Gallery) instead of stopping at the first step with "open the app". And when a plan asks to open the app that was just opened, Manina no longer opens it again: it checks the screen against the task, finishes when the task is done, and otherwise goes on from that screen.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.24](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.24) — Manina AI for Android 0.2.24 (open-source build)
<sub>2026-12-21 · yesterday</sub>

> A typing step now works in more text fields: a search box with its own wording ("Search settings"), a field with no placeholder, or one that opens its own page when tapped is found by its blinking cursor. Password, code and card fields are still never typed into. When the Manina keyboard is off and the text is something the board's keyboard can't type, such as Chinese or emoji, the run stops with the hint to turn on the Manina keyboard in Settings › Keyboard.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [Discard stale CLI video when the decoder is lost (#326)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/1c73427f9ced4d7ebf7700e0dec74fc16a0bed1a) | onehumanbeing |
| 2026-12-22 | [Merge pull request #324 from onehumanbeing/android/redmi-set](https://github.com/onehumanbeing/esp32-iphone-agent/commit/cc7b83452b22ff20bed3a18b730cf486aa966372) | onehumanbeing |
| 2026-12-22 | [Android: a black frame over a screen that then holds still is drawn a…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/ae02d943815a1ff3e01c968f76a0f0e7100c2721) | onehumanbeing |
| 2026-12-22 | [Android 0.2.28: a tap on a landscape screen checks only the control u…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7750f1ef796e8653aa5a03373e45a8f991feb18e) | onehumanbeing |
| 2026-12-22 | [Merge pull request #323 from onehumanbeing/android/rotate-tap-open](https://github.com/onehumanbeing/esp32-iphone-agent/commit/3ecd6df0eb6cbd94ff5bff636c29328b4be7d3fa) | onehumanbeing |
| 2026-12-22 | [Android 0.2.27: a screen that turns mid-run, a model tap next to a wa…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/ef623f30c50a9b7f2bd4f00dbc12e49f2aecd84f) | onehumanbeing |
| 2026-12-22 | [Merge pull request #321 from onehumanbeing/android/run-end-pointer](https://github.com/onehumanbeing/esp32-iphone-agent/commit/516b4b26a6d714bbae32e46aaaaceb5218861584) | onehumanbeing |
| 2026-12-22 | [Android: a tap on a screen that never holds still checks only the con…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/49798dd7f09095fd74836118c5adbe37eaa610d4) | onehumanbeing |
| 2026-12-22 | [Android 0.2.26: taps on games and landscape screens, apps that keep m…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5c632bc24ede462c4d1c47e802367ff28375f58a) | onehumanbeing |
| 2026-12-21 | [Add a saved-intent action for Shortcuts automations (#320)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5597dd064ae46c126b2cf3bb6bb8ee9bdd0007f7) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
