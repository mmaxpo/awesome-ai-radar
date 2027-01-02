# onehumanbeing/esp32-iphone-agent

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/onehumanbeing/esp32-iphone-agent)

> Let Claude Code, Codex or any AI agent control a real iPhone or Android phone. No Mac, no jailbreak; Manina CLI on Windows or Mac needs no board, or use a $7 ESP32 board (AirPlay eyes, USB/Bluetooth HID hands).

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
| ⭐ **Stars** | 6.8k |
| 🍴 **Forks** | 938 |
| 🐞 **Open issues + PRs** | [32](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 48% · Kotlin 21% · C 17% · C++ 6% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `iphone-automation` `iphone-mcp` `claude-code-iphone` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.45](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.45) — 2027-01-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 26.0 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.45](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.45) — Manina AI for Android 0.2.45 (open-source build)
<sub>2027-01-01 · today</sub>

> - Learned repeats are now off by default. To have tasks you run again follow their learned steps, turn on Settings › Learned repeats. If you had already changed this setting, your choice is kept.
> - A report from the app (Report on a run, a step or a plan) now reaches Manina even when you are not signed in. Before, without an account it only opened an email draft. Email is still used if the report can't be sent.
> - Signing in with manina.ai now waits in the background for as long as you need in the browser, until you tap Allow or Cancel. It used to stop after 10 minutes, and some phones then closed the app. The "Signed in" page has a link back to the app.
> - Learned steps are no longer saved for a run you delete or mark wrong while it is being learned.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.44](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.44) — Manina AI for Android 0.2.44 (open-source build)
<sub>2026-12-30 · 2d ago</sub>

> - A task you run again goes faster. The second time the same task finishes and a check of the screen agrees, its steps are learned; later runs follow them step by step, each checked against a fresh screenshot. On our test phone, repeated Settings and Calculator tasks took a median of 56 s instead of 83 s.
> - If a learned step doesn't match the screen twice in a row, or the service can't be reached, the task goes on the usual way. Steps that pay, send, delete or confirm still wait for you.
> - Settings › Learned repeats turns it off and forgets what was learned.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.43](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.43) — Manina AI for Android 0.2.43 (open-source build)
<sub>2026-12-30 · 3d ago</sub>

> - If the app closes during a task, opening it again lets you continue or end that task. Saved steps are kept, and an action that may already have happened is not sent again.
> - Calculator tasks keep the whole key sequence and read the result from the screen.
> - A search whose results are already showing is not submitted again, and an answer that needs the next screen is checked there first.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.42](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.42) — Manina AI for Android 0.2.42 (open-source build)
<sub>2026-12-29 · 4d ago</sub>

> - If the app closes during a save, task history keeps the last complete step.
> - If the app closes just after a task finishes, the task keeps its original outcome.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.41](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.41) — Manina AI for Android 0.2.41 (open-source build)
<sub>2026-12-28 · 4d ago</sub>

> - When Manina says a task is done with an answer (a setting's value, a number it read), it now looks at the screen once more before it ends the run. If the screen doesn't show that answer, it keeps going instead of ending with a wrong one. This happens at most twice in a run.
> - Words the board can't type, such as a Chinese search in Settings, are now pasted when they are a short search (up to 40 characters). Before, nothing was typed and the run asked you. Punctuation such as an email's `@` or a list's commas is typed when your task has that text word for word.
> - "Open the App Store" now opens the phone maker's own store (Xiaomi, Huawei, OPPO, vivo, Samsung). Google Play opens when you name it.
> On our test phone, against 0.2.40, two rounds each: a new set of 15 harder tasks gave the right result in 13 of 30 runs, against 8 of 30. The older 12 tasks gave 24 of 24, against 23 of 24, and opening Settings worked in all 6 runs on both. Runs that end with an answer can take a step or two more, because of the extra look at the screen.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [Firmware: defer BLE link tuning on reconnect and persist replacement …](https://github.com/onehumanbeing/esp32-iphone-agent/commit/cd285c16cb5146c832e9286f27382426411fdd8d) | onehumanbeing |
| 2027-01-02 | [Firmware: defer BLE link tuning on reconnect and persist replacement …](https://github.com/onehumanbeing/esp32-iphone-agent/commit/a45cac15380bc5134211cf2d13836bc92417a152) | onehumanbeing |
| 2027-01-01 | [Merge pull request #370 from onehumanbeing/onehumanbeing/android-repo…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/bfd795de7256b4721a6187e682f38e656a2d162e) | onehumanbeing |
| 2027-01-01 | [Android: sign-in waits until the callback or Cancel, and links back t…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/23b3b5767b74f637514757ec3f60707b87591b33) | onehumanbeing |
| 2027-01-01 | [Android 0.2.45 (vc52): reports without an account reach the server](https://github.com/onehumanbeing/esp32-iphone-agent/commit/8c5f2d572a1b33463a3081ab52733e294b5afe81) | onehumanbeing |
| 2027-01-01 | [Android: reports without an account reach the server](https://github.com/onehumanbeing/esp32-iphone-agent/commit/cccdb2b1d8fc034bba2a6a6274a3013fdbc74263) | onehumanbeing |
| 2027-01-01 | [Merge pull request #369 from onehumanbeing/onehumanbeing/firmware-uni…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/d451df808af8a594c03d15d9e0253c3f4e7838d1) | onehumanbeing |
| 2027-01-01 | [Firmware: reject Unicode HID control chars and protect surrogate pair…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/8d70f07fcbccf2b125c101eaaf677430470234aa) | onehumanbeing |
| 2026-12-31 | [Merge pull request #368 from onehumanbeing/fix/code-review-20261231](https://github.com/onehumanbeing/esp32-iphone-agent/commit/72f5f49da22390ec7a36141d5070793e04d09d5b) | onehumanbeing |
| 2026-12-31 | [Fix Android learned repeats default/race, 16MB firmware CI/hint, and …](https://github.com/onehumanbeing/esp32-iphone-agent/commit/992466e4e16976f103aed5d69ed8d60e9dc8aa72) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
