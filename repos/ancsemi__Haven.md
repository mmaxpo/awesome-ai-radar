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
| 🐞 **Open issues + PRs** | [14](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 82% · HTML 9% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.31.1](https://github.com/ancsemi/Haven/releases/tag/v4.31.1) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 24.0 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.32.0-beta.3](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.3) — Haven 4.32.0-beta.3 _(pre-release)_
<sub>2026-12-05 · 3d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0-beta.2:
> **Added**
> - Custom emojis uploaded from a browser with fingerprinting protection (LibreWolf, Mullvad, Firefox with resistFingerprinting) no longer come out as colored noise. The browser scrambles the cropped picture, so Haven now notices and uploads the picture whole instead (#5983).
> - The reaction picker and the quick reaction editor list the server's custom emojis at the top instead of at the very bottom (#5985, thanks Amnibro for the editor).
> - Voice says when it cannot reach someone. When a voice or screen share connection to a person in the call cannot be made (the usual cause: a server shared through a tunnel with no TURN server), both of you get a notice naming the other, a warning mark sits next to their name, and Details explains what failed and what to do. An admin gets a button straight to the TURN setting (#5973, thanks Amnibro).
> …

### [v4.31.1](https://github.com/ancsemi/Haven/releases/tag/v4.31.1) — Haven 4.31.1
<sub>2026-12-01 · 7d ago</sub>

> A security update. Updating is recommended for every server.
> **Fixed**
> - Security: updated two libraries Haven is built on after advisories published on 2026-12-01. One of them (engine.io, the live connection layer) let a single bad request take a server down.
> Nothing else changes from 4.31.0.
> The Docker image is now on Docker Hub as well, as `ancsemi/haven`, with the same tags as the GitHub one.

### [v4.32.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.2) — Haven 4.32.0-beta.2 _(pre-release)_
<sub>2026-12-01 · 7d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0-beta.1:
> **Added**
> - The Docker image is on Docker Hub as well, as `ancsemi/haven`, with the same tags as the GitHub one (`latest`, `beta` and each version). NAS apps that only search and update from Docker Hub, such as Synology Container Manager, can now find Haven and update it in place (asked for by Desmond).
> - Brazilian Portuguese: the voice and video settings and disappearing messages are translated (thanks jepharaujo, #5971, #5972).
> **Fixed**
> …

### [v4.32.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.1) — Haven 4.32.0-beta.1 _(pre-release)_
<sub>2026-11-30 · 8d ago</sub>

> Early access build: new work that has not been through a stable release yet. Servers get it only with Settings > Admin > Early access updates turned on (Docker: the `:beta` image). Everything in stable 4.31.0 is included.
> **Added**
> - The welcome message can show the new member's picture, count the members, and open the member's profile. Tick Attach profile picture under Welcome Message and the picture they picked on the Register form appears above it; the message links that same upload instead of copying it, so it stays even if they change pictures later. `{total}` puts in how many members the server has with them, leaving out bots and guests. The greeted name opens their profile card, until the account is deleted.
> - An optional profile picture on the Register form. It takes a JPG, PNG, GIF or WebP up to the server's profile picture limit, which is shown under the field, and goes up as soon as the account is created. The Postgres preview does not offer it yet, since it cannot take uploads.
> - Focus Classic's rail can be arranged. The pencil under it (or a right-click on the rail) adds shortcuts for Games, Search, Pinned, Threads, Media, Members, Themes, Settings and Support, and removes or reorders icons; dragging an icon on the rail moves it too. Server always stays. Alt+1 to Alt+9 follow the new order, and the choice is saved in this browser.
> - Calendar channels (asked for by Raidenphantom). Tick Calendar when creating a channel, or turn it on in Channel Functions, and the channel shows a month of events instead of messages. Members who can post add events with a title, time or all-day dates, place, details and color; everyone can answer Going, Maybe or Can't go and see who else is coming. Events update live, show in each member's own time zone, and only their creator or someone with Delete Messages can change them. A read-only calendar keeps adding events to the people with the read-only override.
> …

### [v4.31.0](https://github.com/ancsemi/Haven/releases/tag/v4.31.0) — Haven 4.31.0
<sub>2026-11-30 · 8d ago</sub>

> **Added**
> - Bot accounts: Settings → Bots & data now has Webhooks and Bots as separate pages. A bot is a member account a program signs in to with a token, so it can do anything a member can, wherever its roles let it; webhooks are unchanged. Making one needs the new Bot Manager permission. A bot gets the roles and channels a new member gets, and its page has its token (shown once, with Make new token), name, picture, Enable/Disable, a list of Bot Creators who may look after it without any other permission (only the admin and Bot Managers change that list), its channels (added and removed by the Manage members rules) and, for people who can manage roles, Manage this bot's roles. A bot that has never posted can be deleted by a Bot Manager; after that only the admin can, and its messages go with it. Bot accounts carry a BOT tag, can post embeds, buttons and dropdowns, and get clicks straight over their own connection. See "Bot Accounts" in GUIDE.md.
> - Bots can post embeds, buttons and dropdowns, in the same JSON shapes Discord uses, so a Discord bot's payload works as it is. Embeds show a colored card with a title, text, fields, pictures and a footer. Buttons come in the primary, secondary, green, red and link styles. Dropdowns allow one pick or several. A click or a pick is checked and sent to the bot's callback URL, signed, and the bot answers with a private reply, a new message, or an edit that changes the message (a bot's edit can now replace its embeds and buttons). See "Embeds, Buttons and Dropdowns" in GUIDE.md.
> - Two new desktop layouts in Settings > Layout (thanks Amnibro, #5928). Focus puts the conversation that needs you in the middle, with menus in a dock along the bottom, and moves you to the next thing to answer when you send. Focus Classic shows one list at a time (Server, DMs, Activity, You) beside the chat. Both are off unless you pick them. In a call, the channel list also shows a red dot next to anyone sharing their screen; click it to watch.
> - Drag a soundboard sound onto another to put it where you want it (asked for by Raidenphantom). The order is yours alone and follows you to every device; the Soundboard panel, the pop-up and the pop-out all use it, and sounds you have not moved keep their place after the ones you have.
> - Small text: a line that starts with `-# ` shows small and muted, the way Discord does, so it also reads right in messages that come across Ferry (asked for by test1). The formatting menu has a Small text row.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [Fix bot DM upload test after the .enc scope rule (#5990)](https://github.com/ancsemi/Haven/commit/6712bc0e56d5abe5fc29b813d3815ddacc6aa5f3) | ancsemi |
| 2026-12-07 | [Encrypt everything bots send in DMs and group chats (#5990)](https://github.com/ancsemi/Haven/commit/9705b871b0ac9173ceb93f735d1529a7219a6d03) | Bo0sted |
| 2026-12-07 | [Give moving messages its own Move Messages permission (#5991)](https://github.com/ancsemi/Haven/commit/98e2afb9ee544ca8b3c37773827e302c3aef2be9) | Bo0sted |
| 2026-12-07 | [Read link preview text in the page's encoding, with quotes and entiti…](https://github.com/ancsemi/Haven/commit/1d9f9e51a323a513ded2a0e152ba9f4b46b79393) | ancsemi |
| 2026-12-07 | [i18n: translate channel access actions in the Brazilian Portuguese au…](https://github.com/ancsemi/Haven/commit/896835efe59d781a90dde8b147861ef17eda83d8) | jepharaujo |
| 2026-12-05 | [Open the @mention list only at a word start, and let Escape close it](https://github.com/ancsemi/Haven/commit/a9a8c0986a8edd6c38bd8b256e87ff6ee96527af) | ancsemi |
| 2026-12-05 | [Drag a sub-channel under a tag heading to move it to that tag](https://github.com/ancsemi/Haven/commit/cf1c9284eb95ddb527662ff203d422719c3fb475) | ancsemi |
| 2026-12-05 | [Tell online staff when a member is given a timeout](https://github.com/ancsemi/Haven/commit/099deb88e6051cca73ab7b6f329512639bc266b4) | ancsemi |
| 2026-12-05 | [Add six posted tutorial videos to the tutorials page](https://github.com/ancsemi/Haven/commit/b2d69b16c8e2fea325decd004ce3e0832063b631) | ancsemi |
| 2026-12-05 | [Update donor lists](https://github.com/ancsemi/Haven/commit/0b427d4da967753e14d17a1f525cad9c24b55e35) | ancsemi |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
