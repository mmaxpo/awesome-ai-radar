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
| 🐞 **Open issues + PRs** | [20](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 83% · HTML 9% · CSS 7% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.34.0](https://github.com/ancsemi/Haven/releases/tag/v4.34.0) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 27.6 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.35.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.35.0-beta.2) — Haven 4.35.0-beta.2 _(pre-release)_
<sub>2026-12-30 · yesterday</sub>

> This is an early access build. It has the same security fixes as Haven 4.34.0, so everyone on early access should update to it.
> **Fixed**
> - Security fixes.
> - Joining a channel, or being invited to one, no longer adds you to its sub-channels whose join code is hidden. People are added to those by name, as with private ones.
> Everything else is the same as 4.35.0-beta.1.

### [v4.34.0](https://github.com/ancsemi/Haven/releases/tag/v4.34.0) — Haven 4.34.0
<sub>2026-12-30 · yesterday</sub>

> This release has security fixes, so please update when you can. It also collects everything from the 4.34.0 early access builds.
> Haven Desktop 1.11.0 comes out alongside it.
> **Added**
> - Co-hosted forum posts (#6042). In a post's Edit window its author can pick up to 10 members of the channel as co-hosts, who can then change the text, title and tags. The open topic shows when it was last edited and by whom, and a co-host's name appears on the post once they have edited it. Closing, deleting and the NSFW mark stay with the author and the moderators, a co-host can step down from the post's right-click menu, and two people editing at once are told instead of one overwriting the other.
> - Sign in again after time away: an admin setting (Settings > Admin > Security) that makes a device sign in again once it has been disconnected from the server for longer than 1, 4 or 12 hours, or 1, 3 or 7 days. Each device is counted on its own, so a lost phone is signed out even while the same account stays online somewhere else, and checking over the web API never counts as being online. Off by default.
> - Right-click a server icon in the server bar for Remove server. The red x in the corner of a server icon now appears only after the pointer has rested on the icon for half a second, so switching servers no longer removes one by accident.
> …

### [v4.35.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.35.0-beta.1) — Haven 4.35.0-beta.1 _(pre-release)_
<sub>2026-12-30 · 2d ago</sub>

> Early access build, for servers with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image. It has everything in 4.34.0-beta.2, plus:
> **Added**
> - **Sign in with your browser.** Haven Desktop's sign-in page has a button that opens your server in your own browser, where your password manager works. You confirm there, and type the 6 digit code it shows into the app. Your encrypted DMs unlock in the app too, and the server never sees the key. Your other devices are told about the new sign-in, the audit log records it, and the admin account confirms its password first. With Haven Desktop 1.10 and older, use the Copy link button and paste it into your browser. Admins can turn it off in Settings > Admin > Security.
> - "Delete forever" on an entry in the Message Logs, for when a member asks for something to be removed for good. It takes the saved message, its earlier versions and its files, preserved or not. Only the admin has it, and the audit log records it (asked for by MutantRabbit767).
> - People with the Manage Server permission can remove an entry from the Shippy Container leaderboard. Only the admin account could.
> **Changed**
> …

### [v4.34.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.34.0-beta.2) — Haven 4.34.0-beta.2 _(pre-release)_
<sub>2026-12-24 · 7d ago</sub>

> Early access build. It has everything in 4.34.0-beta.1, plus:
> **Changed**
> - In Settings, clicking the open page's name in the sidebar folds its list of sections away, and clicking it again brings the list back. An arrow beside the name shows which way it is.
> - A forum topic that a moderator closed stays closed: its author can no longer reopen it. Authors still close and reopen their own topics as before.
> - Someone in a timeout cannot vote in polls until it ends, the same as posting and reacting.
> - A display name can no longer be the same as another member's login name, even when that member goes by a different display name.
> …

### [v4.34.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.34.0-beta.1) — Haven 4.34.0-beta.1 _(pre-release)_
<sub>2026-12-24 · 8d ago</sub>

> Early access build. It has everything in 4.33.0, plus:
> **Added**
> - Co-hosted forum posts (#6042). In a post's Edit window its author can pick up to 10 members of the channel as co-hosts, who can then change the text, title and tags. The open topic shows when it was last edited and by whom, and a co-host's name appears on the post once they have edited it. Closing, deleting and the NSFW mark stay with the author and the moderators, a co-host can step down from the post's right-click menu, and two people editing at once are told instead of one overwriting the other.
> - Sign in again after time away: an admin setting (Settings > Admin > Security) that makes a device sign in again once it has been disconnected from the server for longer than 1, 4 or 12 hours, or 1, 3 or 7 days. Each device is counted on its own, so a lost phone is signed out even while the same account stays online somewhere else, and checking over the web API never counts as being online. Off by default.
> - Right-click a server icon in the server bar for Remove server. The red x in the corner of a server icon now appears only after the pointer has rested on the icon for half a second, so switching servers no longer removes one by accident.
> - Muting and unmuting your microphone can play a sound of your choice, at its own volume (Settings > Sounds: Mic Muted, Mic Unmuted, Mute Cue Vol). Two new built-in sounds, Beep and Click, are easier to hear over a game, and uploaded sounds work too. Nothing changes until you pick (thanks SerChiz).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [Add webhooks, import and backups to the changelog (#6060)](https://github.com/ancsemi/Haven/commit/8a6d2effaecfeb6ff4d689b494209465406b9046) | ancsemi |
| 2026-12-31 | [Run webhooks, import, templates and backups on both databases (#6060)](https://github.com/ancsemi/Haven/commit/81e292ba86c5bcfc03190eb150b16c173fc30b2b) | envention-steve |
| 2026-12-31 | [Update the changelog for the merged database work](https://github.com/ancsemi/Haven/commit/83cc5bd2d457537b7e9e48bd32a0ec0515517c21) | ancsemi |
| 2026-12-31 | [Match two Portuguese image hints to the English ones (#6061)](https://github.com/ancsemi/Haven/commit/fc2c41ba0aec97cf0e5751d840f5f6746a159d18) | ancsemi |
| 2026-12-31 | [Skip two upload tests that Windows cannot run (#6057)](https://github.com/ancsemi/Haven/commit/73ec91e8e4e36e81704dbbf909ba7d37896a5f3a) | ancsemi |
| 2026-12-31 | [Fix photos keeping their location when Windows locks the file](https://github.com/ancsemi/Haven/commit/fe2a16dab18dca634c8daab2fbf74ac8922fd183) | ancsemi |
| 2026-12-31 | [Run joining, leaving, inviting and removing on both databases (#6058)](https://github.com/ancsemi/Haven/commit/2b5dd13147cbc570dd896774053a0eaf0883580a) | envention-steve |
| 2026-12-31 | [Run search, media and scheduled messages on both databases (#6056)](https://github.com/ancsemi/Haven/commit/8d3820a12b30d6eb272ad2f79ce4e1501638662e) | envention-steve |
| 2026-12-31 | [Run chat files, sounds, emojis and stickers on both databases (#6059)](https://github.com/ancsemi/Haven/commit/2484e2cbee28b3266c00d208ef70d9d1effd3987) | envention-steve |
| 2026-12-31 | [Support AutoMod actions and media cache clearing on PostgreSQL (#6053)](https://github.com/ancsemi/Haven/commit/b94b13cfdc764b43e3172ca28aa24bd0881c0663) | Slyke |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
