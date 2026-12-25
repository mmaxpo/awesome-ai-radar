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
| 🍴 **Forks** | 138 |
| 🐞 **Open issues + PRs** | [14](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 82% · HTML 9% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.33.0](https://github.com/ancsemi/Haven/releases/tag/v4.33.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 26.5 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.34.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.34.0-beta.2) — Haven 4.34.0-beta.2 _(pre-release)_
<sub>2026-12-24 · today</sub>

> Early access build. It has everything in 4.34.0-beta.1, plus:
> **Changed**
> - In Settings, clicking the open page's name in the sidebar folds its list of sections away, and clicking it again brings the list back. An arrow beside the name shows which way it is.
> - A forum topic that a moderator closed stays closed: its author can no longer reopen it. Authors still close and reopen their own topics as before.
> - Someone in a timeout cannot vote in polls until it ends, the same as posting and reacting.
> - A display name can no longer be the same as another member's login name, even when that member goes by a different display name.
> …

### [v4.34.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.34.0-beta.1) — Haven 4.34.0-beta.1 _(pre-release)_
<sub>2026-12-24 · yesterday</sub>

> Early access build. It has everything in 4.33.0, plus:
> **Added**
> - Co-hosted forum posts (#6042). In a post's Edit window its author can pick up to 10 members of the channel as co-hosts, who can then change the text, title and tags. The open topic shows when it was last edited and by whom, and a co-host's name appears on the post once they have edited it. Closing, deleting and the NSFW mark stay with the author and the moderators, a co-host can step down from the post's right-click menu, and two people editing at once are told instead of one overwriting the other.
> - Sign in again after time away: an admin setting (Settings > Admin > Security) that makes a device sign in again once it has been disconnected from the server for longer than 1, 4 or 12 hours, or 1, 3 or 7 days. Each device is counted on its own, so a lost phone is signed out even while the same account stays online somewhere else, and checking over the web API never counts as being online. Off by default.
> - Right-click a server icon in the server bar for Remove server. The red x in the corner of a server icon now appears only after the pointer has rested on the icon for half a second, so switching servers no longer removes one by accident.
> - Muting and unmuting your microphone can play a sound of your choice, at its own volume (Settings > Sounds: Mic Muted, Mic Unmuted, Mute Cue Vol). Two new built-in sounds, Beep and Click, are easier to hear over a game, and uploaded sounds work too. Nothing changes until you pick (thanks SerChiz).
> …

### [v4.33.0](https://github.com/ancsemi/Haven/releases/tag/v4.33.0) — Haven 4.33.0
<sub>2026-12-24 · yesterday</sub>

> Updating is recommended for everyone: this release includes the security fixes from 4.32.1.
> If you run bots: in DMs and group chats a bot now has to send its messages encrypted. A bot that still sends plain text there gets an error that says what to change. Bots in channels are not affected.
> This release collects everything from the 4.33.0 early access builds up to beta 3, plus fixes found since.
> **Added**
> - Manage channels: one window for moving, tagging and ordering channels. Tick as many channels as you like (Shift+click ticks a range), then move them under another channel or to the top level, give them a tag or remove it, and move them up or down. Nothing changes for anyone until you press Save, and then it all saves at once. Open it from a channel's ⋯ menu or the 📋 button above the channel list; its Sorting button opens the sorting options.
> - Read receipts (#5995). In a DM, Sent, Delivered and Seen show under your last message, with the time it was seen. In channels and group chats, right-click your own message and pick Seen by to list who has read it and when. Both are off until you turn them on in Settings > Chat (Read receipts in DMs and group chats, Read receipts in channels): a DM shows them only when both people have the switch on, and Seen by lists only people who turned it on. Turning a switch off removes you from the lists straight away, and nothing about when you read is kept while it is off.
> …

### [v4.33.0-beta.4](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.4) — Haven 4.33.0-beta.4 _(pre-release)_
<sub>2026-12-22 · 2d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image. It has the same security fixes as 4.32.1, so please update.
> Changes since 4.33.0-beta.3:
> **Security**
> - A round of security fixes across the server, from a full review of the code: game scores, message handling, moderation, roles, sign-in, bots and profiles all got stricter checks. Updating is recommended for everyone.
> - The Shippy Container leaderboard only takes scores from rounds the server can confirm. An admin can remove an entry with the ✕ next to it.
> - Bots made by members who are not the admin follow the same rules as the person who made them: auto-mod applies to what they post, and they can only ping @everyone, @here or a role if that person can.
> …

### [v4.32.1](https://github.com/ancsemi/Haven/releases/tag/v4.32.1) — Haven 4.32.1
<sub>2026-12-22 · 2d ago</sub>

> A security update for every Haven server. Please update when you can.
> - A round of security fixes across the server, from a full review of the code: game scores, message handling, moderation, roles, sign-in, bots and profiles all got stricter checks.
> - The Shippy Container leaderboard only takes scores from rounds the server can confirm. An admin can remove an entry with the ✕ next to it.
> - Bots made by members who are not the admin follow the same rules as the person who made them: auto-mod applies to what they post, and they can only ping @everyone, @here or a role if that person can. Bots made by the admin work as before.
> Nothing needs changing in your settings, and there are no new features in this one. Servers on early access get the same fixes in 4.33.0-beta.4.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [Release 4.34.0-beta.2](https://github.com/ancsemi/Haven/commit/bc2c88e9f618e4dd97b4f1f18cb22e40d947d301) | ancsemi |
| 2026-12-24 | [Fold the section list in the Settings sidebar](https://github.com/ancsemi/Haven/commit/79574f653737381232dc065e4d09ed115ca97f28) | ancsemi |
| 2026-12-24 | [Refuse display names that copy a member's login name](https://github.com/ancsemi/Haven/commit/792db36a3dc2adb88022a73045cdd778eaadee77) | ancsemi |
| 2026-12-24 | [No poll votes during a timeout](https://github.com/ancsemi/Haven/commit/dc44ff54dc296b22cac1942df4ca78468325dad0) | ancsemi |
| 2026-12-24 | [Keep a topic closed when a moderator closed it](https://github.com/ancsemi/Haven/commit/c974e534497290005830f6a31b08408f0e1c5870) | ancsemi |
| 2026-12-24 | [Release 4.34.0-beta.1](https://github.com/ancsemi/Haven/commit/47a3e296e322390912fa72f01897f1f6e5658d58) | ancsemi |
| 2026-12-24 | [Co-hosted forum posts, with last edited time and name (#6042)](https://github.com/ancsemi/Haven/commit/a1938ccf5b76365cda670f73d7ee552ff891c969) | ancsemi |
| 2026-12-24 | [Share channel setting and admin list handlers across backends (#6041)](https://github.com/ancsemi/Haven/commit/0a2adda10b8b40f7bb8ba2b58117918cc2a25dbc) | envention-steve |
| 2026-12-24 | [Share profile, preference and encryption key handlers across backends…](https://github.com/ancsemi/Haven/commit/ca3a45b7798e502f7f6347e4c2ae67ef0411e6ec) | envention-steve |
| 2026-12-24 | [Website and changelog: Haven 4.33.0](https://github.com/ancsemi/Haven/commit/9aad807b68ba5073ca92d1d317c9bc95efe6ae44) | ancsemi |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
