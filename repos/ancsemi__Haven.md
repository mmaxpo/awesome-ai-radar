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
| 🐞 **Open issues + PRs** | [17](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 82% · HTML 9% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.32.0](https://github.com/ancsemi/Haven/releases/tag/v4.32.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.6 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.33.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.1) — Haven 4.33.0-beta.1 _(pre-release)_
<sub>2026-12-09 · 3d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0:
> **Added**
> - Settings pages list their sections in the menu. Picking a page such as Safety or People & roles opens a short list under it (Moderation, Security, Auto-Mod, Mod Mode); clicking one jumps to it, and the list marks the section you are reading. On a phone the list is a second row under the pages.
> - Settings > Debug has a "Software drawing on Linux" switch for Haven Desktop on Linux (#5721): it draws the window without the graphics card while staying on native Wayland, to try if the window flickers and you would rather not use X11 mode. Off by default, uses more processor, and needs the next Haven Desktop version.
> - Profile cards show a collapsed "Previously Known As" section with a member's last five display names, so someone who renames stays recognizable. A name a moderator replaced is not listed, and neither is one that matches the blocked names list (thanks Amnibro, #5974).
> …

### [v4.32.0](https://github.com/ancsemi/Haven/releases/tag/v4.32.0) — Haven 4.32.0
<sub>2026-12-09 · 3d ago</sub>

> **Added**
> - Custom emojis uploaded from a browser with fingerprinting protection (LibreWolf, Mullvad, Firefox with resistFingerprinting) no longer come out as colored noise. The browser scrambles the cropped picture, so Haven now notices and uploads the picture whole instead (#5983).
> - The reaction picker and the quick reaction editor list the server's custom emojis at the top instead of at the very bottom (#5985, thanks Amnibro for the editor).
> - Voice says when it cannot reach someone. When a voice or screen share connection to a person in the call cannot be made (the usual cause: a server shared through a tunnel with no TURN server), both of you get a notice naming the other, a warning mark sits next to their name, and Details explains what failed and what to do. An admin gets a button straight to the TURN setting (#5973, thanks Amnibro).
> - The right-click menu works on messages in threads, forum topics and the pop-out DM window (#5975, thanks Amnibro).
> - A message the server refuses stays in the box, with the reason shown above it, instead of vanishing (thanks Amnibro).
> …

### [v4.32.0-beta.3](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.3) — Haven 4.32.0-beta.3 _(pre-release)_
<sub>2026-12-05 · 7d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0-beta.2:
> **Added**
> - Custom emojis uploaded from a browser with fingerprinting protection (LibreWolf, Mullvad, Firefox with resistFingerprinting) no longer come out as colored noise. The browser scrambles the cropped picture, so Haven now notices and uploads the picture whole instead (#5983).
> - The reaction picker and the quick reaction editor list the server's custom emojis at the top instead of at the very bottom (#5985, thanks Amnibro for the editor).
> - Voice says when it cannot reach someone. When a voice or screen share connection to a person in the call cannot be made (the usual cause: a server shared through a tunnel with no TURN server), both of you get a notice naming the other, a warning mark sits next to their name, and Details explains what failed and what to do. An admin gets a button straight to the TURN setting (#5973, thanks Amnibro).
> …

### [v4.31.1](https://github.com/ancsemi/Haven/releases/tag/v4.31.1) — Haven 4.31.1
<sub>2026-12-01 · 11d ago</sub>

> A security update. Updating is recommended for every server.
> **Fixed**
> - Security: updated two libraries Haven is built on after advisories published on 2026-12-01. One of them (engine.io, the live connection layer) let a single bad request take a server down.
> Nothing else changes from 4.31.0.
> The Docker image is now on Docker Hub as well, as `ancsemi/haven`, with the same tags as the GitHub one.

### [v4.32.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.2) — Haven 4.32.0-beta.2 _(pre-release)_
<sub>2026-12-01 · 11d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0-beta.1:
> **Added**
> - The Docker image is on Docker Hub as well, as `ancsemi/haven`, with the same tags as the GitHub one (`latest`, `beta` and each version). NAS apps that only search and update from Docker Hub, such as Synology Container Manager, can now find Haven and update it in place (asked for by Desmond).
> - Brazilian Portuguese: the voice and video settings and disappearing messages are translated (thanks jepharaujo, #5971, #5972).
> **Fixed**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-12 | [Reset notification preferences before each database test (#6003)](https://github.com/ancsemi/Haven/commit/06f5882c3aa0d0c7186d8a5a4f53459bbb09f097) | Slyke |
| 2026-12-12 | [Extract role, moderation, channel and group DM socket handlers (#6002)](https://github.com/ancsemi/Haven/commit/ee5b94fa79195ec5e3815d2e7e950855c0826b1d) | Slyke |
| 2026-12-12 | [Changelog: channel tree, #6006, #6007](https://github.com/ancsemi/Haven/commit/cd7e7289034350033b658836b05a5955aa1a4b4e) | ancsemi |
| 2026-12-12 | [Draw the channel tree the same in every theme](https://github.com/ancsemi/Haven/commit/e8b7f0d26c67341e3fb071b29829f63a593326d3) | ancsemi |
| 2026-12-12 | [One card per video or post in a message (#6007)](https://github.com/ancsemi/Haven/commit/559efad585a2eab12427fbcfc4331f4d8e31a91e) | ancsemi |
| 2026-12-12 | [Keep pictures whole where the browser scrambles canvas reads (#6006)](https://github.com/ancsemi/Haven/commit/080b036a17270d440900556c7a1122650374736f) | ancsemi |
| 2026-12-12 | [Add forum votes, picture votes and topic mutes to the PostgreSQL prev…](https://github.com/ancsemi/Haven/commit/071d3b83033d6203e02c47e0c100afa78792b386) | envention-steve |
| 2026-12-12 | [Start each backend pass of bootstrapAsync from the same channel prefs…](https://github.com/ancsemi/Haven/commit/1745e08e6d34a91232ecbbbd124845b66d5f0b5a) | envention-steve |
| 2026-12-10 | [Add the Manage channels window and shorten the channel menu](https://github.com/ancsemi/Haven/commit/5b65c4aec500771ba02eeef30215b5cb693ac1e3) | ancsemi |
| 2026-12-10 | [Save many channel moves, tags and orders at once, all or nothing](https://github.com/ancsemi/Haven/commit/a8fcd5c5e4bfbfa33da48d50ab11eb42d85149a5) | ancsemi |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
