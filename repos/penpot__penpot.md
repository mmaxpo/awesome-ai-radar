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
| ⭐ **Stars** | 63.7k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [950](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 78% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 446.2 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 11d ago</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 27d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 28d ago</sub>

> **:bug: Bugs fixed**
> - Fix importing large `.penpot` files in Chrome [#13165](https://github.com/penpot/penpot/issues/13165) (PR: [#13183](https://github.com/penpot/penpot/pull/13183))

### [2.19.3](https://github.com/penpot/penpot/releases/tag/2.19.3)
<sub>2026-11-18 · 1mo ago</sub>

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
| 2026-12-21 | [:recycle: Use the DS modal for the import, export and update dialogs …](https://github.com/penpot/penpot/commit/ee47bac4a45bc1655d86d7a5485e11b3bc7afb0a) | EvaMarco |
| 2026-12-21 | [:recycle: Use DS tooltips in the dashboard and settings (#13837)](https://github.com/penpot/penpot/commit/1603cb3669b2b488f059acff42ff343f826247a4) | EvaMarco |
| 2026-12-21 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/71af86029e2d12d4b59e862bd53840972ac8ad29) | niwinz |
| 2026-12-21 | [:zap: Scan deleted fonts on the worker after first paint (#13590)](https://github.com/penpot/penpot/commit/7716ecca54ef81b9352f04c637d3217c6daaef54) | superalex |
| 2026-12-21 | [:recycle: Use the DS menu for the shortcuts and tokens import/export …](https://github.com/penpot/penpot/commit/9b3f2ac5544c12e736f6798868eafa4fcfdb496b) | EvaMarco |
| 2026-12-21 | [:recycle: Use DS tooltips in the avatar and the select option (#13845)](https://github.com/penpot/penpot/commit/d2cb79c3c43e171e615d0d56b1e5173be35b0eab) | EvaMarco |
| 2026-12-21 | [:bug: Keep invalid set ids out of the tokens status (#13634)](https://github.com/penpot/penpot/commit/609a657ac02833162c230799134d249e70f8903e) | niwinz |
| 2026-12-21 | [:bug: Restore measures support for legacy image shapes (#13585)](https://github.com/penpot/penpot/commit/c15aba5bb902bb022b9d58524bfc9a7391dd9e95) | niwinz |
| 2026-12-21 | [:bug: Accept the legacy :url in check-nitrate-sso (#13589)](https://github.com/penpot/penpot/commit/6f26ae212c7fe6867235af53634e1cb5b89fd6b7) | niwinz |
| 2026-12-21 | [:bug: Send the dashboard search team id from the page (#13619)](https://github.com/penpot/penpot/commit/264411af6ec091217f75a070493e03c4c0818aea) | niwinz |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
