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
| 🐞 **Open issues + PRs** | [907](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 77% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 443.1 MB |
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
<sub>2026-11-24 · 22d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 23d ago</sub>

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
| 2026-12-16 | [:wrench: Validate changes immediately after processing them (#11502)](https://github.com/penpot/penpot/commit/7ff10c35f2252162090d06889a3a8f6165a07362) | hirunatan |
| 2026-12-16 | [:recycle: Use the DS select for the export format and scale (#13762)](https://github.com/penpot/penpot/commit/a3f6e4df8cd847611af1fa32c6056d260997aa27) | EvaMarco |
| 2026-12-16 | [:recycle: Run-length-encode the UUID fixture](https://github.com/penpot/penpot/commit/8896154cf00c7c265cf9e8bb039a4847ac69bfc2) | mdbenito |
| 2026-12-16 | [:recycle: Verify exact case order in benchmark run / ab via CLI](https://github.com/penpot/penpot/commit/503161aea4550c2212e879f1863258af628f6276) | mdbenito |
| 2026-12-16 | [:sparkles: Add repeatable --case to renderer benchmark run and ab](https://github.com/penpot/penpot/commit/3b435d1a0cf5d6c3d5ccfe809871f12b04c980eb) | mdbenito |
| 2026-12-16 | [:sparkles: Measure direct previews on the large swatch board](https://github.com/penpot/penpot/commit/b56c582d99113e00559bf29796d4fcea633799e7) | mdbenito |
| 2026-12-16 | [:sparkles: Preview a board move with one translation per frame](https://github.com/penpot/penpot/commit/fca143d0eac05c7dfb4e7a484ccd66165ed842f8) | mdbenito |
| 2026-12-16 | [:sparkles: Compare first draws near and far from a dense strip](https://github.com/penpot/penpot/commit/03ae14df74c64bec739ec17825d322381d1c8a5a) | mdbenito |
| 2026-12-16 | [:sparkles: Compare drags of coarse and fine mosaics](https://github.com/penpot/penpot/commit/d88aca9c9ebb171780ead98f753e49d9726d036d) | mdbenito |
| 2026-12-16 | [:sparkles: Add large-board renderer benchmarks with Penpot UUIDs](https://github.com/penpot/penpot/commit/eb6a86bf3758aaf1f3ad13277bc449a139084d1e) | mdbenito |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
