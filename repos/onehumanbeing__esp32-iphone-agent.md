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
| ⭐ **Stars** | 5.8k |
| 🍴 **Forks** | 794 |
| 🐞 **Open issues + PRs** | [22](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 48% · C 20% · Kotlin 17% · C++ 7% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [v1.0.13.1](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.13.1) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 23.7 MB |
| 🌐 **Website** | https://manina.ai?ref=github |

## 📦 Recent releases

### [v1.0.13.1](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.13.1) — Handsy 1.0.13 build 29 (TestFlight)
<sub>2026-11-30 · yesterday</sub>

> **Bring your own AI key and Manina AI still clicks for you; over USB the board taps exactly where it aims, with no calibration.**
> - Your own model (API key): Manina AI takes the plain steps (open, tap, type) by default and your model plans and checks, so runs on your own key are faster. A Manina AI key that is refused or out of credit is said once, and your model then takes every step of that run.
> - Faster own-model runs with DeepSeek: the screenshot goes after the text (DeepSeek answered in the step format far more often), plans keep their finished steps, Calculator is typed as one expression, and Chinese typed with a Latin word in it is read back.
> - Opening apps over Bluetooth is faster (about 11 s instead of 15 s at the median): the swipe home is judged by frames from after it, so it is no longer done twice for nothing.
> - A `clear` right after typing that went into no field says so, instead of "or it was already empty", so the model taps the field instead of clearing and typing again.
> - Firmware · App: the standard board's image has USB and Bluetooth HID in one (Settings › Board › Input), and over USB the absolute pointer: taps land where they are aimed, with no calibration (AssistiveTouch on). Settings › Board › Pointer (Absolute / Relative) or `ptrmode abs|rel` switches it over USB; switching restarts the board. Bluetooth mode keeps the relative pointer for now: the absolute one over Bluetooth could leave the screen stuck (#203).
> …

### [android-app-0.2.4](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.4) — Manina AI for Android 0.2.4 (open-source build)
<sub>2026-11-30 · yesterday</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model). The board needs the Android firmware: `android/firmware/build.sh <port>`.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> - See [android/README.md](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/android) for setup.
> 开源版安卓 App（Android 6.0 及以上），配你自己的模型服务商 key 使用（设置 › 模型）。板子需要刷安卓固件：`android/firmware/build.sh <端口>`。和 Google Play 版签名不同，换装前请先卸载另一个。

### [v1.0.13](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.13) — Manina AI 1.0.13 (TestFlight)
<sub>2026-11-29 · 2d ago</sub>

> **Shortcuts can run your saved intents, and you can see for yourself that the board's pointer reaches the phone.**
> - Shortcuts: two new actions. "Run Intent and Get Result" runs a saved intent and passes the answer, the status (done / failed / needs you / stopped / still running / not started) and the run ID to the next action; inputs fill the intent's blanks line by line. A long run returns "still running" first; "Get Run Result" with "Wait until it ends" waits for it. A question during the run returns "needs you" at once. Screen mirroring has to be on.
> - Can you see the pointer?: in setup and Settings › Board, Manina sits on a gray card and the board circles the pointer around it; answer "Yes, I see it" or "No dot", and a no gets the most likely cause and its fix.
> - Check-up (Settings › Check-up): board, firmware, power, Bluetooth mouse, screen mirroring, the pointer on screen and the AI model, one by one. Problems come first, each with one line and a fix button; what is fine folds into one line. "Send Report" sends the results and the app log. It runs by itself after a failed start or calibration, and the home screen says what to fix.
> - Settings › Notifications: run-finished notifications can be turned off, with sound off by default; questions during a run keep their sound.
> - Reminders while a run waits for your answer: again after 2, 10 and 30 minutes, also with the app in the background.
> …

### [cli-v0.1.5](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.5) — esp32agent 0.1.5
<sub>2026-11-27 · 4d ago</sub>

> esp32agent CLI 0.1.5. Install: see cli/README.md.

### [v1.0.12](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.12) — Manina AI 1.0.12 (TestFlight)
<sub>2026-11-27 · 4d ago</sub>

> **Opening apps by name works: 10 apps and a mini-program out of 10, median about 8 s each, on an iPhone 13 Pro.**
> - Open: an App Store page no longer counts as installed, the agent app is retried past, and a name stops after two failures instead of looping. A Chinese name typed in the iPhone's language is found by that name; a dropped cmd+space is pressed once more; an app whose URL scheme iOS took gets a cold start's time to come up.
> - Video feeds: a feed's vertical swipe is sent as a whole video's swipe, so each swipe reaches the next video (it stayed on the first one before). Page-turn swipes are no longer clipped. A video that a no-play goal left playing is paused, and its cover is never tapped.
> - Fewer wasted model calls: `wait` waits for a change (up to 90 s, under the free line's idle limit), several waits in a row count as one, no look-ahead call when it would be thrown away, and the stall count no longer restarts on waits and reads.
> - Faster start: the free line's lease is taken alongside the first frame, the connection is warmed at the start, and startup waits overlap.
> - A call banner is waited out; a full-screen call is handed to you, not a fail. A done that says the goal could not be done counts as a fail, and a screen stuck loading stops the run.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Firmware 0.2.15: double the ble_tx stack (fixes a heap-poison reboot)…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/492b089f0702dcc5e455e70bbbf7b9fec12a0955) | onehumanbeing |
| 2026-12-01 | [docs(readme): add Manina-4B-HD-1.0 & Lite-1.0 section and HF badges (…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/8b7e311b4cf9add741d1e622c31872ea7fb2194e) | onehumanbeing |
| 2026-12-01 | [Chinese: 104 missing UI strings; Settings section header Tasks instea…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7f8ccefc1fd20416ecebfefdd4a04d0402077bd1) | Laurel-11 |
| 2026-12-01 | [Firmware 0.2.14: the computer link over USB serial (web Playground) (…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/808750d7552a32265f982430395c14a84400d213) | onehumanbeing |
| 2026-11-30 | [Firmware 0.2.13: web Playground pairs in Bluetooth mode; Macs no long…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/0bd58566a8ea1759ce82698e3c8111f6aac59566) | onehumanbeing |
| 2026-11-30 | [Firmware 0.2.12: a USB board starts with the relative pointer (#211)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/ebe08562f7d41a8b2ad03c97a208df4ca8c3bbf8) | onehumanbeing |
| 2026-11-30 | [Changelog: firmware 0.2.11's min_app is 1.0.13 (#210)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/6b6cef988587485f70a104323f003d890f803f6a) | onehumanbeing |
| 2026-11-30 | [App 1.0.13 build 29 · firmware 0.2.11: own-key runs, faster opens, US…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/15ca7f61b394f2f42f852981ecd281e3a09afde3) | onehumanbeing |
| 2026-11-30 | [Fix main CI: IntentFlow UI tests find the Record button; settle waits…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/ac93b7c438196ee81028d9bc6a4958d5a23daaae) | onehumanbeing |
| 2026-11-30 | [Merge pull request #208 from onehumanbeing/docs/android-readme-guide](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7521d02d614d55fec7a6a147d057c023d0529749) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
