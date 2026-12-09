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
| ⭐ **Stars** | 63.3k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [884](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 77% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 440.6 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · today</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 15d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 16d ago</sub>

> **:bug: Bugs fixed**
> - Fix importing large `.penpot` files in Chrome [#13165](https://github.com/penpot/penpot/issues/13165) (PR: [#13183](https://github.com/penpot/penpot/pull/13183))

### [2.19.3](https://github.com/penpot/penpot/releases/tag/2.19.3)
<sub>2026-11-18 · 21d ago</sub>

> No changes for 2.19.3 according to CHANGES.md

### [2.19.2](https://github.com/penpot/penpot/releases/tag/2.19.2)
<sub>2026-11-16 · 23d ago</sub>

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
| 2026-12-09 | [:bug: Keep NaN and out-of-range geometry from blocking saves (#13645)](https://github.com/penpot/penpot/commit/10f3fae719b241f4cec1a1685fabad682db34851) | pabloalba |
| 2026-12-09 | [:recycle: Pass the clip stack to render_shape by reference (#13642)](https://github.com/penpot/penpot/commit/5fb095f6226be8b5bdfd65f7d823c796db9564f6) | lukel97 |
| 2026-12-09 | [:bug: Open shared viewer links whose section was decoded to § (#13635)](https://github.com/penpot/penpot/commit/d5bb8f50a7e9c7f487e895a76d2e559dc4141aba) | pabloalba |
| 2026-12-09 | [:bug: Export tokens status from the library builder (#13482)](https://github.com/penpot/penpot/commit/99ce6d94a2c8dde97d2a76a9dd897dd4214c4b46) | SpykeRel04D |
| 2026-12-09 | [:recycle: Rework dashboard and evidence gathering](https://github.com/penpot/penpot/commit/3f888e23d0b69b98304a6918175f6c464a677618) | mdbenito |
| 2026-12-09 | [:sparkles: Allow comparing different runs and show phase timings](https://github.com/penpot/penpot/commit/eec55c981ac3b1d7413ea61d3d328bdd6fdf76ac) | mdbenito |
| 2026-12-09 | [:sparkles: Plot saved renderer benchmark measurements](https://github.com/penpot/penpot/commit/cb90dbb036c994726e3680e8676712336bed0711) | mdbenito |
| 2026-12-09 | [:sparkles: Serve renderer benchmark runs from a dahsboard](https://github.com/penpot/penpot/commit/edfd77ba50d600bcfa3b2c4ac9eef67980292ddd) | mdbenito |
| 2026-12-09 | [:wrench: Serve saved renderer benchmark runs in devenv](https://github.com/penpot/penpot/commit/31183c2d5e8edd9e25708aae555c27c2b426c292) | mdbenito |
| 2026-12-09 | [:wrench: Serve renderer benchmark dashboard assets in devenv](https://github.com/penpot/penpot/commit/6f5d8e4e0d9aafd2143122a4102050a4a39a8433) | mdbenito |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
