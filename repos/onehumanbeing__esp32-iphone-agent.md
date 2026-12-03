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
| 🍴 **Forks** | 800 |
| 🐞 **Open issues + PRs** | [26](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 48% · C 20% · Kotlin 17% · C++ 7% · Go 5% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [v1.0.14](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.14) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.1 MB |
| 🌐 **Website** | https://manina.ai?ref=github |

## 📦 Recent releases

### [v1.0.14](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.14) — Handsy 1.0.14 (TestFlight)
<sub>2026-12-02 · today</sub>

> **Long tasks keep going, Safari opens reliably, and on iOS 27 the app can see the screen itself (Screen Recording), with no Mirroring.**
> - Screen Recording (iOS 27): Settings › Screen Source and the setup's See page offer Screen Recording beside Screen Mirroring. The app reads the screen on the phone itself, so steps start sooner; each run asks once to Share Entire Screen.
> - Long saved intents: a part with no step count no longer stops at 12 steps. It runs while the screen keeps changing and hands the rest of the task to the model when it stalls, instead of failing ("scroll Douyin for 15 minutes" stopped after about 3).
> - Safari and other apps are no longer called "not installed" when Spotlight's top hit is misread: it is read again at 3x (Safari tasks went from failing after 173 to 192 s to finishing in 43 to 94 s on an iPhone 13 Pro).
> - Feeds and lists: swiping on through videos or a list is not treated as going back and forth; like then swipe up on each video goes on.
> - `wait N full` lets the model wait the whole N seconds while the screen moves; after going Home, an app is no longer taken as already open.
> …

### [v1.0.13.1](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.13.1) — Handsy 1.0.13 build 29 (TestFlight)
<sub>2026-11-30 · 2d ago</sub>

> **Bring your own AI key and Manina AI still clicks for you; over USB the board taps exactly where it aims, with no calibration.**
> - Your own model (API key): Manina AI takes the plain steps (open, tap, type) by default and your model plans and checks, so runs on your own key are faster. A Manina AI key that is refused or out of credit is said once, and your model then takes every step of that run.
> - Faster own-model runs with DeepSeek: the screenshot goes after the text (DeepSeek answered in the step format far more often), plans keep their finished steps, Calculator is typed as one expression, and Chinese typed with a Latin word in it is read back.
> - Opening apps over Bluetooth is faster (about 11 s instead of 15 s at the median): the swipe home is judged by frames from after it, so it is no longer done twice for nothing.
> - A `clear` right after typing that went into no field says so, instead of "or it was already empty", so the model taps the field instead of clearing and typing again.
> - Firmware · App: the standard board's image has USB and Bluetooth HID in one (Settings › Board › Input), and over USB the absolute pointer: taps land where they are aimed, with no calibration (AssistiveTouch on). Settings › Board › Pointer (Absolute / Relative) or `ptrmode abs|rel` switches it over USB; switching restarts the board. Bluetooth mode keeps the relative pointer for now: the absolute one over Bluetooth could leave the screen stuck (#203).
> …

### [android-app-0.2.4](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.4) — Manina AI for Android 0.2.4 (open-source build)
<sub>2026-11-30 · 2d ago</sub>

> The `oss` build of the Android app from `android/` (Android 6.0 and newer). Use it with your own model provider's key (Settings › Model). The board needs the Android firmware: `android/firmware/build.sh <port>`.
> - Not the Google Play build. Same app id with a different signature, so uninstall one before installing the other.
> - See [android/README.md](https://github.com/onehumanbeing/esp32-iphone-agent/tree/main/android) for setup.
> 开源版安卓 App（Android 6.0 及以上），配你自己的模型服务商 key 使用（设置 › 模型）。板子需要刷安卓固件：`android/firmware/build.sh <端口>`。和 Google Play 版签名不同，换装前请先卸载另一个。

### [v1.0.13](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.13) — Manina AI 1.0.13 (TestFlight)
<sub>2026-11-29 · 3d ago</sub>

> **Shortcuts can run your saved intents, and you can see for yourself that the board's pointer reaches the phone.**
> - Shortcuts: two new actions. "Run Intent and Get Result" runs a saved intent and passes the answer, the status (done / failed / needs you / stopped / still running / not started) and the run ID to the next action; inputs fill the intent's blanks line by line. A long run returns "still running" first; "Get Run Result" with "Wait until it ends" waits for it. A question during the run returns "needs you" at once. Screen mirroring has to be on.
> - Can you see the pointer?: in setup and Settings › Board, Manina sits on a gray card and the board circles the pointer around it; answer "Yes, I see it" or "No dot", and a no gets the most likely cause and its fix.
> - Check-up (Settings › Check-up): board, firmware, power, Bluetooth mouse, screen mirroring, the pointer on screen and the AI model, one by one. Problems come first, each with one line and a fix button; what is fine folds into one line. "Send Report" sends the results and the app log. It runs by itself after a failed start or calibration, and the home screen says what to fix.
> - Settings › Notifications: run-finished notifications can be turned off, with sound off by default; questions during a run keep their sound.
> - Reminders while a run waits for your answer: again after 2, 10 and 30 minutes, also with the app in the background.
> …

### [cli-v0.1.5](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.5) — esp32agent 0.1.5
<sub>2026-11-27 · 5d ago</sub>

> esp32agent CLI 0.1.5. Install: see cli/README.md.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [App 1.0.14 · firmware 0.2.16 (TestFlight) (#228)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/4786f426f9d5ca6765b55a5e3ff20d3bde9f0bcf) | onehumanbeing |
| 2026-12-02 | [docs(readme): streamline visual layout and sync 12 languages with Man…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/9c718363ce1dcbc977bdcd4d853b2d842269178f) | onehumanbeing |
| 2026-12-02 | [Dev builds: Others with the gateway's dev chat URL and no key uses th…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/4311cc135cf58461dff8d89a2eabca64d7ee7034) | onehumanbeing |
| 2026-12-02 | [Server: bump opentelemetry-api to 1.45.2 in uv.lock (CVE-2026-126360)…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/858547e388caadb7242527cfe4d869a4b0e194fc) | buddyh |
| 2026-12-02 | [CLI: build with Go 1.26.11 to pick up standard library security fixes…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/22522ac27d189eafcff5cdc5620483ea7af99030) | buddyh |
| 2026-12-02 | [docs: link the Manina-4B-HD-1.0 arXiv report and add citation (#223)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/5649b58c89ccd87f3893584b8d9a6eab4f5dd0d5) | onehumanbeing |
| 2026-12-01 | [Firmware 0.2.15: double the ble_tx stack (fixes a heap-poison reboot)…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/492b089f0702dcc5e455e70bbbf7b9fec12a0955) | onehumanbeing |
| 2026-12-01 | [docs(readme): add Manina-4B-HD-1.0 & Lite-1.0 section and HF badges (…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/8b7e311b4cf9add741d1e622c31872ea7fb2194e) | onehumanbeing |
| 2026-12-01 | [Chinese: 104 missing UI strings; Settings section header Tasks instea…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7f8ccefc1fd20416ecebfefdd4a04d0402077bd1) | Laurel-11 |
| 2026-12-01 | [Firmware 0.2.14: the computer link over USB serial (web Playground) (…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/808750d7552a32265f982430395c14a84400d213) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
