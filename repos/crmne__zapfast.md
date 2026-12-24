# crmne/zapfast

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/crmne/zapfast)

> ZapFast: a fast, native WhatsApp client in Rust and egui

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Native WhatsApp desktop client written in Rust |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 6.5k |
| 🍴 **Forks** | 735 |
| 🐞 **Open issues + PRs** | [384](https://github.com/crmne/zapfast/issues) |
| 💻 **Languages** | Rust 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `chat` `desktop-app` `egui` `linux` `macos` `messaging` `rust` `whatsapp` `whatsapp-client` `windows` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2026-08-29 |
| 📦 **Latest release** | [v0.22.2](https://github.com/crmne/zapfast/releases/tag/v0.22.2) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 69.1 MB |
| 🌐 **Website** | https://zapfast.rocks/ |

## 📦 Recent releases

### [v0.22.2](https://github.com/crmne/zapfast/releases/tag/v0.22.2) — ZapFast v0.22.2
<sub>2026-12-23 · today</sub>

> ZapFast 0.22.2 is mostly fixes: the other person's voice no longer crackles on calls, touchscreens can scroll a chat, large accounts stay smooth while you search, and Windows no longer needs the Visual C++ runtime installed. Meta AI's replies can be read on accounts linked long ago, YouTube links show a preview again, and pasting text you copied in ZapFast no longer freezes it on Wayland. You can now also choose your microphone, speaker and camera.
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-0.22.2-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-0.22.2-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast_0.22.2_amd64.deb) · [Fedora/openSUSE](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-0.22.2-1.x86_64.rpm)
> On Linux, `curl -fsSL https://zapfast.rocks/install | sh` adds ZapFast's signed package repository to apt, dnf, zypper or pacman and installs ZapFast, which then updates with the rest of your system. On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin` still works.
> **New**
> - **Choose your microphone, speaker and camera** in Settings > Audio and video, or during a call from the small arrow on the mute, camera and speaker buttons. A device you unplug falls back to the system's default. By @gsmatheus; thanks @brotasangre and @ThatOneCalculator, who asked for it. (#1214, #999)
>   ![The microphone, speaker and camera in Settings](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-0.22.2-devices.png)
> …

### [v0.22.1](https://github.com/crmne/zapfast/releases/tag/v0.22.1) — ZapFast v0.22.1
<sub>2026-12-13 · 10d ago</sub>

> ZapFast 0.22.1 makes large groups easy to browse: the info panel lists a group's members properly, with a Members page you can search. Video statuses now play in Updates, audio stickers play their sound, Arabic and Hebrew statuses read right to left, and Arabic marks are no longer cut off in the message and search fields. It also fixes a contact who seemed to keep typing after their message arrived, messages running off the right of the window on Windows, a "Your phone did not send older messages" warning nobody asked for, documents with long names that failed to download, and ZapFast freezing on a very long message with no spaces.
> ![A group's info panel with its members listed](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-group-info.png)
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast_0.22.1_amd64.deb) · [Fedora/openSUSE](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-1.x86_64.rpm)
> On Linux, `curl -fsSL https://zapfast.rocks/install | sh` adds ZapFast's signed package repository to apt, dnf, zypper or pacman and installs ZapFast, which then updates with the rest of your system. On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin` still works. The Fedora COPR is retired: if you installed ZapFast from it, this update moves you to the repository by itself, and later updates come from there.
> **New**
> - **See every member of a large group.** The group info panel lists the first ten members right in the panel, instead of in a small inner list that showed about two, and "View all" opens a Members page with everyone and a search by name or number. A long description shows six lines and "Read more", and groups in common show five and "View all". By @crmne; thanks @fedalc, who asked for it. (#1104)
> …

### [v0.22.0](https://github.com/crmne/zapfast/releases/tag/v0.22.0) — ZapFast v0.22.0
<sub>2026-12-09 · 14d ago</sub>

> ZapFast 0.22.0 adds status updates and communities, one list of the unread chats of every linked number, and taking photos with your computer's camera. On Linux, one command now adds a signed package repository, so ZapFast updates with the rest of your system. It also adds reacting from the reaction list, emoji search by keyword and four new translations, uses less memory and CPU with many pictures and long chats, and fixes sending to groups that failed with "bad-request", a crash sending large pictures on Linux ARM, profile pictures that never updated, a full core of CPU used while the internet is down, and messages that could run ZapFast out of memory.
> ![ZapFast 0.22.0 in the light theme](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-0.22.0-light.png)
> ![ZapFast 0.22.0 in the dark theme](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-0.22.0-dark.png)
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-v0.22.0-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-v0.22.0-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-v0.22.0-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-v0.22.0-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-v0.22.0-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-0.22.0-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-0.22.0-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-v0.22.0-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast_0.22.0_amd64.deb) · [Fedora/openSUSE](https://github.com/crmne/zapfast/releases/download/v0.22.0/zapfast-0.22.0-1.x86_64.rpm)
> On Linux, `curl -fsSL https://zapfast.rocks/install | sh` adds ZapFast's signed package repository to apt, dnf, zypper or pacman and installs ZapFast, which then updates with the rest of your system. On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin` still works. On Fedora, `sudo dnf copr enable paolino/zapfast` and then `sudo dnf install zapfast`.
> **New**
> …

### [v0.21.3](https://github.com/crmne/zapfast/releases/tag/v0.21.3) — ZapFast v0.21.3
<sub>2026-11-17 · 1mo ago</sub>

> ZapFast 0.21.3 is a batch of fixes: messages that stayed on "Waiting for this message", the window flickering on Windows, a first sync that wrote gigabytes to disk, the macOS accent picker typing two letters, the newest emoji, and calls that dropped when Accept was clicked twice.
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-0.21.3-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-0.21.3-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast_0.21.3_amd64.deb) · [Fedora/openSUSE](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-0.21.3-1.x86_64.rpm)
> On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin`. On Fedora, `sudo dnf copr enable paolino/zapfast` and then `sudo dnf install zapfast`, which keeps ZapFast updated with the rest of your system.
> **Fixed**
> - **Messages no longer stay on "Waiting for this message".** Messages from some contacts' linked devices could never be read, on ZapFast or on the phone, since 0.21.2. ZapFast now uses whatsapp-rust's fixes for checking those devices' identities, and asks again instead of giving up. By @crmne; thanks @XylotoGhost, who reported it. (#1052)
> - **The window no longer flickers on Windows with NVIDIA graphics.** A frame of plain background colour flashed now and then, while typing or not. Fixed upstream in egui by @sknowledge1, who found the cause, and carried in ZapFast until egui releases it; thanks @neorai for the report and @arachnoise, @Mesazane and @sknowledge1 for narrowing it down. (#945)
> …

### [v0.21.2](https://github.com/crmne/zapfast/releases/tag/v0.21.2) — ZapFast v0.21.2
<sub>2026-11-14 · 1mo ago</sub>

> ZapFast 0.21.2 lists the groups you share with someone, speaks Dutch, finds people by the start of any word in their name, and gives the macOS traffic lights room of their own when the chat list is hidden.
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-0.21.2-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-0.21.2-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast_0.21.2_amd64.deb) · [Fedora](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-0.21.2-1.x86_64.rpm)
> On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin`. On Fedora, `sudo dnf copr enable paolino/zapfast` and then `sudo dnf install zapfast`, which keeps ZapFast updated with the rest of your system.
> **New**
> - **A person's details list the groups you share with them.** Under the media in their info panel, each group you are both in, by name; click one to open it. Locked groups stay in the locked folder. By @Goodly58. (#786)
> - **ZapFast speaks Dutch.** The whole interface, following your system's language. By @TheDutchSmoke. (#770)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [Release 0.22.2](https://github.com/crmne/zapfast/commit/a9992c0363156f2b07de5bf7ff0e125dd617f9b5) | crmne |
| 2026-12-23 | [Read the lock file by line in the eframe storage test](https://github.com/crmne/zapfast/commit/dabfdbd6be73b7aa8c9ecaf36a00f0e4dff44788) | crmne |
| 2026-12-23 | [Type the characters Ctrl+Alt makes on Windows](https://github.com/crmne/zapfast/commit/d2207e508cabd3187d3a340ac5afe1e4070da017) | crmne |
| 2026-12-23 | [Say in the log why a message could not be decrypted](https://github.com/crmne/zapfast/commit/2a0bc79af28ebcc02d374d0f815790576548be2c) | crmne |
| 2026-12-23 | [Keep an account that is not linked on the linking screen (#1426)](https://github.com/crmne/zapfast/commit/492f69b3c39f8bdb90aecf138b85c898eeb15b4f) | oktavsm |
| 2026-12-23 | [Recover the keys that decrypt Meta AI's replies (#1528)](https://github.com/crmne/zapfast/commit/9ea5dd85d74d9568db4d958c0e02ef70700c661d) | c101639 |
| 2026-12-23 | [Take back the phone-silence warning once the phone answers (#861)](https://github.com/crmne/zapfast/commit/b64f733e3153acf996405b025486321a484aad34) | taciturn2021 |
| 2026-12-23 | [Never send a visible receipt for a status or broadcast list the accou…](https://github.com/crmne/zapfast/commit/b42d2af171e1b8ccb3db868035e9a9375aa19802) | crmne |
| 2026-12-23 | [Clear a chat's unread count on the phone when read receipts are off (…](https://github.com/crmne/zapfast/commit/4dab7f9e98bd26a7109dac3db742ebbd6b08aa19) | dgc77 |
| 2026-12-23 | [Show a bot's profile name over its push name (#1335)](https://github.com/crmne/zapfast/commit/0e46b3efa6f05748be4afca9fe378d14f9cbe1f4) | Mynoush |

[See all commits ↗](https://github.com/crmne/zapfast/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crmne/zapfast.git
```
