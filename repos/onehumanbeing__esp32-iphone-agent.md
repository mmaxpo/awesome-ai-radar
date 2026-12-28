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
| 🍴 **Forks** | 892 |
| 🐞 **Open issues + PRs** | [30](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 49% · Kotlin 20% · C 17% · C++ 6% · Go 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [v1.0.31](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.31) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.7 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [v1.0.31](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.31) — Manina AI 1.0.31 (TestFlight)
<sub>2026-12-28 · today</sub>

> **Faster step settling, fewer redundant screen text reads, and compressed model requests.**
> - Home Screen jiggle and micro-animations settle without holding the step wait to its cap or turning off look-ahead.
> - AssistiveTouch checks skip full-screen menu OCR unless a prior tap landed near an edge and changed the center menu area.
> - Distinct in-page taps (such as keypad digits or form controls) are recognized as progress rather than a page revisit.
> - Opening an app from the Home Screen and scrolling a page reuse the screen text read already in hand instead of reading the same frame twice; idle model connections are kept warm while the screen settles.
> - Model requests send gzip-compressed bodies to gateways that advertise `X-Manina-Accept-Encoding: gzip`, falling back automatically if refused.
> …

### [android-app-0.2.40](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.40) — Manina AI for Android 0.2.40 (open-source build)
<sub>2026-12-28 · today</sub>

> - Opening an app from Manina's own screen: if the phone doesn't start the app, Manina now leaves its screen (with the board's Home key, or by stepping itself aside) and tries the app's icon, then tells the model where the phone is. Before, the run could stay on Manina's screen until it asked you.
> - A model provider picked in Settings › Model without its key or address no longer ends every run at once with "model (0 consent)": the run uses Manina AI Free until that provider is set up.
> On our emulator (Android 16, the app's starts dropped on purpose): opening Settings finished 9 of 9 runs, against 0 of 9 on 0.2.39 / 0.3.33. With nothing dropped, both finished 3 of 3.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.39](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.39) — Manina AI for Android 0.2.39 (open-source build)
<sub>2026-12-25 · 2d ago</sub>

> - Signing in through the browser survives the switch: the app stays reachable for the sign-in page (a visible notice while it waits), keeps the sign-in across a restart, and after 10 minutes offers "Continue signing in" instead of an error.
> - Opening an app with dual apps on: if a chooser between the app and its copy appears, Manina taps the main copy once and checks the app opened.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.38](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.38) — Manina AI for Android 0.2.38 (open-source build)
<sub>2026-12-24 · 3d ago</sub>

> Manina no longer goes round the same few taps until the task runs out of steps.
> - **The same round of taps over and over**: when the same sequence of 3 to 8 taps or Back presses comes round 4 times in a row (on a calculator: C, 1, 2, +, 3, 4, =), Manina holds the next tap and tells the model it isn't getting closer. The model then answers if the screen already shows the result, or tries another way. A task that asks for something N times gets N + 1 rounds. Only if the same round keeps going after that does Manina plan again, then ask you.
> - **Why 4**: two or three rounds can be a real retry (clearing and typing again). 4 is the same round count Manina already uses for tapping two places back and forth.
> Manina still stops and asks you for passwords, codes, system prompts and payments.
> On our test phone (Android 13), against 0.2.37 in the same session: two rounds of 12 tasks finished 24 of 24 against 23 of 24, in 219 steps against 274. "Use Calculator to compute 12+34" finished 5 of 5 on 0.2.38. 0.2.37 finished 3 of 5: one took 80 steps, one stopped at 98 steps and one ran out of time.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.37](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.37) — Manina AI for Android 0.2.37 (open-source build)
<sub>2026-12-24 · 3d ago</sub>

> Manina no longer stops a task to ask you to turn on the Manina keyboard. Most phones don't have it on, and Manina types through the board with your own keyboard, as it did before the Manina keyboard existed.
> - **Text that didn't reach the field**: when typed text isn't read back in the field (another field had focus, your keyboard held the letters as a suggestion, a paste didn't go in), Manina tells the model and it tries again: it taps the right field and types again. You are asked to type it yourself only if it still doesn't go in after three tries.
> - **The Manina keyboard as a tip**: it is offered once, on Home after pairing, while it is off in Android, never during a task. "Set up" opens Settings › Keyboard. With it on, a task types any language and emoji exactly.
> Manina still stops and asks you for passwords, codes, system prompts and payments.
> On our test phone (Android 13, Manina keyboard off), two rounds of 12 tasks against 0.2.36 in the same session: 23 of 24 finished against 21 of 24, in 187 steps against 213. 0.2.36 stopped twice to ask for the Manina keyboard; 0.2.37 never did. In one run the first taps missed the note's text field, Manina said so three times, and the note then got its mixed English and Chinese text.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [App 1.0.31: faster jiggle settles, AssistiveTouch and keypad checks, …](https://github.com/onehumanbeing/esp32-iphone-agent/commit/2ef94bb227b05b8e13e57ada78cf903f4a00b2d3) | onehumanbeing |
| 2026-12-28 | [Merge pull request #356 from onehumanbeing/onehumanbeing/android-fix-…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/8669f5d2f4d9e2d97a51aaa4ea117205566f6329) | onehumanbeing |
| 2026-12-28 | [Android 0.2.40 (vc47): a dropped app start no longer leaves the run o…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/970a91b707f3f6de626cd12681a0110459e0ac2d) | onehumanbeing |
| 2026-12-27 | [examples: Manina locate/act tools for OpenAI Agents SDK and Vercel AI…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/bb2f0148a6407e299f373f08d3050ae57519c0bc) | onehumanbeing |
| 2026-12-27 | [Merge pull request #354 from onehumanbeing/onehumanbeing/ci-ok](https://github.com/onehumanbeing/esp32-iphone-agent/commit/763fa8401097d4f87d106d05fc125fcd2db16150) | onehumanbeing |
| 2026-12-27 | [CI: ci-ok sums up every job as the one required check](https://github.com/onehumanbeing/esp32-iphone-agent/commit/68105a266f3df696eccf034925b4a502fde8295e) | onehumanbeing |
| 2026-12-27 | [Merge pull request #282 from chenshaorong0118/feat/hid-unicode-usb-ble](https://github.com/onehumanbeing/esp32-iphone-agent/commit/ca0cad8877f142ddaaf91d51f3a58bb113d573e0) | onehumanbeing |
| 2026-12-27 | [CHANGELOG: utype over USB and BLE; BLE-only images need a re-pair](https://github.com/onehumanbeing/esp32-iphone-agent/commit/b2846c6d871d4b507a3ec46ac298d87f57ea7b4f) | onehumanbeing |
| 2026-12-27 | [Merge remote-tracking branch 'origin/main' into pr282-update-main](https://github.com/onehumanbeing/esp32-iphone-agent/commit/ae910084573d9d76252631ab748666dbd5c1e68c) | onehumanbeing |
| 2026-12-26 | [App: a Start that can't go ahead says what to fix and opens that setu…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/d09fdc993334006bdeabaa0c8ad5b38bf091117b) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
