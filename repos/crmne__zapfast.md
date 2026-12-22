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
| ⭐ **Stars** | 6.4k |
| 🍴 **Forks** | 715 |
| 🐞 **Open issues + PRs** | [428](https://github.com/crmne/zapfast/issues) |
| 💻 **Languages** | Rust 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `chat` `desktop-app` `egui` `linux` `macos` `messaging` `rust` `whatsapp` `whatsapp-client` `windows` |
| 🕒 **Last activity** | 2026-12-21 (yesterday) |
| 📅 **Created** | 2026-08-29 |
| 📦 **Latest release** | [v0.22.1](https://github.com/crmne/zapfast/releases/tag/v0.22.1) — 2026-12-13 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 68.8 MB |
| 🌐 **Website** | https://zapfast.rocks/ |

## 📦 Recent releases

### [v0.22.1](https://github.com/crmne/zapfast/releases/tag/v0.22.1) — ZapFast v0.22.1
<sub>2026-12-13 · 8d ago</sub>

> ZapFast 0.22.1 makes large groups easy to browse: the info panel lists a group's members properly, with a Members page you can search. Video statuses now play in Updates, audio stickers play their sound, Arabic and Hebrew statuses read right to left, and Arabic marks are no longer cut off in the message and search fields. It also fixes a contact who seemed to keep typing after their message arrived, messages running off the right of the window on Windows, a "Your phone did not send older messages" warning nobody asked for, documents with long names that failed to download, and ZapFast freezing on a very long message with no spaces.
> ![A group's info panel with its members listed](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-group-info.png)
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast_0.22.1_amd64.deb) · [Fedora/openSUSE](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-1.x86_64.rpm)
> On Linux, `curl -fsSL https://zapfast.rocks/install | sh` adds ZapFast's signed package repository to apt, dnf, zypper or pacman and installs ZapFast, which then updates with the rest of your system. On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin` still works. The Fedora COPR is retired: if you installed ZapFast from it, this update moves you to the repository by itself, and later updates come from there.
> **New**
> - **See every member of a large group.** The group info panel lists the first ten members right in the panel, instead of in a small inner list that showed about two, and "View all" opens a Members page with everyone and a search by name or number. A long description shows six lines and "Read more", and groups in common show five and "View all". By @crmne; thanks @fedalc, who asked for it. (#1104)
> …

### [v0.22.0](https://github.com/crmne/zapfast/releases/tag/v0.22.0) — ZapFast v0.22.0
<sub>2026-12-09 · 12d ago</sub>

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

### [v0.21.1](https://github.com/crmne/zapfast/releases/tag/v0.21.1) — ZapFast v0.21.1
<sub>2026-11-03 · 1mo ago</sub>

> ZapFast 0.21.1 fixes the disappearing messages menu, which 0.21.0 added but never opened, lines up the info panel's header with the chat beside it, and plays videos that some encoders lay out differently.
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-0.21.1-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-0.21.1-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast_0.21.1_amd64.deb) · [Fedora](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-0.21.1-1.x86_64.rpm)
> On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin`.
> **Fixed**
> - **The disappearing messages timer opens its choices.** In 0.21.0 the timer in a chat's info panel showed the current setting, but a click or Enter on it did nothing. By @crmne. (#531)
> - **The info panel's header lines up with the chat header beside it.** Its edge sat a few points lower, and on the Messages theme, where the chat header has no edge, it drew a line of its own. By @crmne; thanks @ArthurWillers, who reported it. (#639)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [Publish prereleases to the beta channel of the package repositories](https://github.com/crmne/zapfast/commit/010403fc964893f66a0ee3c8b28aa3360d9701ef) | crmne |
| 2026-12-14 | [Pick audio and video devices in Settings and from the call's buttons …](https://github.com/crmne/zapfast/commit/1926cd8dfcf3c35707b6bdf7444ef3ffec6fb7a2) | gsmatheus |
| 2026-12-14 | [Name fastframe in About, with a link to it](https://github.com/crmne/zapfast/commit/37d31b52a0ec14e8d94290a90ad90ba967b0c443) | crmne |
| 2026-12-14 | [Update fastframe to v0.20.0 (#1458)](https://github.com/crmne/zapfast/commit/b50a6be85aca67688fa66223d49ec375213df0b7) | renovate[bot] |
| 2026-12-13 | [Show the current layout in the app screenshots](https://github.com/crmne/zapfast/commit/88786e7fb1038f4ac7b9286ac9850611cefb83ff) | crmne |
| 2026-12-13 | [Release 0.22.1](https://github.com/crmne/zapfast/commit/6a12a8543d52d88252761199080e1bad9fe5e793) | crmne |
| 2026-12-13 | [Move Fedora COPR users to pkgs.plenty.is with one last build](https://github.com/crmne/zapfast/commit/3add37b825794ae8d1beb2297b73332c94a3b9b2) | crmne |
| 2026-12-13 | [Press the Mac's keys in the long Arabic draft test](https://github.com/crmne/zapfast/commit/a5f06243170bfa2f9d38fc34f254a4e721817261) | crmne |
| 2026-12-13 | [Show a group's members in the info panel instead of a two-row strip](https://github.com/crmne/zapfast/commit/93c270dfa5967e4c1b61cb63681e26c7868b9aff) | crmne |
| 2026-12-12 | [Run the macOS title bar unbroken over the rail (#1415)](https://github.com/crmne/zapfast/commit/f1215447d7157a51f51c54b8e6cf989ca4d9df45) | zeroproj |

[See all commits ↗](https://github.com/crmne/zapfast/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crmne/zapfast.git
```
