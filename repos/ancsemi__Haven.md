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
| 🍴 **Forks** | 136 |
| 🐞 **Open issues + PRs** | [18](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 82% · HTML 9% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.32.0](https://github.com/ancsemi/Haven/releases/tag/v4.32.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.7 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.33.0-beta.3](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.3) — Haven 4.33.0-beta.3 _(pre-release)_
<sub>2026-12-15 · 7d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.33.0-beta.2:
> **Changed**
> - More of Haven is in Brazilian Portuguese: the link preview size and theater controls, and the channel picker in Move Messages (thanks jepharaujo, #6021, #6022).
> **Fixed**
> - The RGB theme costs less and stops while Haven is in the background. It changed every color about 18 times a second whether or not anyone was looking, about a fifth of a processor core even with another window in front. It now changes about six times a second, which still looks like a smooth cycle, and holds its colors while another window has the keyboard.
> …

### [v4.33.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.2) — Haven 4.33.0-beta.2 _(pre-release)_
<sub>2026-12-15 · 7d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.33.0-beta.1:
> **Added**
> - Manage channels: one window for moving, tagging and ordering channels. Tick as many channels as you like (Shift+click ticks a range), then move them under another channel or to the top level, give them a tag or remove it, and move them up or down. Nothing changes for anyone until you press Save, and then it all saves at once. Open it from a channel's ⋯ menu or the 📋 button above the channel list; its Sorting button opens the sorting options.
> - Read receipts (#5995). In a DM, Sent, Delivered and Seen show under your last message, with the time it was seen. In channels and group chats, right-click your own message and pick Seen by to list who has read it and when. Both are off until you turn them on in Settings > Chat (Read receipts in DMs and group chats, Read receipts in channels): a DM shows them only when both people have the switch on, and Seen by lists only people who turned it on. Turning a switch off removes you from the lists straight away, and nothing about when you read is kept while it is off.
> - Bots get radio buttons, and can put a button, dropdown or radio in an embed's text. A radio (`"type": "radio"`) is one pick out of 2 to 25 drawn as a row of tabs rather than a list, so every choice is on show; it goes in an action row like a dropdown, and answers like a dropdown that takes exactly one value, so a bot that reads dropdowns needs no new code. A button, dropdown or radio listed in an embed's `widgets` and placed with `{{custom_id}}` sits on the line with the text instead of under the message, drawn small enough to read as part of the sentence, alongside the slider, toggle, countdown and progress bar that were already there. See "Embeds, Buttons and Dropdowns" in GUIDE.md.
> …

### [v4.33.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.1) — Haven 4.33.0-beta.1 _(pre-release)_
<sub>2026-12-09 · 13d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0:
> **Added**
> - Settings pages list their sections in the menu. Picking a page such as Safety or People & roles opens a short list under it (Moderation, Security, Auto-Mod, Mod Mode); clicking one jumps to it, and the list marks the section you are reading. On a phone the list is a second row under the pages.
> - Settings > Debug has a "Software drawing on Linux" switch for Haven Desktop on Linux (#5721): it draws the window without the graphics card while staying on native Wayland, to try if the window flickers and you would rather not use X11 mode. Off by default, uses more processor, and needs the next Haven Desktop version.
> - Profile cards show a collapsed "Previously Known As" section with a member's last five display names, so someone who renames stays recognizable. A name a moderator replaced is not listed, and neither is one that matches the blocked names list (thanks Amnibro, #5974).
> …

### [v4.32.0](https://github.com/ancsemi/Haven/releases/tag/v4.32.0) — Haven 4.32.0
<sub>2026-12-09 · 13d ago</sub>

> **Added**
> - Custom emojis uploaded from a browser with fingerprinting protection (LibreWolf, Mullvad, Firefox with resistFingerprinting) no longer come out as colored noise. The browser scrambles the cropped picture, so Haven now notices and uploads the picture whole instead (#5983).
> - The reaction picker and the quick reaction editor list the server's custom emojis at the top instead of at the very bottom (#5985, thanks Amnibro for the editor).
> - Voice says when it cannot reach someone. When a voice or screen share connection to a person in the call cannot be made (the usual cause: a server shared through a tunnel with no TURN server), both of you get a notice naming the other, a warning mark sits next to their name, and Details explains what failed and what to do. An admin gets a button straight to the TURN setting (#5973, thanks Amnibro).
> - The right-click menu works on messages in threads, forum topics and the pop-out DM window (#5975, thanks Amnibro).
> - A message the server refuses stays in the box, with the reason shown above it, instead of vanishing (thanks Amnibro).
> …

### [v4.32.0-beta.3](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.3) — Haven 4.32.0-beta.3 _(pre-release)_
<sub>2026-12-05 · 17d ago</sub>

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
| 2026-12-21 | [Open DMs in the full view from every entry point when chosen (#6037)](https://github.com/ancsemi/Haven/commit/88dbe668512e9c721e0cf7651f07433fad5073bc) | ancsemi |
| 2026-12-19 | [Create and vote on polls in the PostgreSQL preview (#6032)](https://github.com/ancsemi/Haven/commit/0b6c817a927f836b0b60370e68293f875ddf0dea) | envention-steve |
| 2026-12-19 | [Give the PostgreSQL middleware test's socket an on(), as real sockets…](https://github.com/ancsemi/Haven/commit/520f20ae19adb4566cd946a125851825030c1687) | ancsemi |
| 2026-12-19 | [Update semver to 7.8.6 (ReDoS in range parsing)](https://github.com/ancsemi/Haven/commit/93ff4b22782c6fa05a51f0c7f7c194b62287aaf4) | ancsemi |
| 2026-12-19 | [Idle sign-out: the sync check no longer refuses PostgreSQL sessions i…](https://github.com/ancsemi/Haven/commit/301b31425d66bc56e038512597cb726ec4f8a04c) | ancsemi |
| 2026-12-19 | [Add an admin setting that signs a device out after time away from the…](https://github.com/ancsemi/Haven/commit/d1d98436971ab0cf5fa7d7d7eda7425adce51355) | Amnibro |
| 2026-12-19 | [Add Remove server to a server icon's right-click menu and delay the c…](https://github.com/ancsemi/Haven/commit/39484c6defecb03e8f9a5e85c5d2a9457634981a) | Amnibro |
| 2026-12-19 | [Support channel management, forum settings and expiry on PostgreSQL (…](https://github.com/ancsemi/Haven/commit/70f3f5c2ee6b76938152431b5cb524b39e66c022) | Slyke |
| 2026-12-19 | [Post topics and replies in forum channels in the PostgreSQL preview (…](https://github.com/ancsemi/Haven/commit/7e4c8b656c66b8b17ea71ba9e3d7429af79cb77b) | envention-steve |
| 2026-12-19 | [Write row locks and UTC times once with db.sql helpers (#6034)](https://github.com/ancsemi/Haven/commit/eab924be49dbc469f315d77fa30d92c6f518c1ca) | envention-steve |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
