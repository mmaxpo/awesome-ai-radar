# ancsemi/Haven

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/ancsemi/Haven)

> Self-hosted private chat: no cloud, no telemetry, no Big Tech. Discord alternative that runs on your own machine.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Self-hosted private chat server (Discord alternative) |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 1.3k |
| 🍴 **Forks** | 134 |
| 🐞 **Open issues + PRs** | [18](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 82% · HTML 9% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.32.0](https://github.com/ancsemi/Haven/releases/tag/v4.32.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.9 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.33.0-beta.3](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.3) — Haven 4.33.0-beta.3 _(pre-release)_
<sub>2026-12-15 · today</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.33.0-beta.2:
> **Changed**
> - More of Haven is in Brazilian Portuguese: the link preview size and theater controls, and the channel picker in Move Messages (thanks jepharaujo, #6021, #6022).
> **Fixed**
> - The RGB theme costs less and stops while Haven is in the background. It changed every color about 18 times a second whether or not anyone was looking, about a fifth of a processor core even with another window in front. It now changes about six times a second, which still looks like a smooth cycle, and holds its colors while another window has the keyboard.
> …

### [v4.33.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.2) — Haven 4.33.0-beta.2 _(pre-release)_
<sub>2026-12-15 · yesterday</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.33.0-beta.1:
> **Added**
> - Manage channels: one window for moving, tagging and ordering channels. Tick as many channels as you like (Shift+click ticks a range), then move them under another channel or to the top level, give them a tag or remove it, and move them up or down. Nothing changes for anyone until you press Save, and then it all saves at once. Open it from a channel's ⋯ menu or the 📋 button above the channel list; its Sorting button opens the sorting options.
> - Read receipts (#5995). In a DM, Sent, Delivered and Seen show under your last message, with the time it was seen. In channels and group chats, right-click your own message and pick Seen by to list who has read it and when. Both are off until you turn them on in Settings > Chat (Read receipts in DMs and group chats, Read receipts in channels): a DM shows them only when both people have the switch on, and Seen by lists only people who turned it on. Turning a switch off removes you from the lists straight away, and nothing about when you read is kept while it is off.
> - Bots get radio buttons, and can put a button, dropdown or radio in an embed's text. A radio (`"type": "radio"`) is one pick out of 2 to 25 drawn as a row of tabs rather than a list, so every choice is on show; it goes in an action row like a dropdown, and answers like a dropdown that takes exactly one value, so a bot that reads dropdowns needs no new code. A button, dropdown or radio listed in an embed's `widgets` and placed with `{{custom_id}}` sits on the line with the text instead of under the message, drawn small enough to read as part of the sentence, alongside the slider, toggle, countdown and progress bar that were already there. See "Embeds, Buttons and Dropdowns" in GUIDE.md.
> …

### [v4.33.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.1) — Haven 4.33.0-beta.1 _(pre-release)_
<sub>2026-12-09 · 6d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0:
> **Added**
> - Settings pages list their sections in the menu. Picking a page such as Safety or People & roles opens a short list under it (Moderation, Security, Auto-Mod, Mod Mode); clicking one jumps to it, and the list marks the section you are reading. On a phone the list is a second row under the pages.
> - Settings > Debug has a "Software drawing on Linux" switch for Haven Desktop on Linux (#5721): it draws the window without the graphics card while staying on native Wayland, to try if the window flickers and you would rather not use X11 mode. Off by default, uses more processor, and needs the next Haven Desktop version.
> - Profile cards show a collapsed "Previously Known As" section with a member's last five display names, so someone who renames stays recognizable. A name a moderator replaced is not listed, and neither is one that matches the blocked names list (thanks Amnibro, #5974).
> …

### [v4.32.0](https://github.com/ancsemi/Haven/releases/tag/v4.32.0) — Haven 4.32.0
<sub>2026-12-09 · 6d ago</sub>

> **Added**
> - Custom emojis uploaded from a browser with fingerprinting protection (LibreWolf, Mullvad, Firefox with resistFingerprinting) no longer come out as colored noise. The browser scrambles the cropped picture, so Haven now notices and uploads the picture whole instead (#5983).
> - The reaction picker and the quick reaction editor list the server's custom emojis at the top instead of at the very bottom (#5985, thanks Amnibro for the editor).
> - Voice says when it cannot reach someone. When a voice or screen share connection to a person in the call cannot be made (the usual cause: a server shared through a tunnel with no TURN server), both of you get a notice naming the other, a warning mark sits next to their name, and Details explains what failed and what to do. An admin gets a button straight to the TURN setting (#5973, thanks Amnibro).
> - The right-click menu works on messages in threads, forum topics and the pop-out DM window (#5975, thanks Amnibro).
> - A message the server refuses stays in the box, with the reason shown above it, instead of vanishing (thanks Amnibro).
> …

### [v4.32.0-beta.3](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.3) — Haven 4.32.0-beta.3 _(pre-release)_
<sub>2026-12-05 · 10d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0-beta.2:
> **Added**
> - Custom emojis uploaded from a browser with fingerprinting protection (LibreWolf, Mullvad, Firefox with resistFingerprinting) no longer come out as colored noise. The browser scrambles the cropped picture, so Haven now notices and uploads the picture whole instead (#5983).
> - The reaction picker and the quick reaction editor list the server's custom emojis at the top instead of at the very bottom (#5985, thanks Amnibro for the editor).
> - Voice says when it cannot reach someone. When a voice or screen share connection to a person in the call cannot be made (the usual cause: a server shared through a tunnel with no TURN server), both of you get a notice naming the other, a warning mark sits next to their name, and Details explains what failed and what to do. An admin gets a button straight to the TURN setting (#5973, thanks Amnibro).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [Release 4.33.0-beta.3](https://github.com/ancsemi/Haven/commit/eaeadd090b66cd724b38ec6777259731ab8c967d) | ancsemi |
| 2026-12-15 | [Translate the Move Messages channel picker into Brazilian Portuguese …](https://github.com/ancsemi/Haven/commit/8ef80b962bff94cfc1434a73d88bc2d149984787) | jepharaujo |
| 2026-12-15 | [i18n: translate media preview controls into Brazilian Portuguese (#6021)](https://github.com/ancsemi/Haven/commit/61103c172d39846f24f68c4e9ce7085c49a46306) | jepharaujo |
| 2026-12-15 | [RGB theme: six color changes a second on a timer, paused in the backg…](https://github.com/ancsemi/Haven/commit/a21e39e957fc32016582e0de50b727a5ef710273) | ancsemi |
| 2026-12-15 | [Step looping decoration about ten times a second instead of every frame](https://github.com/ancsemi/Haven/commit/a5d0de5788c2b48b02c435449403c749a0d6bd83) | ancsemi |
| 2026-12-15 | [Release 4.33.0-beta.2](https://github.com/ancsemi/Haven/commit/8ccb0ef4dde3a18dd6a263448ef21e7f22cf2893) | ancsemi |
| 2026-12-14 | [Tutorials page: channel tagging step uses Manage channels](https://github.com/ancsemi/Haven/commit/3d1e4f9bf3a99b1ca0d5da21d99c4b523ee71255) | ancsemi |
| 2026-12-14 | [Stop new messages dragging a scrolled-up chat; tighten the bottom zone](https://github.com/ancsemi/Haven/commit/6a849ecc9c08c16a026148cc850dfb30d1f51d4f) | ancsemi |
| 2026-12-14 | [Shorten long bare links in messages to 50 characters (#6008)](https://github.com/ancsemi/Haven/commit/bffbc4ecf82da5556b534e544f9c35b1d70ed1cf) | ancsemi |
| 2026-12-14 | [Run the PostgreSQL app tests without editing the startup guard (#6019)](https://github.com/ancsemi/Haven/commit/b5963f20f4afb90fdd2a8619b9358f5182003a5f) | envention-steve |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
