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
| 🐞 **Open issues + PRs** | [21](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 82% · HTML 9% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.33.0](https://github.com/ancsemi/Haven/releases/tag/v4.33.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 27.3 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.35.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.35.0-beta.1) — Haven 4.35.0-beta.1 _(pre-release)_
<sub>2026-12-30 · today</sub>

> Early access build, for servers with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image. It has everything in 4.34.0-beta.2, plus:
> **Added**
> - **Sign in with your browser.** Haven Desktop's sign-in page has a button that opens your server in your own browser, where your password manager works. You confirm there, and type the 6 digit code it shows into the app. Your encrypted DMs unlock in the app too, and the server never sees the key. Your other devices are told about the new sign-in, the audit log records it, and the admin account confirms its password first. With Haven Desktop 1.10 and older, use the Copy link button and paste it into your browser. Admins can turn it off in Settings > Admin > Security.
> - "Delete forever" on an entry in the Message Logs, for when a member asks for something to be removed for good. It takes the saved message, its earlier versions and its files, preserved or not. Only the admin has it, and the audit log records it (asked for by MutantRabbit767).
> - People with the Manage Server permission can remove an entry from the Shippy Container leaderboard. Only the admin account could.
> **Changed**
> …

### [v4.34.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.34.0-beta.2) — Haven 4.34.0-beta.2 _(pre-release)_
<sub>2026-12-24 · 5d ago</sub>

> Early access build. It has everything in 4.34.0-beta.1, plus:
> **Changed**
> - In Settings, clicking the open page's name in the sidebar folds its list of sections away, and clicking it again brings the list back. An arrow beside the name shows which way it is.
> - A forum topic that a moderator closed stays closed: its author can no longer reopen it. Authors still close and reopen their own topics as before.
> - Someone in a timeout cannot vote in polls until it ends, the same as posting and reacting.
> - A display name can no longer be the same as another member's login name, even when that member goes by a different display name.
> …

### [v4.34.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.34.0-beta.1) — Haven 4.34.0-beta.1 _(pre-release)_
<sub>2026-12-24 · 6d ago</sub>

> Early access build. It has everything in 4.33.0, plus:
> **Added**
> - Co-hosted forum posts (#6042). In a post's Edit window its author can pick up to 10 members of the channel as co-hosts, who can then change the text, title and tags. The open topic shows when it was last edited and by whom, and a co-host's name appears on the post once they have edited it. Closing, deleting and the NSFW mark stay with the author and the moderators, a co-host can step down from the post's right-click menu, and two people editing at once are told instead of one overwriting the other.
> - Sign in again after time away: an admin setting (Settings > Admin > Security) that makes a device sign in again once it has been disconnected from the server for longer than 1, 4 or 12 hours, or 1, 3 or 7 days. Each device is counted on its own, so a lost phone is signed out even while the same account stays online somewhere else, and checking over the web API never counts as being online. Off by default.
> - Right-click a server icon in the server bar for Remove server. The red x in the corner of a server icon now appears only after the pointer has rested on the icon for half a second, so switching servers no longer removes one by accident.
> - Muting and unmuting your microphone can play a sound of your choice, at its own volume (Settings > Sounds: Mic Muted, Mic Unmuted, Mute Cue Vol). Two new built-in sounds, Beep and Click, are easier to hear over a game, and uploaded sounds work too. Nothing changes until you pick (thanks SerChiz).
> …

### [v4.33.0](https://github.com/ancsemi/Haven/releases/tag/v4.33.0) — Haven 4.33.0
<sub>2026-12-24 · 6d ago</sub>

> Updating is recommended for everyone: this release includes the security fixes from 4.32.1.
> If you run bots: in DMs and group chats a bot now has to send its messages encrypted. A bot that still sends plain text there gets an error that says what to change. Bots in channels are not affected.
> This release collects everything from the 4.33.0 early access builds up to beta 3, plus fixes found since.
> **Added**
> - Manage channels: one window for moving, tagging and ordering channels. Tick as many channels as you like (Shift+click ticks a range), then move them under another channel or to the top level, give them a tag or remove it, and move them up or down. Nothing changes for anyone until you press Save, and then it all saves at once. Open it from a channel's ⋯ menu or the 📋 button above the channel list; its Sorting button opens the sorting options.
> - Read receipts (#5995). In a DM, Sent, Delivered and Seen show under your last message, with the time it was seen. In channels and group chats, right-click your own message and pick Seen by to list who has read it and when. Both are off until you turn them on in Settings > Chat (Read receipts in DMs and group chats, Read receipts in channels): a DM shows them only when both people have the switch on, and Seen by lists only people who turned it on. Turning a switch off removes you from the lists straight away, and nothing about when you read is kept while it is off.
> …

### [v4.33.0-beta.4](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.4) — Haven 4.33.0-beta.4 _(pre-release)_
<sub>2026-12-22 · 7d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image. It has the same security fixes as 4.32.1, so please update.
> Changes since 4.33.0-beta.3:
> **Security**
> - A round of security fixes across the server, from a full review of the code: game scores, message handling, moderation, roles, sign-in, bots and profiles all got stricter checks. Updating is recommended for everyone.
> - The Shippy Container leaderboard only takes scores from rounds the server can confirm. An admin can remove an entry with the ✕ next to it.
> - Bots made by members who are not the admin follow the same rules as the person who made them: auto-mod applies to what they post, and they can only ping @everyone, @here or a role if that person can.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [Release 4.35.0-beta.1](https://github.com/ancsemi/Haven/commit/f00b9cc81a4ac1a4825cbdb79f238735cb558a1e) | ancsemi |
| 2026-12-30 | [Delete self-destructing messages on time when a timer fires early](https://github.com/ancsemi/Haven/commit/9363a517744de2f36c0bec9c462ad44274270f47) | ancsemi |
| 2026-12-30 | [Add sign in with your browser for Haven Desktop](https://github.com/ancsemi/Haven/commit/816a9f94e4db10d063c95ec2f3ab8833f97decbb) | ancsemi |
| 2026-12-30 | [Give every test server its own port](https://github.com/ancsemi/Haven/commit/7aa584f96c1b37f5ecb08607eb215caf5cd60dfb) | ancsemi |
| 2026-12-30 | [Let the admin delete one saved message for good](https://github.com/ancsemi/Haven/commit/e3d64c9a7c16b459c65dc5588609417dd0623515) | ancsemi |
| 2026-12-30 | [Give per-channel thread lookups their own allowance](https://github.com/ancsemi/Haven/commit/accc888e58d2688151c91c3db77c258d8e9f0d48) | ancsemi |
| 2026-12-29 | [Wait between retries of clashing PostgreSQL changes (#5781)](https://github.com/ancsemi/Haven/commit/57a2c735ad95cf42301d0ea16170064e2a83a2c0) | ancsemi |
| 2026-12-29 | [Let Haven Desktop say when the open chat is in front](https://github.com/ancsemi/Haven/commit/9cb72ea48ca467988ccb811808053a4806e2fbf3) | ancsemi |
| 2026-12-29 | [Run game windows apart from the chat page so they do not freeze](https://github.com/ancsemi/Haven/commit/b3f6b5d837a8d6cd4d1e135c8b5ac4e3fbb56724) | ancsemi |
| 2026-12-28 | [Line up window button rows and show the Send later list](https://github.com/ancsemi/Haven/commit/81cf302f8c69b60039124f8dfd1871dcc1f2c014) | ancsemi |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
