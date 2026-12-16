# penpot/penpot

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/penpot/penpot)

> Penpot: The open-source design platform for Product teams that need scalable collaboration.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🎨 Design & creative |
| **Project** | — |
| **Why it's worth a look** | Open-source design tool (Figma alternative) with MCP support |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 63.5k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [906](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 77% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 442.2 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 6d ago</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 21d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 22d ago</sub>

> **:bug: Bugs fixed**
> - Fix importing large `.penpot` files in Chrome [#13165](https://github.com/penpot/penpot/issues/13165) (PR: [#13183](https://github.com/penpot/penpot/pull/13183))

### [2.19.3](https://github.com/penpot/penpot/releases/tag/2.19.3)
<sub>2026-11-18 · 27d ago</sub>

> No changes for 2.19.3 according to CHANGES.md

### [2.19.2](https://github.com/penpot/penpot/releases/tag/2.19.2)
<sub>2026-11-16 · 29d ago</sub>

> **:bug: Bugs fixed**
> - Fix referential integrity error when copying component variants with nested components across libraries and teams [#10704](https://github.com/penpot/penpot/issues/10704) (PR: [#12928](https://github.com/penpot/penpot/pull/12928))
> - Fix migration 0033 inserting nil shape entries for dangling child references that blocked file opening [#12936](https://github.com/penpot/penpot/issues/12936) (PR: [#12979](https://github.com/penpot/penpot/pull/12979))
> - Fix switching a variant and adding a component instance taking over 10 seconds in files with many token-styled shapes [#13019](https://github.com/penpot/penpot/issues/13019) (PR: [#13021](https://github.com/penpot/penpot/pull/13021))
> - Fix autosave failing after uploading an SVG as a component in the assets panel, and on other mains named unlike their component [#12773](https://github.com/penpot/penpot/issues/12773) (PR: [#12794](https://github.com/penpot/penpot/pull/12794))
> - Fix `enable-oidc-registration` not working when password login is disabled [#12964](https://github.com/penpot/penpot/issues/12964) (PR: [#12974](https://github.com/penpot/penpot/pull/12974))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [:sparkles: Record the admin console branch an environment was built from](https://github.com/penpot/penpot/commit/3656818230092a298ed493b90f763e677d5deb49) | bameda |
| 2026-12-15 | [:sparkles: Let a preview environment be created already configured](https://github.com/penpot/penpot/commit/b5044848e0423eb3b9a013a6313c415bb7fea7d4) | bameda |
| 2026-12-15 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/a9bb4ddb659b995bc52d3bf0156835c4096d56db) | niwinz |
| 2026-12-15 | [:books: Update serena memories](https://github.com/penpot/penpot/commit/f10a796b18c18cbc70a504e454458b386db73b0d) | niwinz |
| 2026-12-15 | [:books: Clarify issue and PR description guidance](https://github.com/penpot/penpot/commit/ee8d7639a356a2459aaeffd6de8ffa654d2b24d4) | niwinz |
| 2026-12-15 | [:bug: Fix render-wasm crash on shapes without id (#13717)](https://github.com/penpot/penpot/commit/926ab0347299e951c549412035f0fdc5ae30f8ac) | elenatorro |
| 2026-12-15 | [:bug: Keep align and distribute from laying out the boards they move …](https://github.com/penpot/penpot/commit/f23134f8e374f0007af7b0650c2e57fbadca0a7d) | lukel97 |
| 2026-12-15 | [:recycle: Use the DS select in form selects (#13760)](https://github.com/penpot/penpot/commit/f2c7d96b9342694640fd4c1573320c38d18e8c5b) | EvaMarco |
| 2026-12-15 | [:bug: Keep the team owner modals below dropdown lists (#13759)](https://github.com/penpot/penpot/commit/f1ec38bc2a66f79cc9a47812e42c8cceaa95fb76) | EvaMarco |
| 2026-12-15 | [:bug: Keep svg-raw children in render-wasm exports and thumbnails (#1…](https://github.com/penpot/penpot/commit/ad91e783c8b32a4834a2df431f452793f2ff92c9) | elenatorro |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
