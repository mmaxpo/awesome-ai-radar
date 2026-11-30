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
| 🍴 **Forks** | 130 |
| 🐞 **Open issues + PRs** | [14](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 81% · HTML 10% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.31.0](https://github.com/ancsemi/Haven/releases/tag/v4.31.0) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 23.4 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.32.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.1) — Haven 4.32.0-beta.1 _(pre-release)_
<sub>2026-11-30 · today</sub>

> Early access build: new work that has not been through a stable release yet. Servers get it only with Settings > Admin > Early access updates turned on (Docker: the `:beta` image). Everything in stable 4.31.0 is included.
> **Added**
> - The welcome message can show the new member's picture, count the members, and open the member's profile. Tick Attach profile picture under Welcome Message and the picture they picked on the Register form appears above it; the message links that same upload instead of copying it, so it stays even if they change pictures later. `{total}` puts in how many members the server has with them, leaving out bots and guests. The greeted name opens their profile card, until the account is deleted.
> - An optional profile picture on the Register form. It takes a JPG, PNG, GIF or WebP up to the server's profile picture limit, which is shown under the field, and goes up as soon as the account is created. The Postgres preview does not offer it yet, since it cannot take uploads.
> - Focus Classic's rail can be arranged. The pencil under it (or a right-click on the rail) adds shortcuts for Games, Search, Pinned, Threads, Media, Members, Themes, Settings and Support, and removes or reorders icons; dragging an icon on the rail moves it too. Server always stays. Alt+1 to Alt+9 follow the new order, and the choice is saved in this browser.
> - Calendar channels (asked for by Raidenphantom). Tick Calendar when creating a channel, or turn it on in Channel Functions, and the channel shows a month of events instead of messages. Members who can post add events with a title, time or all-day dates, place, details and color; everyone can answer Going, Maybe or Can't go and see who else is coming. Events update live, show in each member's own time zone, and only their creator or someone with Delete Messages can change them. A read-only calendar keeps adding events to the people with the read-only override.
> …

### [v4.31.0](https://github.com/ancsemi/Haven/releases/tag/v4.31.0) — Haven 4.31.0
<sub>2026-11-30 · today</sub>

> **Added**
> - Bot accounts: Settings → Bots & data now has Webhooks and Bots as separate pages. A bot is a member account a program signs in to with a token, so it can do anything a member can, wherever its roles let it; webhooks are unchanged. Making one needs the new Bot Manager permission. A bot gets the roles and channels a new member gets, and its page has its token (shown once, with Make new token), name, picture, Enable/Disable, a list of Bot Creators who may look after it without any other permission (only the admin and Bot Managers change that list), its channels (added and removed by the Manage members rules) and, for people who can manage roles, Manage this bot's roles. A bot that has never posted can be deleted by a Bot Manager; after that only the admin can, and its messages go with it. Bot accounts carry a BOT tag, can post embeds, buttons and dropdowns, and get clicks straight over their own connection. See "Bot Accounts" in GUIDE.md.
> - Bots can post embeds, buttons and dropdowns, in the same JSON shapes Discord uses, so a Discord bot's payload works as it is. Embeds show a colored card with a title, text, fields, pictures and a footer. Buttons come in the primary, secondary, green, red and link styles. Dropdowns allow one pick or several. A click or a pick is checked and sent to the bot's callback URL, signed, and the bot answers with a private reply, a new message, or an edit that changes the message (a bot's edit can now replace its embeds and buttons). See "Embeds, Buttons and Dropdowns" in GUIDE.md.
> - Two new desktop layouts in Settings > Layout (thanks Amnibro, #5928). Focus puts the conversation that needs you in the middle, with menus in a dock along the bottom, and moves you to the next thing to answer when you send. Focus Classic shows one list at a time (Server, DMs, Activity, You) beside the chat. Both are off unless you pick them. In a call, the channel list also shows a red dot next to anyone sharing their screen; click it to watch.
> - Drag a soundboard sound onto another to put it where you want it (asked for by Raidenphantom). The order is yours alone and follows you to every device; the Soundboard panel, the pop-up and the pop-out all use it, and sounds you have not moved keep their place after the ones you have.
> - Small text: a line that starts with `-# ` shows small and muted, the way Discord does, so it also reads right in messages that come across Ferry (asked for by test1). The formatting menu has a Small text row.
> …

### [v4.31.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.31.0-beta.1) — Haven 4.31.0-beta.1 _(pre-release)_
<sub>2026-11-23 · 6d ago</sub>

> This is an early access build: new work that has not been through a stable release yet. Servers get it only with Settings > Admin > Early access updates switched on (Docker: the `:beta` image). Everything in stable 4.30.0 is included.
> **Added**
> - Bot accounts: Settings > Bots & data now has Webhooks and Bots as separate pages. A bot is a member account a program signs in to with a token, so it can do anything a member can, wherever its roles let it; webhooks are unchanged. Making one needs the new Bot Manager permission. A bot gets the roles and channels a new member gets, and its page has its token (shown once, with Make new token), name, picture, Enable/Disable, a list of Bot Creators who may look after it without any other permission (only the admin and Bot Managers change that list), its channels (added and removed by the Manage members rules) and, for people who can manage roles, Manage this bot's roles. A bot that has never posted can be deleted by a Bot Manager; after that only the admin can, and its messages go with it. Bot accounts carry a BOT tag, can post embeds, buttons and dropdowns, and get clicks straight over their own connection. See "Bot Accounts" in GUIDE.md.
> - Bots can post embeds, buttons and dropdowns, in the same JSON shapes Discord uses, so a Discord bot's payload works as it is. Embeds show a colored card with a title, text, fields, pictures and a footer. Buttons come in the primary, secondary, green, red and link styles. Dropdowns allow one pick or several. A click or a pick is checked and sent to the bot's callback URL, signed, and the bot answers with a private reply, a new message, or an edit that changes the message (a bot's edit can now replace its embeds and buttons). See "Embeds, Buttons and Dropdowns" in GUIDE.md.
> - Two new desktop layouts in Settings > Layout (thanks Amnibro, #5928). Focus puts the conversation that needs you in the middle, with menus in a dock along the bottom, and moves you to the next thing to answer when you send. Focus Classic shows one list at a time (Server, DMs, Activity, You) beside the chat. Both are off unless you pick them. In a call, the channel list also shows a red dot next to anyone sharing their screen; click it to watch.
> - Drag a soundboard sound onto another to put it where you want it (asked for by Raidenphantom). The order is yours alone and follows you to every device; the Soundboard panel, the pop-up and the pop-out all use it, and sounds you have not moved keep their place after the ones you have.
> …

### [v4.30.0](https://github.com/ancsemi/Haven/releases/tag/v4.30.0) — Haven 4.30.0
<sub>2026-11-23 · 6d ago</sub>

> **Before you update**
> - Only if you opted into the PostgreSQL preview: a preview database made with 4.29 is refused by 4.30 at startup. Start the preview on a fresh database. Servers on the normal built-in database are not affected.
> **Added**
> - More profile customization (thanks Bo0sted, #5900): pick a banner color in Edit Profile or let it follow your avatar, upload and crop a banner picture (with its own size limit in Uploads & Limits), and give your profile card a two-color theme it fades between.
> - Call settings everywhere (thanks Roolk, #5903): Settings has a new Voice & video page with every call setting, usable without joining a call, plus Test microphone (with Hear myself) and Test camera. The fullscreen call popup shows the same full set of settings instead of three dropdowns.
> - The quick reaction row leads with your favorites, then the reactions you use most, then the usual defaults (thanks Amnibro, #5902). A row you customized still wins, and its editor has a Reset to automatic button.
> …

### [v4.30.0-beta.3](https://github.com/ancsemi/Haven/releases/tag/v4.30.0-beta.3) — Haven 4.30.0-beta.3 _(pre-release)_
<sub>2026-11-20 · 10d ago</sub>

> Early access release. Servers on the early access channel (Settings > Admin > "Early access updates") and the Docker `:beta` image get it; everyone else stays on 4.29.0 until the next stable.
> New since 4.30.0-beta.2:
> **Added**
> - More profile customization (thanks Bo0sted, #5900): pick a banner color in Edit Profile or let it follow your avatar, upload and crop a banner picture (with its own size limit in Uploads & Limits), and give your profile card a two-color theme it fades between.
> - Call settings everywhere (thanks Roolk, #5903): Settings has a new Voice & video page with every call setting, usable without joining a call, plus Test microphone (with Hear myself) and Test camera. The fullscreen call popup shows the same full set of settings instead of three dropdowns.
> - The quick reaction row leads with your favorites, then the reactions you use most, then the usual defaults (thanks Amnibro, #5902). A row you customized still wins, and its editor has a Reset to automatic button.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [Release 4.32.0-beta.1](https://github.com/ancsemi/Haven/commit/989998680a46dc26757b5efffc535f55218a6699) | ancsemi |
| 2026-11-30 | [Website and changelog for 4.31.0 and Desktop 1.9.1](https://github.com/ancsemi/Haven/commit/a17b7a651564bde1d0f342894490f871a81ba3e8) | ancsemi |
| 2026-11-30 | [Hide members by View Channel Members only when the admin turns it on …](https://github.com/ancsemi/Haven/commit/cb167a2c39d46a94ebbc3210eb64c817c95a67ab) | ancsemi |
| 2026-11-30 | [Say who is who in the Terms, and that they only change with an update](https://github.com/ancsemi/Haven/commit/7e270be5622296a49639322cc28e25fe6a042b2a) | ancsemi |
| 2026-11-30 | [Drop the catch-all around startup steps; keep the nameless server fix…](https://github.com/ancsemi/Haven/commit/1f88bb546743766a649324b693cdd2c2af4b1cfa) | ancsemi |
| 2026-11-30 | [Keep the 18+ confirmation as its own checkbox at sign-up (#5966)](https://github.com/ancsemi/Haven/commit/baf8108773091ff67587edd6ba018955b31405be) | ancsemi |
| 2026-11-30 | [Let new members pick a profile picture at sign up and show it on thei…](https://github.com/ancsemi/Haven/commit/2689932cacff412a818dc3dba531dceeb040b34a) | Bo0sted |
| 2026-11-30 | [Keep channels loading when a synced server has no name (#5963) (#5964)](https://github.com/ancsemi/Haven/commit/a4b12e33e17ee995aab3c61768c083b158b55afc) | Amnibro |
| 2026-11-30 | [Redraw link cards and video players after a message is edited (#5950)…](https://github.com/ancsemi/Haven/commit/eba1cfffb0ad093dfde5eb317276d16b6c3d1ec1) | Amnibro |
| 2026-11-30 | [i18n: translate the theme picker into Brazilian Portuguese (#5968)](https://github.com/ancsemi/Haven/commit/de6d15189eb9a0ae9defd3260d93f577e26edbca) | jepharaujo |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
