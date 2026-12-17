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
| ⭐ **Stars** | 63.6k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [896](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 78% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 444.4 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 7d ago</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 23d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 24d ago</sub>

> **:bug: Bugs fixed**
> - Fix importing large `.penpot` files in Chrome [#13165](https://github.com/penpot/penpot/issues/13165) (PR: [#13183](https://github.com/penpot/penpot/pull/13183))

### [2.19.3](https://github.com/penpot/penpot/releases/tag/2.19.3)
<sub>2026-11-18 · 28d ago</sub>

> No changes for 2.19.3 according to CHANGES.md

### [2.19.2](https://github.com/penpot/penpot/releases/tag/2.19.2)
<sub>2026-11-16 · 1mo ago</sub>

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
| 2026-12-17 | [:recycle: Use DS tooltips in the palettes and the history entries (#1…](https://github.com/penpot/penpot/commit/8218824eb00833ded085ccfc25ccf98b8ed7c93f) | EvaMarco |
| 2026-12-17 | [:recycle: Use DS tooltips in the assets panel and libraries modal (#1…](https://github.com/penpot/penpot/commit/30d4cccb4301b0e49e3374b6a48be8e55cb93b21) | EvaMarco |
| 2026-12-17 | [:recycle: Use the DS checkbox to select team invitations (#13806)](https://github.com/penpot/penpot/commit/31b481ab4ac62609f3cc8c9baaf4fbedc560f399) | EvaMarco |
| 2026-12-17 | [:bug: Keep the websocket open when a file is unsubscribed (#13850)](https://github.com/penpot/penpot/commit/82ac71a66adc6cb6d15b484ce1f4350985ae0684) | alvorithm |
| 2026-12-17 | [:recycle: Use the DS select for the component swap library (#13761)](https://github.com/penpot/penpot/commit/3f780bf2e846ff88b92d0b884d5ace86a971a852) | EvaMarco |
| 2026-12-17 | [:recycle: Drop the native title from the auth logo (#13831)](https://github.com/penpot/penpot/commit/be56a741499fef95f40dd29a1a294f16f8fba005) | EvaMarco |
| 2026-12-17 | [:recycle: Use DS radio buttons in the Inspect code markup header (#13…](https://github.com/penpot/penpot/commit/0614376714769e9a0a2cf567663d93303910342f) | EvaMarco |
| 2026-12-17 | [:wrench: Use one dependency expansion thread in backend CI](https://github.com/penpot/penpot/commit/f308e8b4db695320d30119719af5ecf518023e3e) | niwinz |
| 2026-12-17 | [:recycle: Use the DS numeric input in the layout container options (#…](https://github.com/penpot/penpot/commit/f42e88c2b34b666b37b97893a86332d81d69f99d) | EvaMarco |
| 2026-12-17 | [:recycle: Use DS radio buttons in the board orientation of measures (…](https://github.com/penpot/penpot/commit/295f42764febf32a8f910e0094e389a51fdfc09a) | EvaMarco |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
