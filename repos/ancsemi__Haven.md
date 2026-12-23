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
| 🍴 **Forks** | 137 |
| 🐞 **Open issues + PRs** | [19](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 82% · HTML 9% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.32.1](https://github.com/ancsemi/Haven/releases/tag/v4.32.1) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.8 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.33.0-beta.4](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.4) — Haven 4.33.0-beta.4 _(pre-release)_
<sub>2026-12-22 · today</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image. It has the same security fixes as 4.32.1, so please update.
> Changes since 4.33.0-beta.3:
> **Security**
> - A round of security fixes across the server, from a full review of the code: game scores, message handling, moderation, roles, sign-in, bots and profiles all got stricter checks. Updating is recommended for everyone.
> - The Shippy Container leaderboard only takes scores from rounds the server can confirm. An admin can remove an entry with the ✕ next to it.
> - Bots made by members who are not the admin follow the same rules as the person who made them: auto-mod applies to what they post, and they can only ping @everyone, @here or a role if that person can.
> …

### [v4.32.1](https://github.com/ancsemi/Haven/releases/tag/v4.32.1) — Haven 4.32.1
<sub>2026-12-22 · today</sub>

> A security update for every Haven server. Please update when you can.
> - A round of security fixes across the server, from a full review of the code: game scores, message handling, moderation, roles, sign-in, bots and profiles all got stricter checks.
> - The Shippy Container leaderboard only takes scores from rounds the server can confirm. An admin can remove an entry with the ✕ next to it.
> - Bots made by members who are not the admin follow the same rules as the person who made them: auto-mod applies to what they post, and they can only ping @everyone, @here or a role if that person can. Bots made by the admin work as before.
> Nothing needs changing in your settings, and there are no new features in this one. Servers on early access get the same fixes in 4.33.0-beta.4.

### [v4.33.0-beta.3](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.3) — Haven 4.33.0-beta.3 _(pre-release)_
<sub>2026-12-15 · 8d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.33.0-beta.2:
> **Changed**
> - More of Haven is in Brazilian Portuguese: the link preview size and theater controls, and the channel picker in Move Messages (thanks jepharaujo, #6021, #6022).
> **Fixed**
> - The RGB theme costs less and stops while Haven is in the background. It changed every color about 18 times a second whether or not anyone was looking, about a fifth of a processor core even with another window in front. It now changes about six times a second, which still looks like a smooth cycle, and holds its colors while another window has the keyboard.
> …

### [v4.33.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.2) — Haven 4.33.0-beta.2 _(pre-release)_
<sub>2026-12-15 · 8d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.33.0-beta.1:
> **Added**
> - Manage channels: one window for moving, tagging and ordering channels. Tick as many channels as you like (Shift+click ticks a range), then move them under another channel or to the top level, give them a tag or remove it, and move them up or down. Nothing changes for anyone until you press Save, and then it all saves at once. Open it from a channel's ⋯ menu or the 📋 button above the channel list; its Sorting button opens the sorting options.
> - Read receipts (#5995). In a DM, Sent, Delivered and Seen show under your last message, with the time it was seen. In channels and group chats, right-click your own message and pick Seen by to list who has read it and when. Both are off until you turn them on in Settings > Chat (Read receipts in DMs and group chats, Read receipts in channels): a DM shows them only when both people have the switch on, and Seen by lists only people who turned it on. Turning a switch off removes you from the lists straight away, and nothing about when you read is kept while it is off.
> - Bots get radio buttons, and can put a button, dropdown or radio in an embed's text. A radio (`"type": "radio"`) is one pick out of 2 to 25 drawn as a row of tabs rather than a list, so every choice is on show; it goes in an action row like a dropdown, and answers like a dropdown that takes exactly one value, so a bot that reads dropdowns needs no new code. A button, dropdown or radio listed in an embed's `widgets` and placed with `{{custom_id}}` sits on the line with the text instead of under the message, drawn small enough to read as part of the sentence, alongside the slider, toggle, countdown and progress bar that were already there. See "Embeds, Buttons and Dropdowns" in GUIDE.md.
> …

### [v4.33.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.1) — Haven 4.33.0-beta.1 _(pre-release)_
<sub>2026-12-09 · 14d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0:
> **Added**
> - Settings pages list their sections in the menu. Picking a page such as Safety or People & roles opens a short list under it (Moderation, Security, Auto-Mod, Mod Mode); clicking one jumps to it, and the list marks the section you are reading. On a phone the list is a second row under the pages.
> - Settings > Debug has a "Software drawing on Linux" switch for Haven Desktop on Linux (#5721): it draws the window without the graphics card while staying on native Wayland, to try if the window flickers and you would rather not use X11 mode. Off by default, uses more processor, and needs the next Haven Desktop version.
> - Profile cards show a collapsed "Previously Known As" section with a member's last five display names, so someone who renames stays recognizable. A name a moderator replaced is not listed, and neither is one that matches the blocked names list (thanks Amnibro, #5974).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [Expect a refusal for broken sound settings on PostgreSQL](https://github.com/ancsemi/Haven/commit/bb59adddf55b95e353414c08619164f98e2d06a6) | ancsemi |
| 2026-12-22 | [Website: Haven Desktop 1.10.1](https://github.com/ancsemi/Haven/commit/955593f6ac8a93fc5bc635e9739e520d22d996bf) | ancsemi |
| 2026-12-22 | [Website: Haven 4.32.1](https://github.com/ancsemi/Haven/commit/172d9fe6b21b86c894e5a7d2dcc6018565c7f035) | ancsemi |
| 2026-12-22 | [Release 4.33.0-beta.4](https://github.com/ancsemi/Haven/commit/68eb3066b2342af82dcf650fa6e1ee47b730023c) | ancsemi |
| 2026-12-22 | [Reconnect after a password change made on this page](https://github.com/ancsemi/Haven/commit/36cc859cc9de19b059adf33c913e9687b0c473ce) | ancsemi |
| 2026-12-22 | [Let the key backup be saved again right after a password change](https://github.com/ancsemi/Haven/commit/6964547623c03f9e4a7189d7a47556209e0f638a) | ancsemi |
| 2026-12-22 | [Changelog: security fixes](https://github.com/ancsemi/Haven/commit/d1af35368e01ecf8dd1a122b4184b6c35360b4dd) | ancsemi |
| 2026-12-22 | [Test the server rules against a running server](https://github.com/ancsemi/Haven/commit/27e3bc50cc70e654f97a1431adbe28e9e7f210a3) | ancsemi |
| 2026-12-22 | [Escape a few more values in the client and drop leftover files](https://github.com/ancsemi/Haven/commit/ebc6cffc8e2992df9b78971e826a2a6a2061eecb) | ancsemi |
| 2026-12-22 | [Tighten profile, key and upload checks](https://github.com/ancsemi/Haven/commit/d6ca75a68d063eaa3540c9e71a5bf6c53b1ecc67) | ancsemi |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
