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
| 🍴 **Forks** | 743 |
| 🐞 **Open issues + PRs** | [264](https://github.com/crmne/zapfast/issues) |
| 💻 **Languages** | Rust 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `chat` `desktop-app` `egui` `linux` `macos` `messaging` `rust` `whatsapp` `whatsapp-client` `windows` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-08-29 |
| 📦 **Latest release** | [v0.22.2](https://github.com/crmne/zapfast/releases/tag/v0.22.2) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 70.2 MB |
| 🌐 **Website** | https://zapfast.rocks/ |

## 📦 Recent releases

### [v0.23.0-beta.1](https://github.com/crmne/zapfast/releases/tag/v0.23.0-beta.1) — ZapFast v0.23.0-beta.1 _(pre-release)_
<sub>2026-12-25 · today</sub>

> This is a beta of ZapFast 0.23.0, for trying the new version before everyone gets it. It passes the automated tests on Linux, Windows and macOS, but most of what is new has only been tried with sample data, not on a real account. If you want the version that is known to work, stay on [0.22.2](https://github.com/crmne/zapfast/releases/tag/v0.22.2).
> **Download the beta:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.23.0-beta.1/zapfast-v0.23.0-beta.1-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.23.0-beta.1/zapfast-v0.23.0-beta.1-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.23.0-beta.1/zapfast-v0.23.0-beta.1-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.23.0-beta.1/zapfast-v0.23.0-beta.1-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.23.0-beta.1/zapfast-v0.23.0-beta.1-aarch64-unknown-linux-gnu.tar.gz)
> It uses the same linked accounts and chat history as the ZapFast you have, so there is nothing to link again. It will offer 0.23.0 when that is out.
> **Please try**
> - **Sending a contact card** from the plus menu, and saving it on the phone that receives it. (#1325)
> - **Deleting a member's message for everyone** in a group you administer. (#995)
> …

### [v0.22.2](https://github.com/crmne/zapfast/releases/tag/v0.22.2) — ZapFast v0.22.2
<sub>2026-12-23 · yesterday</sub>

> ZapFast 0.22.2 is mostly fixes: the other person's voice no longer crackles on calls, touchscreens can scroll a chat, large accounts stay smooth while you search, and Windows no longer needs the Visual C++ runtime installed. Meta AI's replies can be read on accounts linked long ago, YouTube links show a preview again, and pasting text you copied in ZapFast no longer freezes it on Wayland. You can now also choose your microphone, speaker and camera.
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-0.22.2-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-0.22.2-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-v0.22.2-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast_0.22.2_amd64.deb) · [Fedora/openSUSE](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-0.22.2-1.x86_64.rpm)
> On Linux, `curl -fsSL https://zapfast.rocks/install | sh` adds ZapFast's signed package repository to apt, dnf, zypper or pacman and installs ZapFast, which then updates with the rest of your system. On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin` still works.
> **New**
> - **Choose your microphone, speaker and camera** in Settings > Audio and video, or during a call from the small arrow on the mute, camera and speaker buttons. A device you unplug falls back to the system's default. By @gsmatheus; thanks @brotasangre and @ThatOneCalculator, who asked for it. (#1214, #999)
>   ![The microphone, speaker and camera in Settings](https://github.com/crmne/zapfast/releases/download/v0.22.2/zapfast-0.22.2-devices.png)
> …

### [v0.22.1](https://github.com/crmne/zapfast/releases/tag/v0.22.1) — ZapFast v0.22.1
<sub>2026-12-13 · 11d ago</sub>

> ZapFast 0.22.1 makes large groups easy to browse: the info panel lists a group's members properly, with a Members page you can search. Video statuses now play in Updates, audio stickers play their sound, Arabic and Hebrew statuses read right to left, and Arabic marks are no longer cut off in the message and search fields. It also fixes a contact who seemed to keep typing after their message arrived, messages running off the right of the window on Windows, a "Your phone did not send older messages" warning nobody asked for, documents with long names that failed to download, and ZapFast freezing on a very long message with no spaces.
> ![A group's info panel with its members listed](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-group-info.png)
> **Download ZapFast:** [Mac](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-macos-universal.dmg) · [Windows](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-x86_64-pc-windows-msvc.msi) · [Windows ARM](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-aarch64-pc-windows-msvc.msi) · [Linux](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-x86_64-unknown-linux-gnu.tar.gz) · [Linux ARM](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-aarch64-unknown-linux-gnu.tar.gz) · [AppImage](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-x86_64.AppImage) · [AppImage ARM](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-aarch64.AppImage) · [Flatpak](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-v0.22.1-x86_64.flatpak) · [Debian/Ubuntu](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast_0.22.1_amd64.deb) · [Fedora/openSUSE](https://github.com/crmne/zapfast/releases/download/v0.22.1/zapfast-0.22.1-1.x86_64.rpm)
> On Linux, `curl -fsSL https://zapfast.rocks/install | sh` adds ZapFast's signed package repository to apt, dnf, zypper or pacman and installs ZapFast, which then updates with the rest of your system. On a Mac, `brew install --cask crmne/tap/zapfast`. On Arch, `yay -S zapfast-bin` still works. The Fedora COPR is retired: if you installed ZapFast from it, this update moves you to the repository by itself, and later updates come from there.
> **New**
> - **See every member of a large group.** The group info panel lists the first ten members right in the panel, instead of in a small inner list that showed about two, and "View all" opens a Members page with everyone and a search by name or number. A long description shows six lines and "Read more", and groups in common show five and "View all". By @crmne; thanks @fedalc, who asked for it. (#1104)
> …

### [v0.22.0](https://github.com/crmne/zapfast/releases/tag/v0.22.0) — ZapFast v0.22.0
<sub>2026-12-09 · 15d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [Release 0.23.0-beta.1](https://github.com/crmne/zapfast/commit/086fbe2bb7dd25c608de1d6a8ab6d3c87b4ac72b) | crmne |
| 2026-12-25 | [Save an edit while files are staged, instead of sending them (#1643)](https://github.com/crmne/zapfast/commit/22fbbd88c81ee51d451652e89347fbfa91140e8a) | OmarGonD |
| 2026-12-25 | [Mark a status watched on the phone as seen (#1617)](https://github.com/crmne/zapfast/commit/d7767c46112c1f41a9fb260e259e0302aedd95f2) | crmne |
| 2026-12-25 | [Attach a pasted picture or files on Shift+Insert (#1620)](https://github.com/crmne/zapfast/commit/aff72d97749b4b9131ba12bd38b0bd613b6e66e3) | 8bury |
| 2026-12-25 | [Ask for profile pictures a few at a time (#1634)](https://github.com/crmne/zapfast/commit/938f263e82e75f45457f7f2eef1cff9e574d1ebe) | Manav373 |
| 2026-12-25 | [Wait the right time between frames of a sped-up video (#1666)](https://github.com/crmne/zapfast/commit/f03708bdd85fe1d284b1ab68978df029a7b577bb) | stefanpenner |
| 2026-12-25 | [Clear an account's previous connection warning when it reports a new …](https://github.com/crmne/zapfast/commit/19143fd6872386ea1d1ae835c147ad23bab81f8f) | siddharthranka18 |
| 2026-12-25 | [Keep the message list's tests right just after midnight](https://github.com/crmne/zapfast/commit/88ff894b5d4cc8da21d65f1dc17ec18534ec1fac) | crmne |
| 2026-12-25 | [Keep the blinking cursor out of the typing dots test (#1625)](https://github.com/crmne/zapfast/commit/b72b08b6a8c973d7d6c16cb2b912f13c017d50bf) | skhahehe |
| 2026-12-25 | [Ask for poll votes from the message after the poll in the transcript …](https://github.com/crmne/zapfast/commit/42419f99202f3cac24131c506168529c44d45bfb) | crmne |

[See all commits ↗](https://github.com/crmne/zapfast/commits)

## ⬇️ Get it

```bash
git clone https://github.com/crmne/zapfast.git
```
