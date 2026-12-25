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
| 🍴 **Forks** | 888 |
| 🐞 **Open issues + PRs** | [28](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 49% · Kotlin 20% · C 17% · C++ 6% · Go 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [android-app-0.2.38](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.38) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.4 MB |
| 🌐 **Website** | https://manina.ai/llm?ref=github |

## 📦 Recent releases

### [android-app-0.2.38](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.38) — Manina AI for Android 0.2.38 (open-source build)
<sub>2026-12-24 · today</sub>

> Manina no longer goes round the same few taps until the task runs out of steps.
> - **The same round of taps over and over**: when the same sequence of 3 to 8 taps or Back presses comes round 4 times in a row (on a calculator: C, 1, 2, +, 3, 4, =), Manina holds the next tap and tells the model it isn't getting closer. The model then answers if the screen already shows the result, or tries another way. A task that asks for something N times gets N + 1 rounds. Only if the same round keeps going after that does Manina plan again, then ask you.
> - **Why 4**: two or three rounds can be a real retry (clearing and typing again). 4 is the same round count Manina already uses for tapping two places back and forth.
> Manina still stops and asks you for passwords, codes, system prompts and payments.
> On our test phone (Android 13), against 0.2.37 in the same session: two rounds of 12 tasks finished 24 of 24 against 23 of 24, in 219 steps against 274. "Use Calculator to compute 12+34" finished 5 of 5 on 0.2.38. 0.2.37 finished 3 of 5: one took 80 steps, one stopped at 98 steps and one ran out of time.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.37](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.37) — Manina AI for Android 0.2.37 (open-source build)
<sub>2026-12-24 · today</sub>

> Manina no longer stops a task to ask you to turn on the Manina keyboard. Most phones don't have it on, and Manina types through the board with your own keyboard, as it did before the Manina keyboard existed.
> - **Text that didn't reach the field**: when typed text isn't read back in the field (another field had focus, your keyboard held the letters as a suggestion, a paste didn't go in), Manina tells the model and it tries again: it taps the right field and types again. You are asked to type it yourself only if it still doesn't go in after three tries.
> - **The Manina keyboard as a tip**: it is offered once, on Home after pairing, while it is off in Android, never during a task. "Set up" opens Settings › Keyboard. With it on, a task types any language and emoji exactly.
> Manina still stops and asks you for passwords, codes, system prompts and payments.
> On our test phone (Android 13, Manina keyboard off), two rounds of 12 tasks against 0.2.36 in the same session: 23 of 24 finished against 21 of 24, in 187 steps against 213. 0.2.36 stopped twice to ask for the Manina keyboard; 0.2.37 never did. In one run the first taps missed the note's text field, Manina said so three times, and the note then got its mixed English and Chinese text.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.36](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.36) — Manina AI for Android 0.2.36 (open-source build)
<sub>2026-12-24 · today</sub>

> When the AI service doesn't answer for a while, Manina now waits and asks again instead of ending the task.
> - **No answer from the model**: a request that times out or can't reach the service is asked again after 2, 4 and 8 seconds, then every 15 seconds, for up to 5 minutes. Home shows that it is waiting for the model, and for how long. After 5 minutes with no answer the task stops and says so. Errors the service does return (a used-up quota, a refusal, a server error) are not retried.
> - **Signing in again during a task**: a token refresh that hits the same network gap is now treated the same way.
> Manina still stops and asks you for passwords, codes, system prompts and payments.
> On our test phone (Android 13), we cut the connection for 90 seconds during a task, twice: 0.2.36 finished both runs, waiting and asking again 3 times in each, and 0.2.35 ended one of the two at "service unavailable". On normal runs (two rounds of 12 tasks against 0.2.35 in the same session) the retry never fired: 21 of 24 finished against 22 of 24, in 186 steps against 291.
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.35](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.35) — Manina AI for Android 0.2.35 (open-source build)
<sub>2026-12-24 · today</sub>

