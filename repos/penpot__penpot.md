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
| 🐞 **Open issues + PRs** | [947](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 78% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 445.2 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 12d ago</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 28d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 29d ago</sub>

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
| 2026-12-22 | [:wrench: Leave DS PR reviewers to the assignment script in migrate-ds…](https://github.com/penpot/penpot/commit/47a8e5cc24910b853b8392fe5c968359936f20cc) | EvaMarco |
| 2026-12-22 | [:recycle: Use the DS numeric input in the layout element options (#13…](https://github.com/penpot/penpot/commit/b66ff9dde2101ce99af17d4353c311048600267a) | EvaMarco |
| 2026-12-22 | [:sparkles: Add tokens lazy loading and performance improvements (#13425)](https://github.com/penpot/penpot/commit/5f1629e13f2a76e7707dd16c42b0e9aabfa57e50) | EvaMarco |
| 2026-12-22 | [:recycle: Use the DS modal for the variants help dialog (#13967)](https://github.com/penpot/penpot/commit/68d44743880993d03861945b349a9c629f03f39b) | luisddm |
| 2026-12-22 | [:recycle: Use DS tooltips in the workspace header and bars (#13819)](https://github.com/penpot/penpot/commit/3e36bb0dc2a041ce1664f8725da3ff91387894be) | EvaMarco |
| 2026-12-22 | [:recycle: Use DS tooltips in the layers and pages lists (#13822)](https://github.com/penpot/penpot/commit/2aa0399c6f8717a718b84cf0e0f4f02fdc06397c) | EvaMarco |
| 2026-12-22 | [:recycle: Use the DS input for the grid area name (#13852)](https://github.com/penpot/penpot/commit/5c0ff3286dcdc1aa0a31d399d9a3043be505301e) | EvaMarco |
| 2026-12-21 | [:books: Note the hash collision risk next to uuid_to_idx](https://github.com/penpot/penpot/commit/8978398e40c3ddf6b4db1aa9968f4dd32b313c82) | lukel97 |
| 2026-12-21 | [:zap: Hash render-wasm's id and tile maps with rustc-hash](https://github.com/penpot/penpot/commit/67f36ce188f22ac5eda349c68efc0113b3152f89) | lukel97 |
| 2026-12-21 | [:recycle: Use the DS modal for the subscription and Nitrate dialogs (…](https://github.com/penpot/penpot/commit/f8ac0ea8f7fe1c75783cf4a6abd670362dc308c3) | EvaMarco |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
