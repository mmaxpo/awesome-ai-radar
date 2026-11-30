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
| ⭐ **Stars** | 5.4k |
| 🍴 **Forks** | 574 |
| 🐞 **Open issues + PRs** | [340](https://github.com/crmne/zapfast/issues) |
| 💻 **Languages** | Rust 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `chat` `desktop-app` `egui` `linux` `macos` `messaging` `rust` `whatsapp` `whatsapp-client` `windows` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2026-08-29 |
| 📦 **Latest release** | [v0.21.3](https://github.com/crmne/zapfast/releases/tag/v0.21.3) — 2026-11-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 64.6 MB |
| 🌐 **Website** | https://zapfast.rocks/ |

## 📦 Recent releases

### [v0.21.3](https://github.com/crmne/zapfast/releases/tag/v0.21.3) — ZapFast v0.21.3
<sub>2026-11-17 · 13d ago</sub>

> ZapFast 0.21.3 is a batch of fixes: messages that stayed on "Waiting for this message", the window flickering on Windows, a first sync that wrote gigabytes to disk, the macOS accent picker typing two letters, the newest emoji, and calls that dropped when Accept was clicked twice.
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-0.21.3-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-0.21.3-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-v0.21.3-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast_0.21.3_amd64.deb) · [Fedora/openSUSE](https://github.com/crmne/zapfast/releases/download/v0.21.3/zapfast-0.21.3-1.x86_64.rpm)
> On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin`. On Fedora, `sudo dnf copr enable paolino/zapfast` and then `sudo dnf install zapfast`, which keeps ZapFast updated with the rest of your system.
> **Fixed**
> - **Messages no longer stay on "Waiting for this message".** Messages from some contacts' linked devices could never be read, on ZapFast or on the phone, since 0.21.2. ZapFast now uses whatsapp-rust's fixes for checking those devices' identities, and asks again instead of giving up. By @crmne; thanks @XylotoGhost, who reported it. (#1052)
> - **The window no longer flickers on Windows with NVIDIA graphics.** A frame of plain background colour flashed now and then, while typing or not. Fixed upstream in egui by @sknowledge1, who found the cause, and carried in ZapFast until egui releases it; thanks @neorai for the report and @arachnoise, @Mesazane and @sknowledge1 for narrowing it down. (#945)
> …

### [v0.21.2](https://github.com/crmne/zapfast/releases/tag/v0.21.2) — ZapFast v0.21.2
<sub>2026-11-14 · 15d ago</sub>

> ZapFast 0.21.2 lists the groups you share with someone, speaks Dutch, finds people by the start of any word in their name, and gives the macOS traffic lights room of their own when the chat list is hidden.
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-0.21.2-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-0.21.2-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-v0.21.2-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast_0.21.2_amd64.deb) · [Fedora](https://github.com/crmne/zapfast/releases/download/v0.21.2/zapfast-0.21.2-1.x86_64.rpm)
> On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin`. On Fedora, `sudo dnf copr enable paolino/zapfast` and then `sudo dnf install zapfast`, which keeps ZapFast updated with the rest of your system.
> **New**
> - **A person's details list the groups you share with them.** Under the media in their info panel, each group you are both in, by name; click one to open it. Locked groups stay in the locked folder. By @Goodly58. (#786)
> - **ZapFast speaks Dutch.** The whole interface, following your system's language. By @TheDutchSmoke. (#770)
> …

### [v0.21.1](https://github.com/crmne/zapfast/releases/tag/v0.21.1) — ZapFast v0.21.1
<sub>2026-11-03 · 26d ago</sub>

> ZapFast 0.21.1 fixes the disappearing messages menu, which 0.21.0 added but never opened, lines up the info panel's header with the chat beside it, and plays videos that some encoders lay out differently.
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-0.21.1-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-0.21.1-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-v0.21.1-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast_0.21.1_amd64.deb) · [Fedora](https://github.com/crmne/zapfast/releases/download/v0.21.1/zapfast-0.21.1-1.x86_64.rpm)
> On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin`.
> **Fixed**
> - **The disappearing messages timer opens its choices.** In 0.21.0 the timer in a chat's info panel showed the current setting, but a click or Enter on it did nothing. By @crmne. (#531)
> - **The info panel's header lines up with the chat header beside it.** Its edge sat a few points lower, and on the Messages theme, where the chat header has no edge, it drew a line of its own. By @crmne; thanks @ArthurWillers, who reported it. (#639)
> …

### [v0.21.0](https://github.com/crmne/zapfast/releases/tag/v0.21.0) — ZapFast v0.21.0
<sub>2026-11-01 · 28d ago</sub>

> ZapFast 0.21.0 adds chat export, link previews on the messages you send, contact blocking, disappearing-message controls, progress and cancel for attachments, and full-size review before sending. Screen readers and the keyboard can move through messages, voice messages you have not heard are marked, downloads sort into folders, and the Linux packages install on Debian 12 again. It also fixes a crash when sound plays on some Linux systems, a link that stayed down until a restart, an update that could stop ZapFast from starting, videos that never arrived, edits and stars that went missing, and stickers that stayed blank.
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-v0.21.0-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-v0.21.0-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-v0.21.0-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-v0.21.0-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-v0.21.0-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-0.21.0-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-0.21.0-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-v0.21.0-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast_0.21.0_amd64.deb) · [Fedora](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-0.21.0-1.x86_64.rpm)
> On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin`.
> ![A chat with a link preview card above the message field and on a sent message](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-0.21.0-link-preview.png)
> ![A staged picture shown large in the chat pane, with a caption field and a strip of tiles](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-0.21.0-review-attachments.png)
> ![The Export chat dialog with an option to include attachments](https://github.com/crmne/zapfast/releases/download/v0.21.0/zapfast-0.21.0-export-chat.png)
> …

### [v0.20.1](https://github.com/crmne/zapfast/releases/tag/v0.20.1) — ZapFast v0.20.1
<sub>2026-10-24 · 1mo ago</sub>

> ZapFast 0.20.1 fixes custom themes with see-through colours on Linux, which 0.20.0 broke, and brings the first round of contributions since: send a photo as view once, group status mentions no longer show as unsupported messages, HD copies of photos stay out of the chat, and about 140 more of the interface's words can be translated.
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.20.1/zapfast-v0.20.1-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.20.1/zapfast-v0.20.1-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.20.1/zapfast-v0.20.1-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.20.1/zapfast-v0.20.1-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.20.1/zapfast-v0.20.1-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.20.1/zapfast-0.20.1-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.20.1/zapfast-0.20.1-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.20.1/zapfast-v0.20.1-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.20.1/zapfast_0.20.1_amd64.deb) · [Fedora](https://github.com/crmne/zapfast/releases/download/v0.20.1/zapfast-0.20.1-1.x86_64.rpm)
> On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin`.
> **New**
> - **Send a photo as view once.** By @ArthurWillers. (#597)
> - **ZapFast leaves notifications to your phone while your displays are off,** so they don't wait unseen on a sleeping computer. By @victorblino. (#596)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [Adapt clicked phone numbers to the account's region (#1259)](https://github.com/crmne/zapfast/commit/a942cb0d54c33c327f3b971b7ae24d81c7f3462e) | dgc77 |
| 2026-11-30 | [Keep Bengali and Arabic carets on their characters](https://github.com/crmne/zapfast/commit/5e689b19f465ffc700769e9b739d288df158d6c3) | crmne |
| 2026-11-30 | [Update wimpysworld/nothing-but-nix action to v12 (#1250)](https://github.com/crmne/zapfast/commit/e901d1da950318cf4b1615ef931fa0fa9cc06808) | renovate[bot] |
| 2026-11-30 | [Add Sundanese interface translation (#1251)](https://github.com/crmne/zapfast/commit/203514c4c1cb26f736989bef5ed21b52c481bdcb) | takeshi05 |
| 2026-11-30 | [Stage a held Ctrl+V's file once, not once per key repeat (#1248)](https://github.com/crmne/zapfast/commit/be3ac23666c061d07c6a0c99e631333083803827) | gsmatheus |
| 2026-11-30 | [Give the Nix build's tests CA certificates](https://github.com/crmne/zapfast/commit/3f16d3f471142a9616b2dbf88f550ff6632674d4) | crmne |
| 2026-11-30 | [Move to egui 0.37 and fastframe 0.18](https://github.com/crmne/zapfast/commit/4343a7f11e0ab6d952a98a019d6f1e5eb8bd89ea) | crmne |
| 2026-11-29 | [Give Polish dates their month's form (#1247)](https://github.com/crmne/zapfast/commit/9e556af4e0f3793394d8febea416c5d52af76ea5) | TypowyPiteR |
| 2026-11-29 | [Fetch a profile picture again when its cached file is gone (#1244)](https://github.com/crmne/zapfast/commit/299c4f5a1966b1d96bdbca111455ec078fd381df) | edsonboldrini |
| 2026-11-29 | [Read a port's colon, a shared address and a number's run once (#1246)](https://github.com/crmne/zapfast/commit/004f2d540e32fcb45e5def14bd700dbd99d40563) | TypowyPiteR |

[See all commits ↗](https://github.com/crmne/zapfast/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crmne/zapfast.git
```