> Manina no longer stops short on a task that starts by opening an app. A plan that only opened the app used to be saved and reused, so the next run had no step left once the app was open. It now plans again from the app's screen.
> - **Plans that only open the app**: a saved plan like "1. Open Settings" is no longer kept or reused for a task that asks for more ("Open Settings and show the Android version"). When a plan ends with opening the app Manina just opened, it asks for a new plan from that app's screen instead of going on without one.
> - **Starting right after opening Manina**: when the board is paired but hasn't reconnected as the pointer and keyboard yet, Manina now waits up to 5 seconds for it, then starts, instead of showing the board page. The board page has one Done button, and nothing starts while a task is running.
> Manina still stops and asks you for passwords, codes, system prompts and payments.
> On our test phone (Android 13), two rounds of 12 tasks against 0.2.34 in the same session: 22 of 24 finished against 19 of 24, in 377 steps against 498. The four Settings tasks finished 8 of 8 against 5 of 8. A Calculator task still loops on both versions when its plan starts with "Tap C".
> [Try the Manina Locate and Act APIs](https://manina.ai/llm?utm_source=github&utm_medium=release&utm_content=esp32-iphone-agent-en-android-notes)

### [android-app-0.2.34](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/android-app-0.2.34) — Manina AI for Android 0.2.34 (open-source build)
<sub>2026-12-23 · yesterday</sub>

> Manina now notices when a swipe at the end of a list did nothing, so it stops repeating it. Each request to the model is logged with an id you can quote when you report a problem.
> - **Swipes at the end of a list**: on phones where a list springs back past its end, Manina used to read the bounce as "the screen changed" and kept swiping. It now waits until the list is at rest before comparing, and tells the model when a swipe changed nothing, so the model tries another way.
> - **The mouse pointer**: in mouse mode, the pointer moving on its own no longer counts as a change on the screen.
> - **Request ids**: each model request is listed with its id and time on its step in the run review (CALLS) and in the app log. Keys and tokens are never shown there.
> Manina still stops and asks you for passwords, codes, system prompts and payments.
> On our test phone (Android 13), in the same session: a "scroll Settings to the end" task finished on both versions, and the same 11 tasks finished 9 and 7 of 11 on 0.2.34 against 6 and 7 of 11 on 0.2.33. Two Settings tasks still failed on most runs of both versions.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [Merge pull request #349 from onehumanbeing/onehumanbeing/android-cycle](https://github.com/onehumanbeing/esp32-iphone-agent/commit/4804e91015e25653f3940ccafc29ab5cea3389f3) | onehumanbeing |
| 2026-12-24 | [Merge pull request #348 from onehumanbeing/onehumanbeing/android-keyb…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/0c44911885087da665544df840e0f0ec6f9361d4) | onehumanbeing |
| 2026-12-24 | [Android 0.2.38 (vc45): the same round of taps over and over is held, …](https://github.com/onehumanbeing/esp32-iphone-agent/commit/92b5d80bc162676bdcace0a8894b0878ce69b563) | onehumanbeing |
| 2026-12-24 | [Android 0.2.37 (vc44): with the Manina keyboard off, text that didn't…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/34161e761799c24edd585ba66e25be077d9c29a9) | onehumanbeing |
| 2026-12-24 | [Merge pull request #347 from onehumanbeing/onehumanbeing/android-retry](https://github.com/onehumanbeing/esp32-iphone-agent/commit/bc874f0812603e7657259c7d093941454ea74306) | onehumanbeing |
| 2026-12-24 | [Android 0.2.36 (vc43): a model call that gets no answer is asked agai…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/13f8e7005d8e13d42d749b6da1cdf8d32ca48fa0) | onehumanbeing |
| 2026-12-24 | [Merge pull request #346 from onehumanbeing/onehumanbeing/android-round6](https://github.com/onehumanbeing/esp32-iphone-agent/commit/47c5ec169c4f7c8b3fdaac039301fa0205c8f05a) | onehumanbeing |
| 2026-12-24 | [Android 0.2.35 (vc42): a saved plan that only opens the app is not re…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/7bf32121316267ff1472de08b71b99db82e69759) | onehumanbeing |
| 2026-12-24 | [CI: firmware keeps the ESP32 core between runs and retries a broken d…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/c90e229d4e7dc4766a52eacb3eafd8bf9bd4441d) | onehumanbeing |
| 2026-12-23 | [Merge pull request #344 from onehumanbeing/onehumanbeing/android-round5](https://github.com/onehumanbeing/esp32-iphone-agent/commit/68d12e2bbb5a004d78ea23757560930d4ef05efd) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
