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
| 🍴 **Forks** | 871 |
| 🐞 **Open issues + PRs** | [34](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 50% · C 18% · Kotlin 18% · C++ 6% · Go 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.25](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.25) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.4 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.25](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.25) — Manina AI for Android 0.2.25 (open-source build)
<sub>2026-12-21 · today</sub>

> A task to open an app by the name an iPhone gives it, such as "Open Photos", now opens the phone's own gallery (相册, Gallery) instead of stopping at the first step with "open the app". And when a plan asks to open the app that was just opened, Manina no longer opens it again: it checks the screen against the task, finishes when the task is done, and otherwise goes on from that screen.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.24](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.24) — Manina AI for Android 0.2.24 (open-source build)
<sub>2026-12-21 · today</sub>

> A typing step now works in more text fields: a search box with its own wording ("Search settings"), a field with no placeholder, or one that opens its own page when tapped is found by its blinking cursor. Password, code and card fields are still never typed into. When the Manina keyboard is off and the text is something the board's keyboard can't type, such as Chinese or emoji, the run stops with the hint to turn on the Manina keyboard in Settings › Keyboard.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.23](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.23) — Manina AI for Android 0.2.23 (open-source build)
<sub>2026-12-21 · today</sub>

> When the Manina keyboard is off and a task's text doesn't make it into the field (some Chinese keyboards keep the board's letters as pinyin, or a paste doesn't arrive), the run now stops with a clear hint to turn on the Manina keyboard in Settings › Keyboard instead of only asking you to check the field. A run cut short because the app was closed or stopped by the phone is now recorded with how it ended and how many steps it had done.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.22](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.22) — Manina AI for Android 0.2.22 (open-source build)
<sub>2026-12-20 · today</sub>

> Android can now type any text: turn on the new Manina keyboard in Settings › Keyboard, and a task enters the exact text (any language, mixed scripts, emoji), reads it back and switches back to your own keyboard. It is never used in password fields; without it the board types as before. Runs no longer stop before the first step when your keyboard pops back up, and apps that show no title (such as Calculator and Clock) now open as a step.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.21](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.21) — Manina AI for Android 0.2.21 (open-source build)
<sub>2026-12-20 · yesterday</sub>

> Android checks the screen, connection and focused field before acting. If a screen is protected or an action cannot be verified, the app pauses for your help. Guided steps work without a board. Text entry preserves case and no longer automatically replaces or submits text.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [Merge pull request #317 from onehumanbeing/android/reopen-check-apk](https://github.com/onehumanbeing/esp32-iphone-agent/commit/86da72c97eca5ed4f6ae95399cdac2187af800f4) | onehumanbeing |
| 2026-12-21 | [Android 0.2.25: "Open Photos" opens the gallery, and an app just open…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/92fca1f67981324dc049ecc1a6e1594b18ba3678) | onehumanbeing |
| 2026-12-21 | [Android harness: a task can start with the person's own steps (HARNES…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/d7856a57239bc33034449aa71520c6024d4992db) | onehumanbeing |
| 2026-12-21 | [Merge pull request #316 from onehumanbeing/android/type-caret-apk](https://github.com/onehumanbeing/esp32-iphone-agent/commit/34815e450624f5f9dfff03df1bd392ef50791a0e) | onehumanbeing |
| 2026-12-21 | [Android 0.2.24: a tapped field with a caret can be typed in](https://github.com/onehumanbeing/esp32-iphone-agent/commit/bd4e7fc80585acac72749d32e440a49ef8625ac7) | onehumanbeing |
| 2026-12-21 | [Merge pull request #315 from onehumanbeing/android/restart-run-end-apk](https://github.com/onehumanbeing/esp32-iphone-agent/commit/d812bd77398dcb376f76b5f93752564c98a36cf6) | onehumanbeing |
| 2026-12-21 | [Android 0.2.23: a typing step that didn't land says how to fix it](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7c83555cf2f2044fb0413f8efc4b8651d17c06df) | onehumanbeing |
| 2026-12-21 | [Android 0.2.23: say how a run ended when the app was gone mid-run](https://github.com/onehumanbeing/esp32-iphone-agent/commit/18c35bb900a11a13b28fdbba3fa279497c7b9ddd) | onehumanbeing |
| 2026-12-20 | [Merge pull request #313 from onehumanbeing/onehumanbeing/android-task…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/8989937233b20e468df448d0a47b01822e1193ca) | onehumanbeing |
| 2026-12-20 | [Android 0.2.22: Manina keyboard, a steady start and app launches that…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/9f1b0177caf9ac24ff95f84a28f7c73b0ceeb9c5) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
