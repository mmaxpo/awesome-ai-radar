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
| 🐞 **Open issues + PRs** | [11](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 82% · HTML 9% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.33.0](https://github.com/ancsemi/Haven/releases/tag/v4.33.0) — 2026-12-24 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 26.2 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.34.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.34.0-beta.2) — Haven 4.34.0-beta.2 _(pre-release)_
<sub>2026-12-24 · 3d ago</sub>

> Early access build. It has everything in 4.34.0-beta.1, plus:
> **Changed**
> - In Settings, clicking the open page's name in the sidebar folds its list of sections away, and clicking it again brings the list back. An arrow beside the name shows which way it is.
> - A forum topic that a moderator closed stays closed: its author can no longer reopen it. Authors still close and reopen their own topics as before.
> - Someone in a timeout cannot vote in polls until it ends, the same as posting and reacting.
> - A display name can no longer be the same as another member's login name, even when that member goes by a different display name.
> …

### [v4.34.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.34.0-beta.1) — Haven 4.34.0-beta.1 _(pre-release)_
<sub>2026-12-24 · 4d ago</sub>

> Early access build. It has everything in 4.33.0, plus:
> **Added**
> - Co-hosted forum posts (#6042). In a post's Edit window its author can pick up to 10 members of the channel as co-hosts, who can then change the text, title and tags. The open topic shows when it was last edited and by whom, and a co-host's name appears on the post once they have edited it. Closing, deleting and the NSFW mark stay with the author and the moderators, a co-host can step down from the post's right-click menu, and two people editing at once are told instead of one overwriting the other.
> - Sign in again after time away: an admin setting (Settings > Admin > Security) that makes a device sign in again once it has been disconnected from the server for longer than 1, 4 or 12 hours, or 1, 3 or 7 days. Each device is counted on its own, so a lost phone is signed out even while the same account stays online somewhere else, and checking over the web API never counts as being online. Off by default.
> - Right-click a server icon in the server bar for Remove server. The red x in the corner of a server icon now appears only after the pointer has rested on the icon for half a second, so switching servers no longer removes one by accident.
> - Muting and unmuting your microphone can play a sound of your choice, at its own volume (Settings > Sounds: Mic Muted, Mic Unmuted, Mute Cue Vol). Two new built-in sounds, Beep and Click, are easier to hear over a game, and uploaded sounds work too. Nothing changes until you pick (thanks SerChiz).
> …

### [v4.33.0](https://github.com/ancsemi/Haven/releases/tag/v4.33.0) — Haven 4.33.0
<sub>2026-12-24 · 4d ago</sub>

> Updating is recommended for everyone: this release includes the security fixes from 4.32.1.
> If you run bots: in DMs and group chats a bot now has to send its messages encrypted. A bot that still sends plain text there gets an error that says what to change. Bots in channels are not affected.
> This release collects everything from the 4.33.0 early access builds up to beta 3, plus fixes found since.
> **Added**
> - Manage channels: one window for moving, tagging and ordering channels. Tick as many channels as you like (Shift+click ticks a range), then move them under another channel or to the top level, give them a tag or remove it, and move them up or down. Nothing changes for anyone until you press Save, and then it all saves at once. Open it from a channel's ⋯ menu or the 📋 button above the channel list; its Sorting button opens the sorting options.
> - Read receipts (#5995). In a DM, Sent, Delivered and Seen show under your last message, with the time it was seen. In channels and group chats, right-click your own message and pick Seen by to list who has read it and when. Both are off until you turn them on in Settings > Chat (Read receipts in DMs and group chats, Read receipts in channels): a DM shows them only when both people have the switch on, and Seen by lists only people who turned it on. Turning a switch off removes you from the lists straight away, and nothing about when you read is kept while it is off.
> …

### [v4.33.0-beta.4](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.4) — Haven 4.33.0-beta.4 _(pre-release)_
<sub>2026-12-22 · 5d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image. It has the same security fixes as 4.32.1, so please update.
> Changes since 4.33.0-beta.3:
> **Security**
> - A round of security fixes across the server, from a full review of the code: game scores, message handling, moderation, roles, sign-in, bots and profiles all got stricter checks. Updating is recommended for everyone.
> - The Shippy Container leaderboard only takes scores from rounds the server can confirm. An admin can remove an entry with the ✕ next to it.
> - Bots made by members who are not the admin follow the same rules as the person who made them: auto-mod applies to what they post, and they can only ping @everyone, @here or a role if that person can.
> …

### [v4.32.1](https://github.com/ancsemi/Haven/releases/tag/v4.32.1) — Haven 4.32.1
<sub>2026-12-22 · 5d ago</sub>

> A security update for every Haven server. Please update when you can.
> - A round of security fixes across the server, from a full review of the code: game scores, message handling, moderation, roles, sign-in, bots and profiles all got stricter checks.
> - The Shippy Container leaderboard only takes scores from rounds the server can confirm. An admin can remove an entry with the ✕ next to it.
> - Bots made by members who are not the admin follow the same rules as the person who made them: auto-mod applies to what they post, and they can only ping @everyone, @here or a role if that person can. Bots made by the admin work as before.
> Nothing needs changing in your settings, and there are no new features in this one. Servers on early access get the same fixes in 4.33.0-beta.4.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [Show Desktop menu settings as they are when changed from its menus](https://github.com/ancsemi/Haven/commit/373770e8cb73dc3aeb94925ca97d02658055628f) | ancsemi |
| 2026-12-28 | [Let Manage Server remove leaderboard scores](https://github.com/ancsemi/Haven/commit/d5ea786be6b7565567a9b0b333be3564d87b7207) | ancsemi |
| 2026-12-28 | [List the merged translations and database work in the changelog](https://github.com/ancsemi/Haven/commit/22c9e744d1e62f368838a57ae09fb731e6a73ef7) | ancsemi |
| 2026-12-28 | [Let admins enter the voice relay's local address (#6048)](https://github.com/ancsemi/Haven/commit/b2d9bb8a81260b0d44d7e89087ccd72eba21dadf) | ancsemi |
| 2026-12-28 | [Load server settings after several quick reloads](https://github.com/ancsemi/Haven/commit/7b6c61b8bd8a9a0f8e643147447132d9ffe5317e) | ancsemi |
| 2026-12-28 | [Share forum lists, blog rules and co-hosts across backends (#6043)](https://github.com/ancsemi/Haven/commit/d3d37340ca11da09c8b5bfae54f56306ea70e998) | envention-steve |
| 2026-12-28 | [Run calendars, badges and channel types on both databases (#5781) (#6…](https://github.com/ancsemi/Haven/commit/02da64df229246a85e346fec0dc3d0cffee70e57) | envention-steve |
| 2026-12-28 | [Use one set of pin, protection and reaction code for both databases (…](https://github.com/ancsemi/Haven/commit/f0078bc0d4167db53dd69144ff90035dde8758a5) | envention-steve |
| 2026-12-28 | [Share the Channel Functions switches across backends (#6044)](https://github.com/ancsemi/Haven/commit/60cee9aa4b80ba7c448c46335507cafcd8e1fe89) | envention-steve |
| 2026-12-28 | [Translate Lite Mode settings into Brazilian Portuguese (#6050)](https://github.com/ancsemi/Haven/commit/df2befef5a27608f5e83f8e144c616658b695368) | jepharaujo |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
