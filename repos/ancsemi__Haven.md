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
| 🍴 **Forks** | 135 |
| 🐞 **Open issues + PRs** | [17](https://github.com/ancsemi/Haven/issues) |
| 💻 **Languages** | JavaScript 82% · HTML 9% · CSS 8% |
| 📜 **License** | AGPL-3.0 |
| 🏷 **Topics** | `chat` `discord` `discord-alternative` `messaging` `privacy` `self-hosted` `selfhosted` `voice-chat` `docker` `homelab` `e2ee` `electron` `end-to-end-encryption` `group-chat` `screen-sharing` `self-hosting` `teamspeak` `video-chat` `webrtc` `discord-clone` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2026-02-11 |
| 📦 **Latest release** | [v4.32.0](https://github.com/ancsemi/Haven/releases/tag/v4.32.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 25.4 MB |
| 🌐 **Website** | https://haven-app.com |

## 📦 Recent releases

### [v4.33.0-beta.1](https://github.com/ancsemi/Haven/releases/tag/v4.33.0-beta.1) — Haven 4.33.0-beta.1 _(pre-release)_
<sub>2026-12-09 · 5d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0:
> **Added**
> - Settings pages list their sections in the menu. Picking a page such as Safety or People & roles opens a short list under it (Moderation, Security, Auto-Mod, Mod Mode); clicking one jumps to it, and the list marks the section you are reading. On a phone the list is a second row under the pages.
> - Settings > Debug has a "Software drawing on Linux" switch for Haven Desktop on Linux (#5721): it draws the window without the graphics card while staying on native Wayland, to try if the window flickers and you would rather not use X11 mode. Off by default, uses more processor, and needs the next Haven Desktop version.
> - Profile cards show a collapsed "Previously Known As" section with a member's last five display names, so someone who renames stays recognizable. A name a moderator replaced is not listed, and neither is one that matches the blocked names list (thanks Amnibro, #5974).
> …

### [v4.32.0](https://github.com/ancsemi/Haven/releases/tag/v4.32.0) — Haven 4.32.0
<sub>2026-12-09 · 5d ago</sub>

> **Added**
> - Custom emojis uploaded from a browser with fingerprinting protection (LibreWolf, Mullvad, Firefox with resistFingerprinting) no longer come out as colored noise. The browser scrambles the cropped picture, so Haven now notices and uploads the picture whole instead (#5983).
> - The reaction picker and the quick reaction editor list the server's custom emojis at the top instead of at the very bottom (#5985, thanks Amnibro for the editor).
> - Voice says when it cannot reach someone. When a voice or screen share connection to a person in the call cannot be made (the usual cause: a server shared through a tunnel with no TURN server), both of you get a notice naming the other, a warning mark sits next to their name, and Details explains what failed and what to do. An admin gets a button straight to the TURN setting (#5973, thanks Amnibro).
> - The right-click menu works on messages in threads, forum topics and the pop-out DM window (#5975, thanks Amnibro).
> - A message the server refuses stays in the box, with the reason shown above it, instead of vanishing (thanks Amnibro).
> …

### [v4.32.0-beta.3](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.3) — Haven 4.32.0-beta.3 _(pre-release)_
<sub>2026-12-05 · 9d ago</sub>

> This is an early access build. Servers get it only with Settings > Admin > "Early access updates" turned on, or the `:beta` Docker image.
> Changes since 4.32.0-beta.2:
> **Added**
> - Custom emojis uploaded from a browser with fingerprinting protection (LibreWolf, Mullvad, Firefox with resistFingerprinting) no longer come out as colored noise. The browser scrambles the cropped picture, so Haven now notices and uploads the picture whole instead (#5983).
> - The reaction picker and the quick reaction editor list the server's custom emojis at the top instead of at the very bottom (#5985, thanks Amnibro for the editor).
> - Voice says when it cannot reach someone. When a voice or screen share connection to a person in the call cannot be made (the usual cause: a server shared through a tunnel with no TURN server), both of you get a notice naming the other, a warning mark sits next to their name, and Details explains what failed and what to do. An admin gets a button straight to the TURN setting (#5973, thanks Amnibro).
> …

### [v4.31.1](https://github.com/ancsemi/Haven/releases/tag/v4.31.1) — Haven 4.31.1
<sub>2026-12-01 · 13d ago</sub>

> A security update. Updating is recommended for every server.
> **Fixed**
> - Security: updated two libraries Haven is built on after advisories published on 2026-12-01. One of them (engine.io, the live connection layer) let a single bad request take a server down.
> Nothing else changes from 4.31.0.
> The Docker image is now on Docker Hub as well, as `ancsemi/haven`, with the same tags as the GitHub one.

### [v4.32.0-beta.2](https://github.com/ancsemi/Haven/releases/tag/v4.32.0-beta.2) — Haven 4.32.0-beta.2 _(pre-release)_
<sub>2026-12-01 · 13d ago</sub>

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
| 2026-12-14 | [Tutorials page: channel tagging step uses Manage channels](https://github.com/ancsemi/Haven/commit/3d1e4f9bf3a99b1ca0d5da21d99c4b523ee71255) | ancsemi |
| 2026-12-14 | [Stop new messages dragging a scrolled-up chat; tighten the bottom zone](https://github.com/ancsemi/Haven/commit/6a849ecc9c08c16a026148cc850dfb30d1f51d4f) | ancsemi |
| 2026-12-14 | [Shorten long bare links in messages to 50 characters (#6008)](https://github.com/ancsemi/Haven/commit/bffbc4ecf82da5556b534e544f9c35b1d70ed1cf) | ancsemi |
| 2026-12-14 | [Run the PostgreSQL app tests without editing the startup guard (#6019)](https://github.com/ancsemi/Haven/commit/b5963f20f4afb90fdd2a8619b9358f5182003a5f) | envention-steve |
| 2026-12-14 | [Keep the installer's BOM and refresh tags after #6009](https://github.com/ancsemi/Haven/commit/313e716979b7141c09497c62fad6df5193b11bda) | ancsemi |
| 2026-12-14 | [Harden upload validation, ExifTool markers, rendering, installers, an…](https://github.com/ancsemi/Haven/commit/bd08669eac44c1fc82e5b56775b8f245f1b98cfd) | Amnibro |
| 2026-12-14 | [[feat] More bot component expansion + existing component bug fixes (#…](https://github.com/ancsemi/Haven/commit/f2edb910011c9c6f5f0eaea7005d5f2fd3332e4f) | Bo0sted |
| 2026-12-14 | [[QoL] Unread and mention badge change (#6013)](https://github.com/ancsemi/Haven/commit/e525ffe9129180ebc114eccfef1a910a435e7500) | Bo0sted |
| 2026-12-14 | [Support encrypted group DMs on PostgreSQL (#6005)](https://github.com/ancsemi/Haven/commit/395a5b31e9c432f63a496c36622cee8148c876c0) | Slyke |
| 2026-12-14 | [Support timeouts and ban review on PostgreSQL (#6012)](https://github.com/ancsemi/Haven/commit/d03a7b2e0ea6abd9d47651e021bc274cc4088bd0) | Slyke |

[See all commits ↗](https://github.com/ancsemi/Haven/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ancsemi/Haven.git
```
