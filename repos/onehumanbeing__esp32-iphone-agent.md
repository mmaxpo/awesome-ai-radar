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
| ⭐ **Stars** | 6.5k |
| 🍴 **Forks** | 897 |
| 🐞 **Open issues + PRs** | [29](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 49% · Kotlin 20% · C 17% · C++ 6% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.43](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.43) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.8 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.43](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.43) — Manina AI for Android 0.2.43 (open-source build)
<sub>2026-12-30 · today</sub>

> - If the app closes during a task, opening it again lets you continue or end that task. Saved steps are kept, and an action that may already have happened is not sent again.
> - Calculator tasks keep the whole key sequence and read the result from the screen.
> - A search whose results are already showing is not submitted again, and an answer that needs the next screen is checked there first.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.42](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.42) — Manina AI for Android 0.2.42 (open-source build)
<sub>2026-12-29 · yesterday</sub>

> - If the app closes during a save, task history keeps the last complete step.
> - If the app closes just after a task finishes, the task keeps its original outcome.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.41](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.41) — Manina AI for Android 0.2.41 (open-source build)
<sub>2026-12-28 · yesterday</sub>

> - When Manina says a task is done with an answer (a setting's value, a number it read), it now looks at the screen once more before it ends the run. If the screen doesn't show that answer, it keeps going instead of ending with a wrong one. This happens at most twice in a run.
> - Words the board can't type, such as a Chinese search in Settings, are now pasted when they are a short search (up to 40 characters). Before, nothing was typed and the run asked you. Punctuation such as an email's `@` or a list's commas is typed when your task has that text word for word.
> - "Open the App Store" now opens the phone maker's own store (Xiaomi, Huawei, OPPO, vivo, Samsung). Google Play opens when you name it.
> On our test phone, against 0.2.40, two rounds each: a new set of 15 harder tasks gave the right result in 13 of 30 runs, against 8 of 30. The older 12 tasks gave 24 of 24, against 23 of 24, and opening Settings worked in all 6 runs on both. Runs that end with an answer can take a step or two more, because of the extra look at the screen.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [v1.0.31](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.31) — Manina AI 1.0.31 (TestFlight)
<sub>2026-12-28 · 2d ago</sub>

> **Faster step settling, fewer redundant screen text reads, and compressed model requests.**
> - Home Screen jiggle and micro-animations settle without holding the step wait to its cap or turning off look-ahead.
> - AssistiveTouch checks skip full-screen menu OCR unless a prior tap landed near an edge and changed the center menu area.
> - Distinct in-page taps (such as keypad digits or form controls) are recognized as progress rather than a page revisit.
> - Opening an app from the Home Screen and scrolling a page reuse the screen text read already in hand instead of reading the same frame twice; idle model connections are kept warm while the screen settles.
> - Model requests send gzip-compressed bodies to gateways that advertise `X-Manina-Accept-Encoding: gzip`, falling back automatically if refused.
> …

### [android-app-0.2.40](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.40) — Manina AI for Android 0.2.40 (open-source build)
<sub>2026-12-28 · 2d ago</sub>

> - Opening an app from Manina's own screen: if the phone doesn't start the app, Manina now leaves its screen (with the board's Home key, or by stepping itself aside) and tries the app's icon, then tells the model where the phone is. Before, the run could stay on Manina's screen until it asked you.
> - A model provider picked in Settings › Model without its key or address no longer ends every run at once with "model (0 consent)": the run uses Manina AI Free until that provider is set up.
> On our emulator (Android 16, the app's starts dropped on purpose): opening Settings finished 9 of 9 runs, against 0 of 9 on 0.2.39 / 0.3.33. With nothing dropped, both finished 3 of 3.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [Merge pull request #365 from onehumanbeing/feat/flash-16m-and-cli-and…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/14d8bdde8e92d61ea533c0e78a42a92a4a433960) | onehumanbeing |
| 2026-12-30 | [cli: add daemon macro batching, opt-in --fast Android screenshots, an…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/bbebfed71404baa8ce3b61b64e16992299627b9b) | onehumanbeing |
| 2026-12-30 | [firmware: add --flash-16m flag for 16 MB ESP32-S3 boards](https://github.com/onehumanbeing/esp32-iphone-agent/commit/239bfde3c2be0afb7c3a2cc6c5ea97a5423e122e) | onehumanbeing |
| 2026-12-30 | [Merge pull request #364 from onehumanbeing/android/recover-interrupte…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/beaf8368c6e99d73c132c765983e8bedd070f7ab) | onehumanbeing |
| 2026-12-29 | [Android: offer task recovery and verify progress on the current screen](https://github.com/onehumanbeing/esp32-iphone-agent/commit/3739dc69a9ad277ba988e5ec4bebe3677624c1ca) | onehumanbeing |
| 2026-12-29 | [Merge pull request #360 from onehumanbeing/android/keep-task-outcome](https://github.com/onehumanbeing/esp32-iphone-agent/commit/f5887e72c9d4a0dd0e31cafb490ad786fd46fbf3) | onehumanbeing |
| 2026-12-29 | [Merge branch 'main' into android/keep-task-outcome](https://github.com/onehumanbeing/esp32-iphone-agent/commit/15223c7179e8b903fcec384852c27b9bca5c7d4d) | onehumanbeing |
| 2026-12-29 | [docs: add model license column and commercial API note to README (#359)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/b0dd3ff68f4577ee8877bedb753e1666d74ec112) | onehumanbeing |
| 2026-12-29 | [Android 0.2.42: save each task atomically and keep its outcome throug…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/6e9397b0cb177e2c14d76f5bb22f29648488c903) | onehumanbeing |
| 2026-12-28 | [Merge pull request #358 from onehumanbeing/onehumanbeing/android-round11](https://github.com/onehumanbeing/esp32-iphone-agent/commit/8cadb3a6d2699c73069e318214e428d479a97ab9) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
