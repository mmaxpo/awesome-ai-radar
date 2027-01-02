# swiftbar/SwiftBar

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/swiftbar/SwiftBar)

> Powerful macOS menu bar customization tool

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Put any script's output in the Mac menu bar |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 4.9k |
| 🍴 **Forks** | 162 |
| 🐞 **Open issues + PRs** | [4](https://github.com/swiftbar/SwiftBar/issues) |
| 💻 **Languages** | Swift 98% · Shell 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `productivity` `macos` `scripting` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2020-10-25 |
| 📦 **Latest release** | [v2.1.2-beta-9](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-9) — 2027-01-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 5.0 MB |
| 🌐 **Website** | https://swiftbar.app |

## 📦 Recent releases

### [v2.1.2-beta-9](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-9) — 2.1.2 BETA 9 _(pre-release)_
<sub>2027-01-01 · today</sub>

> **SwiftBar 2.1.2 beta 9**
> This small beta makes commands from `swiftbar://` links safer and adds Japanese. Updating is recommended for everyone on an earlier beta.
> **Security**
> - Commands from `notify` and `setephemeralplugin` links that open in a terminal are now ignored if they contain control characters, including tabs and line breaks. This also applies to commands you allowed earlier. Links with `terminal=false` and commands of installed plugins work as before. #631
> **Localization**
> - Added Japanese. #626
> …

### [v2.1.2-beta-8](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-8) — 2.1.2 BETA 8 _(pre-release)_
<sub>2026-12-29 · 3d ago</sub>

> **SwiftBar 2.1.2 beta 8**
> This beta fixes many problems found in a full review of the code, in running plugins, menus, `swiftbar://` links, and plugin folders. Some behavior changes, so please read the first section before updating. All changes are in #629.
> **Behavior changes**
> - **Cron schedules now use your Mac's time zone.** They were calculated in UTC, so existing schedules can run at a different hour. Some valid dates were also calculated incorrectly.
> - **Eight-digit hex colors are now `#RRGGBBAA`**, as in CSS. They were read as `#AARRGGBB`.
> - **`swiftbar://` links ask before they do something risky:**
> …

### [v2.1.2-beta-7](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-7) — 2.1.2 BETA 7 _(pre-release)_
<sub>2026-12-28 · 4d ago</sub>

> **SwiftBar 2.1.2 beta 7**
> This beta fixes menu opening for plugins that refresh on open, and adds Turkish and more complete translations.
> **Fixes**
> - Menus of plugins with `refreshOnOpen` now open with one click when another menu is already open. Pressing, dragging to an item, and releasing works for these plugins too. #616 #621
> - A `refreshOnOpen` plugin that hides itself when opened no longer leaves its old menu on screen. #623 #624
> - Web popovers no longer flash white when they open in dark mode. #612 #614
> …

### [v2.1.2-beta-6](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-6) — 2.1.2 BETA 6 _(pre-release)_
<sub>2026-12-28 · 5d ago</sub>

> **SwiftBar 2.1.2 beta 6**
> This beta updates the updater framework and fixes crashes, plugin streaming, menu rendering, and Terminal actions.
> **Security**
> - Updated Sparkle from 2.4.1 to 2.10.1, addressing published updater vulnerabilities. #595
> **Fixes**
> - Protected plugin output against concurrent reads and writes, kept URL parameters tied to their refresh, and prevented older runs from replacing newer success with a stale error. Late output from stopped streams can no longer replace a restarted plugin's menu. #583 #585
> …

### [v2.1.2-beta-5](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-5) — 2.1.2 BETA 5 _(pre-release)_
<sub>2026-09-29 · 3mo ago</sub>

> **SwiftBar 2.1.2 beta 5**
> This beta replaces beta 4, whose binary was archived with an Xcode beta toolchain — the source of the image-size regression reported against it — and adds four fixes.
> **Fixed by rebuilding**
> * `image=`/`templateImage=` render at intrinsic size again without explicit `width`/`height`. Beta 4's artifact triggered a per-process downscale inside AppKit; the code was never at fault. [#572](https://github.com/swiftbar/SwiftBar/issues/572) [#513](https://github.com/swiftbar/SwiftBar/issues/513)
> * The Login Items entry now actually shows "SwiftBar" — the beta 4 artifact shipped without this stamp. [#553](https://github.com/swiftbar/SwiftBar/issues/553)
> **Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [chore(release): prepare 2.1.2 beta 9 build 631 (#632)](https://github.com/swiftbar/SwiftBar/commit/849cdf86a326cb10ef81f104af7bd2423c43c2b5) | melonamin |
| 2027-01-01 | [fix(links): ignore terminal commands with control characters (#631)](https://github.com/swiftbar/SwiftBar/commit/603a16fc915cd634854d5c4d6e884f9f2e809cfa) | melonamin |
| 2026-12-31 | [Add Japanese localization (#626)](https://github.com/swiftbar/SwiftBar/commit/d32758c136e652fecb594198a09597d3cb00709d) | kazuyahongo |
| 2026-12-29 | [chore(release): prepare 2.1.2 beta 8 build 630 (#630)](https://github.com/swiftbar/SwiftBar/commit/cf1bb5a90934893e64634d4b3f7ee8b662c33c14) | melonamin |
| 2026-12-29 | [fix: plugin execution, menu, link and folder loading fixes from a ful…](https://github.com/swiftbar/SwiftBar/commit/82fe3b0a4e673c061086de98b48d3179d2e9f34f) | melonamin |
| 2026-12-28 | [chore(release): prepare 2.1.2 beta 7 build 629 (#625)](https://github.com/swiftbar/SwiftBar/commit/98739881e5aba652cf1f7b40b94d8f0d605a21ca) | melonamin |
| 2026-12-28 | [fix(menu): don't show a stale menu when a plugin hides itself on open…](https://github.com/swiftbar/SwiftBar/commit/b7876ab277820a3ed4ecc82fe9b6a55a3817abed) | melonamin |
| 2026-12-28 | [fix(menu): adapt fold headers to native menu row height (#609)](https://github.com/swiftbar/SwiftBar/commit/6bfce6c91d015049879ccb28519931bc0757af1c) | mooons |
| 2026-12-28 | [feat(l10n): localize plugin details, About, and shell labels (#622)](https://github.com/swiftbar/SwiftBar/commit/28c573a0a45923855d0d3d30ffb8aa63d85fcc56) | melonamin |
| 2026-12-28 | [fix(menu): open refresh-on-open menus with one click when another is …](https://github.com/swiftbar/SwiftBar/commit/89b883fe69b31e7c0bb2d43cc17b06d4cf3c3c94) | melonamin |

[See all commits ↗](https://github.com/swiftbar/SwiftBar/commits)

## ⬇️ Get it

```bash
git clone https://github.com/swiftbar/SwiftBar.git
```
