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
| 🍴 **Forks** | 158 |
| 🐞 **Open issues + PRs** | [4](https://github.com/swiftbar/SwiftBar/issues) |
| 💻 **Languages** | Swift 97% · Shell 1% · Just 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `productivity` `macos` `scripting` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2020-10-25 |
| 📦 **Latest release** | [v2.1.2-beta-6](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-6) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 4.6 MB |
| 🌐 **Website** | https://swiftbar.app |

## 📦 Recent releases

### [v2.1.2-beta-6](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-6) — 2.1.2 BETA 6 _(pre-release)_
<sub>2026-12-28 · today</sub>

> **SwiftBar 2.1.2 beta 6**
> This beta updates the updater framework and fixes crashes, plugin streaming, menu rendering, and Terminal actions.
> **Security**
> - Updated Sparkle from 2.4.1 to 2.10.1, addressing published updater vulnerabilities. #595
> **Fixes**
> - Protected plugin output against concurrent reads and writes, kept URL parameters tied to their refresh, and prevented older runs from replacing newer success with a stale error. Late output from stopped streams can no longer replace a restarted plugin's menu. #583 #585
> …

### [v2.1.2-beta-5](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-5) — 2.1.2 BETA 5 _(pre-release)_
<sub>2026-09-29 · 2mo ago</sub>

> **SwiftBar 2.1.2 beta 5**
> This beta replaces beta 4, whose binary was archived with an Xcode beta toolchain — the source of the image-size regression reported against it — and adds four fixes.
> **Fixed by rebuilding**
> * `image=`/`templateImage=` render at intrinsic size again without explicit `width`/`height`. Beta 4's artifact triggered a per-process downscale inside AppKit; the code was never at fault. [#572](https://github.com/swiftbar/SwiftBar/issues/572) [#513](https://github.com/swiftbar/SwiftBar/issues/513)
> * The Login Items entry now actually shows "SwiftBar" — the beta 4 artifact shipped without this stamp. [#553](https://github.com/swiftbar/SwiftBar/issues/553)
> **Fixes**
> …

### [v2.1.2-beta-4](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-4) — 2.1.2 BETA 4 _(pre-release)_
<sub>2026-09-27 · 3mo ago</sub>

> **SwiftBar 2.1.2 beta 4**
> This beta collects eleven fixes and one new plugin option since beta 3, focused on macOS 26/27 menu behavior and wake-from-sleep false alarms.
> **Fixes**
> * Custom `color=` is preserved through hover on macOS 26 — colored titles are left alone during menu tracking, which also resolves inline-image loss on hover. [#541](https://github.com/swiftbar/SwiftBar/issues/541) [#530](https://github.com/swiftbar/SwiftBar/issues/530) [#558](https://github.com/swiftbar/SwiftBar/pull/558)
> * Calendar and Reminders access works again for plugins on macOS 14+ — the EventKit full-access usage keys were missing. [#411](https://github.com/swiftbar/SwiftBar/issues/411) [#549](https://github.com/swiftbar/SwiftBar/pull/549)
> * The stale-update ⚠️ no longer fires after wake from sleep — sleep time is excluded from staleness checks. [#540](https://github.com/swiftbar/SwiftBar/issues/540) [#551](https://github.com/swiftbar/SwiftBar/issues/551) [#561](https://github.com/swiftbar/SwiftBar/pull/561)
> …

### [v2.1.2-beta-3](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-3) — 2.1.2 BETA 3 _(pre-release)_
<sub>2026-08-15 · 4mo ago</sub>

> **SwiftBar 2.1.2 beta 3**
> This beta adds two macOS 26 menu-rendering fixes since beta 2.
> **Fixes**
> * Preserved explicit SF Symbol palette, hierarchical, and multicolor rendering instead of applying template tint over configured colors. [#532](https://github.com/swiftbar/SwiftBar/issues/532) [#537](https://github.com/swiftbar/SwiftBar/pull/537)
> * Corrected multiline title alignment after inline Base64 images and redrew tracked menu colors without replacing attributed titles. [#533](https://github.com/swiftbar/SwiftBar/issues/533) [#538](https://github.com/swiftbar/SwiftBar/pull/538)
> Please test SF Symbols with `sfconfig`, multiline menu rows with Base64 images, and hover colors on macOS 26 before the stable release.
> …

### [v2.1.2-beta-2](https://github.com/swiftbar/SwiftBar/releases/tag/v2.1.2-beta-2) — 2.1.2 BETA 2 _(pre-release)_
<sub>2026-08-14 · 4mo ago</sub>

> **SwiftBar 2.1.2 beta 2**
> This beta adds three compatibility fixes since beta 1 and is intended for validation before the stable 2.1.2 release.
> **Fixes**
> * Restored legacy plugin data and cache directory compatibility after upgrading from SwiftBar 2.0.1, including safe recovery of data written by affected 2.1.x builds. [#522](https://github.com/swiftbar/SwiftBar/issues/522) [#524](https://github.com/swiftbar/SwiftBar/pull/524)
> * Restored `swiftbar://refreshplugin` lookup by complete plugin filename while preserving absolute plugin identities. [#527](https://github.com/swiftbar/SwiftBar/issues/527) [#528](https://github.com/swiftbar/SwiftBar/pull/528)
> * Fixed menu rows and inline Base64 images disappearing during hover on macOS 26. [#519](https://github.com/swiftbar/SwiftBar/issues/519) [#529](https://github.com/swiftbar/SwiftBar/pull/529)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [fix(menu): don't show a stale menu when a plugin hides itself on open…](https://github.com/swiftbar/SwiftBar/commit/b7876ab277820a3ed4ecc82fe9b6a55a3817abed) | melonamin |
| 2026-12-28 | [fix(menu): adapt fold headers to native menu row height (#609)](https://github.com/swiftbar/SwiftBar/commit/6bfce6c91d015049879ccb28519931bc0757af1c) | mooons |
| 2026-12-28 | [feat(l10n): localize plugin details, About, and shell labels (#622)](https://github.com/swiftbar/SwiftBar/commit/28c573a0a45923855d0d3d30ffb8aa63d85fcc56) | melonamin |
| 2026-12-28 | [fix(menu): open refresh-on-open menus with one click when another is …](https://github.com/swiftbar/SwiftBar/commit/89b883fe69b31e7c0bb2d43cc17b06d4cf3c3c94) | melonamin |
| 2026-12-28 | [feat(plugin): create menu bar items in name order (#610)](https://github.com/swiftbar/SwiftBar/commit/a4ad9ee5f590cb8daac49e63912cfb5dab5dcb7a) | arifd |
| 2026-12-28 | [fix(webview): don't flash white when a web popover opens (#614)](https://github.com/swiftbar/SwiftBar/commit/6ce3a2300ec8840ca3eaf15940ac15f3338d1e57) | denis-osochenko |
| 2026-12-28 | [feat(l10n): add Turkish localization (#617)](https://github.com/swiftbar/SwiftBar/commit/232508c3685c9ba49e599121de825e45edf374f8) | tarikkemalyanik |
| 2026-12-28 | [fix(release): save smoke captures to a visible filename (#620)](https://github.com/swiftbar/SwiftBar/commit/98f4c21ab06a037f8fac8bda422db4f71446ee2d) | melonamin |
| 2026-12-28 | [chore(release): prepare 2.1.2 beta 6 build 628 (#619)](https://github.com/swiftbar/SwiftBar/commit/02be5889031ba1feee33022fe0d8424aa8465b9f) | melonamin |
| 2026-12-28 | [fix(plugin): parse unquoted xbar variable defaults (#618)](https://github.com/swiftbar/SwiftBar/commit/22ddd765d1ec6d3c08392d73be51c0a81b474f4a) | Sion-cmd |

[See all commits ↗](https://github.com/swiftbar/SwiftBar/commits)

## ⬇️ Get it

```bash
git clone https://github.com/swiftbar/SwiftBar.git
```
