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
| 🍴 **Forks** | 131 |
| 🐞 **Open issues + PRs** | [15](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 82% · HTML 9% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.31.1](https://github.com/ancsemi/Haven/releases/tag/v4.31.1) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.0 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.31.1](https://github.com/ancsemi/Haven/releases/tag/v4.31.1) — Haven 4.31.1
<sub>2026-12-01 · 2d ago</sub>

> A security update. Updating is recommended for every server.
> **Fixed**
> - Security: updated two libraries Haven is built on after advisories published on 2026-12-01. One of them (engine.io, the live connection layer) let a single bad request take a server down.
> Nothing else changes from 4.31.0.
> The Docker image is now on Docker Hub as well, as `ancsemi/haven`, with the same tags as the GitHub one.

### [v4.32.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.2) — Haven 4.32.0-beta.2 _(pre-release)_
<sub>2026-12-01 · 2d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0-beta.1:
> **Added**
> - The Docker image is on Docker Hub as well, as `ancsemi/haven`, with the same tags as the GitHub one (`latest`, `beta` and each version). NAS apps that only search and update from Docker Hub, such as Synology Container Manager, can now find Haven and update it in place (asked for by Desmond).
> - Brazilian Portuguese: the voice and video settings and disappearing messages are translated (thanks jepharaujo, #5971, #5972).
> **Fixed**
> …

### [v4.32.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.1) — Haven 4.32.0-beta.1 _(pre-release)_
<sub>2026-11-30 · 3d ago</sub>

> Early access build: new work that has not been through a stable release yet. Servers get it only with Settings > Admin > Early access updates turned on (Docker: the `:beta` image). Everything in stable 4.31.0 is included.
> **Added**
> - The welcome message can show the new member's picture, count the members, and open the member's profile. Tick Attach profile picture under Welcome Message and the picture they picked on the Register form appears above it; the message links that same upload instead of copying it, so it stays even if they change pictures later. `{total}` puts in how many members the server has with them, leaving out bots and guests. The greeted name opens their profile card, until the account is deleted.
> - An optional profile picture on the Register form. It takes a JPG, PNG, GIF or WebP up to the server's profile picture limit, which is shown under the field, and goes up as soon as the account is created. The Postgres preview does not offer it yet, since it cannot take uploads.
> - Focus Classic's rail can be arranged. The pencil under it (or a right-click on the rail) adds shortcuts for Games, Search, Pinned, Threads, Media, Members, Themes, Settings and Support, and removes or reorders icons; dragging an icon on the rail moves it too. Server always stays. Alt+1 to Alt+9 follow the new order, and the choice is saved in this browser.
> - Calendar channels (asked for by Raidenphantom). Tick Calendar when creating a channel, or turn it on in Channel Functions, and the channel shows a month of events instead of messages. Members who can post add events with a title, time or all-day dates, place, details and color; everyone can answer Going, Maybe or Can't go and see who else is coming. Events update live, show in each member's own time zone, and only their creator or someone with Delete Messages can change them. A read-only calendar keeps adding events to the people with the read-only override.
> …

### [v4.31.0](https://github.com/ancsemi/Haven/releases/tag/v4.31.0) — Haven 4.31.0
<sub>2026-11-30 · 3d ago</sub>

> **Added**
> - Bot accounts: Settings → Bots & data now has Webhooks and Bots as separate pages. A bot is a member account a program signs in to with a token, so it can do anything a member can, wherever its roles let it; webhooks are unchanged. Making one needs the new Bot Manager permission. A bot gets the roles and channels a new member gets, and its page has its token (shown once, with Make new token), name, picture, Enable/Disable, a list of Bot Creators who may look after it without any other permission (only the admin and Bot Managers change that list), its channels (added and removed by the Manage members rules) and, for people who can manage roles, Manage this bot's roles. A bot that has never posted can be deleted by a Bot Manager; after that only the admin can, and its messages go with it. Bot accounts carry a BOT tag, can post embeds, buttons and dropdowns, and get clicks straight over their own connection. See "Bot Accounts" in GUIDE.md.
> - Bots can post embeds, buttons and dropdowns, in the same JSON shapes Discord uses, so a Discord bot's payload works as it is. Embeds show a colored card with a title, text, fields, pictures and a footer. Buttons come in the primary, secondary, green, red and link styles. Dropdowns allow one pick or several. A click or a pick is checked and sent to the bot's callback URL, signed, and the bot answers with a private reply, a new message, or an edit that changes the message (a bot's edit can now replace its embeds and buttons). See "Embeds, Buttons and Dropdowns" in GUIDE.md.
> - Two new desktop layouts in Settings > Layout (thanks Amnibro, #5928). Focus puts the conversation that needs you in the middle, with menus in a dock along the bottom, and moves you to the next thing to answer when you send. Focus Classic shows one list at a time (Server, DMs, Activity, You) beside the chat. Both are off unless you pick them. In a call, the channel list also shows a red dot next to anyone sharing their screen; click it to watch.
> - Drag a soundboard sound onto another to put it where you want it (asked for by Raidenphantom). The order is yours alone and follows you to every device; the Soundboard panel, the pop-up and the pop-out all use it, and sounds you have not moved keep their place after the ones you have.
> - Small text: a line that starts with `-# ` shows small and muted, the way Discord does, so it also reads right in messages that come across Ferry (asked for by test1). The formatting menu has a Small text row.
> …

### [v4.31.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.31.0-beta.1) — Haven 4.31.0-beta.1 _(pre-release)_
<sub>2026-11-23 · 10d ago</sub>

> This is an early access build: new work that has not been through a stable release yet. Servers get it only with Settings > Admin > Early access updates switched on (Docker: the `:beta` image). Everything in stable 4.30.0 is included.
> **Added**
> - Bot accounts: Settings > Bots & data now has Webhooks and Bots as separate pages. A bot is a member account a program signs in to with a token, so it can do anything a member can, wherever its roles let it; webhooks are unchanged. Making one needs the new Bot Manager permission. A bot gets the roles and channels a new member gets, and its page has its token (shown once, with Make new token), name, picture, Enable/Disable, a list of Bot Creators who may look after it without any other permission (only the admin and Bot Managers change that list), its channels (added and removed by the Manage members rules) and, for people who can manage roles, Manage this bot's roles. A bot that has never posted can be deleted by a Bot Manager; after that only the admin can, and its messages go with it. Bot accounts carry a BOT tag, can post embeds, buttons and dropdowns, and get clicks straight over their own connection. See "Bot Accounts" in GUIDE.md.
> - Bots can post embeds, buttons and dropdowns, in the same JSON shapes Discord uses, so a Discord bot's payload works as it is. Embeds show a colored card with a title, text, fields, pictures and a footer. Buttons come in the primary, secondary, green, red and link styles. Dropdowns allow one pick or several. A click or a pick is checked and sent to the bot's callback URL, signed, and the bot answers with a private reply, a new message, or an edit that changes the message (a bot's edit can now replace its embeds and buttons). See "Embeds, Buttons and Dropdowns" in GUIDE.md.
> - Two new desktop layouts in Settings > Layout (thanks Amnibro, #5928). Focus puts the conversation that needs you in the middle, with menus in a dock along the bottom, and moves you to the next thing to answer when you send. Focus Classic shows one list at a time (Server, DMs, Activity, You) beside the chat. Both are off unless you pick them. In a call, the channel list also shows a red dot next to anyone sharing their screen; click it to watch.
> - Drag a soundboard sound onto another to put it where you want it (asked for by Raidenphantom). The order is yours alone and follows you to every device; the Soundboard panel, the pop-up and the pop-out all use it, and sounds you have not moved keep their place after the ones you have.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [Drop Portuguese strings for settings removed in #5976](https://github.com/ancsemi/Haven/commit/35c81d373f96ca6ef0a509f89123bbe1a75fadae) | ancsemi |
| 2026-12-04 | [Send bots only who deleted a message, drop a silent catch (#5976)](https://github.com/ancsemi/Haven/commit/d79c970480603aad5aae1ec160e5bee2fc15cb2c) | ancsemi |
| 2026-12-04 | [Keep DM counts and times out of another member's message stats (#5976)](https://github.com/ancsemi/Haven/commit/b311019a57d376b4c06ab8361c857b5a926f9c81) | ancsemi |
| 2026-12-04 | [List custom emojis first in the reaction picker (#5985)](https://github.com/ancsemi/Haven/commit/6a4f3fba8909ae9e73e7ee4aacd239037627dc84) | ancsemi |
| 2026-12-04 | [Upload emoji whole when the browser scrambles the crop (#5983)](https://github.com/ancsemi/Haven/commit/7fb655340aaf61458df878d8dc62dfd857cb1e73) | ancsemi |
| 2026-12-04 | [[feat] Logging + Bot Events + Log Channel + Audit log QoL (#5976)](https://github.com/ancsemi/Haven/commit/8a1f30d5ad68a65eeff60f6138a4776ac9e6c750) | Bo0sted |
| 2026-12-04 | [Use one voice link warning, with an admin button to the TURN setting …](https://github.com/ancsemi/Haven/commit/575a48db0c04c509eb803e86149bb47c3612c02e) | ancsemi |
| 2026-12-04 | [Tell both ends when a voice or screen share link to someone fails (#5…](https://github.com/ancsemi/Haven/commit/7c00c3afa1efdbe33627fbb51823c486f87aaed6) | Amnibro |
| 2026-12-04 | [Keep a refused message and show why above the box (#5978)](https://github.com/ancsemi/Haven/commit/8a68d1a088a3d433a7708f266ab11a477e678363) | Amnibro |
| 2026-12-04 | [Right-click menu on thread, forum topic and DM popout messages (#5975…](https://github.com/ancsemi/Haven/commit/5edc7e3c73b560ffe53be0fb3ee46ff03f42bf4f) | Amnibro |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
