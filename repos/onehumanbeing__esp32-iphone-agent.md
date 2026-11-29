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
| ⭐ **Stars** | 5.5k |
| 🍴 **Forks** | 770 |
| 🐞 **Open issues + PRs** | [16](https://github.com/onehumanbeing/esp32-iphone-agent/issues) |
| 💻 **Languages** | Swift 69% · C 16% · Go 6% · C++ 5% · Python 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-agent` `airplay` `computer-use` `esp32` `esp32-s3` `iphone` `llm` `usb-hid` `claude-code` `ios` `ios-automation` `mcp` `mcp-server` `mobile-agent` `phone-agent` `screen-mirroring` `xiao-esp32s3` `manina-ai` `seeed-xiao` `iphone-automation` |
| 🕒 **Last activity** | 2026-11-29 (today) |
| 📅 **Created** | 2026-10-11 |
| 📦 **Latest release** | [cli-v0.1.5](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.5) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 21.4 MB |
| 🌐 **Website** | https://manina.ai?ref=github |

## 📦 Recent releases

### [cli-v0.1.5](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/cli-v0.1.5) — esp32agent 0.1.5
<sub>2026-11-27 · yesterday</sub>

> esp32agent CLI 0.1.5. Install: see cli/README.md.

### [v1.0.12](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.12) — Manina AI 1.0.12 (TestFlight)
<sub>2026-11-27 · yesterday</sub>

> **Opening apps by name works: 10 apps and a mini-program out of 10, median about 8 s each, on an iPhone 13 Pro.**
> - Open: an App Store page no longer counts as installed, the agent app is retried past, and a name stops after two failures instead of looping. A Chinese name typed in the iPhone's language is found by that name; a dropped cmd+space is pressed once more; an app whose URL scheme iOS took gets a cold start's time to come up.
> - Video feeds: a feed's vertical swipe is sent as a whole video's swipe, so each swipe reaches the next video (it stayed on the first one before). Page-turn swipes are no longer clipped. A video that a no-play goal left playing is paused, and its cover is never tapped.
> - Fewer wasted model calls: `wait` waits for a change (up to 90 s, under the free line's idle limit), several waits in a row count as one, no look-ahead call when it would be thrown away, and the stall count no longer restarts on waits and reads.
> - Faster start: the free line's lease is taken alongside the first frame, the connection is warmed at the start, and startup waits overlap.
> - A call banner is waited out; a full-screen call is handed to you, not a fail. A done that says the goal could not be done counts as a fail, and a screen stuck loading stops the run.
> …

### [v1.0.11.1](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.11.1) — Handsy 1.0.11.1 (TestFlight)
<sub>2026-11-26 · 3d ago</sub>

> **Built and tested with an automated harness: the changes below were found, fixed and checked on a real iPhone by the harness itself.**
> - Long press: the agent can press and hold (`tap X Y hold`), for a chat message's menu (Forward, Copy), an icon's quick actions or selecting a word.
> - Opening apps no longer hangs on iOS's "Open in …?" prompt, and an English iPhone searches a known app by its English name (Maps, rednote) instead of pinyin.
> - Faster Chinese typing: the pinyin for a text is worked out once, with no stall on the first character.
> - Faster pointer search: each screen is decoded once.
> - Harness (`harness/`): files to and from the app over pymobiledevice3 (about 1.5 s instead of 40 s), `tapcv.py` taps and restarts Screen Mirroring with no one at the phone, `collect.py` walks an app's screens and records screen, text and action, `timing.py` shows where a run's time went.

### [v1.0.11](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.11) — Manina AI 1.0.11 (TestFlight)
<sub>2026-11-25 · 3d ago</sub>

> - App: Settings › Model › Sign in with ChatGPT: runs use your own ChatGPT Plus or Pro plan (the same usage limits Codex uses), with no API key.
> - App: the Settings note on Look ahead says it is on by default (it has been since 2026-11-25).
> - App: the "Let Me Use the Pointer" setup page lists the AssistiveTouch steps one by one, ticks each as it is done, says what it is waiting for (AssistiveTouch, the board's mouse, Screen Mirroring) and, after 20 s on one of them, the likely cause and fix. It looked frozen before.
> - App: a landscape app learns its own pointer landings (a separate table from portrait), so a steady miss there is corrected after a few taps.
> - App: a landscape app (a game) goes to the model at 540 px on its short side (about 1170x540), as many pixels as portrait; it went at 540x250 and small targets were unreadable.
> - App: faster on screens that never stand still: one such step caps every later wait at 0.8 s, a screen seen moving in the last 2 minutes waits at most 1 s, the longest wait for a still screen is 3 s (was 4), and the pointer check waits 0.2 s instead of 0.6 s there.
> …

### [v1.0.10.1](https://github.com/onehumanbeing/esp32-iphone-agent/releases/tag/v1.0.10.1) — Manina AI 1.0.10.1 (TestFlight)
<sub>2026-11-23 · 5d ago</sub>

> - Chinese input is much faster: pinyin goes in one go and is read back once; a right text is no longer deleted and typed again (a long text that shows only its end, the same message already in the chat, an OCR slip). Only English letters or the keyboard's other candidate (西安 for 西岸) are typed again.
> - Agent: a `type` that repeats part of the text just typed is not typed again; `tap 发送` without quotes is understood (no second model call).
> - Runs end faster: the keyboard check after a run is read on the phone (0.2 s instead of 8-30 s), the planner's done check is off, no wait for a late on-device tree on slower phones, no 2.5 s stall at the start.
> - Intents: a finished run keeps its plan; replayed steps carry this run's result; a done right after the app's own open is held once.
> - Nothing goes on the clipboard at a run's start.
> - Hermes Agent plugin (`integrations/hermes`, a portable Agent Plugins v1 package): the esp32agent MCP server (esp32agent 0.1.5) plus the manina skill. `hermes plugins install onehumanbeing/esp32-iphone-agent/integrations/hermes --enable`.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-27 | [CLI npm 0.1.6 (binary cli-v0.1.5), dsh-esp32agent 0.1.4 (#197)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/ffcdba4736dd5af8bbcde711aeb46d246c24ac4f) | onehumanbeing |
| 2026-11-27 | [App 1.0.12, firmware 0.2.9: opening apps by name, whole-video feed sw…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/6dba69ff78998b6157a44dd546825b2821042a04) | onehumanbeing |
| 2026-11-26 | [README: add ten language translations and a language switcher (#193)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/dd32c21d3cf59da6214d2c28135a00da93fd748a) | onehumanbeing |
| 2026-11-26 | [App 1.0.11.1 (harness): long press, faster opening and typing, harnes…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/8451f3e6f038a548cfa49b0dddfa455e3565326b) | onehumanbeing |
| 2026-11-25 | [App 1.0.11 (#190)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/9331b8704e29acc51aefe2694e77f141b71d26a6) | onehumanbeing |
| 2026-11-24 | [README: first screen says what it does, which board to buy, and one-c…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/9b1d512ec319bf79ce572ebe65ee0d686f31a6bd) | onehumanbeing |
| 2026-11-24 | [README: link the setup guides for AI iPhone control, MCP and Claude C…](https://github.com/onehumanbeing/esp32-iphone-agent/commit/9ac751618ee644e947646a72b8e0fa6a340fb3fb) | onehumanbeing |
| 2026-11-23 | [Changelog: 1.0.10.1, significantly faster Chinese input (#185)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/90f450ea7c2741901a2b4102c8d209c930961912) | onehumanbeing |
| 2026-11-23 | [App 1.0.10.1: much faster Chinese input (#184)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/8e51f56b3ec3e2577226c8bfdc7ca6f2eaae8e30) | onehumanbeing |
| 2026-11-23 | [Hermes Agent plugin: esp32agent MCP server and manina skill (#183)](https://github.com/onehumanbeing/esp32-iphone-agent/commit/6af87ec7a5ad2f19e2d98d39222e19ca4fd1958b) | onehumanbeing |

[See all commits ↗](https://github.com/onehumanbeing/esp32-iphone-agent/commits)

## ⬇️ Get it

```bash
git clone https://github.com/onehumanbeing/esp32-iphone-agent.git
```
