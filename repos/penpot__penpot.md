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
| 🐞 **Open issues + PRs** | [892](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 77% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-12 (yesterday) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 440.4 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 4d ago</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 19d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 20d ago</sub>

> **:bug: Bugs fixed**
> - Fix importing large `.penpot` files in Chrome [#13165](https://github.com/penpot/penpot/issues/13165) (PR: [#13183](https://github.com/penpot/penpot/pull/13183))

### [2.19.3](https://github.com/penpot/penpot/releases/tag/2.19.3)
<sub>2026-11-18 · 25d ago</sub>

> No changes for 2.19.3 according to CHANGES.md

### [2.19.2](https://github.com/penpot/penpot/releases/tag/2.19.2)
<sub>2026-11-16 · 27d ago</sub>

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
| 2026-12-11 | [Merge remote-tracking branch 'origin/develop' into develop](https://github.com/penpot/penpot/commit/31c139b49f349699cb838968c8504f0f6813a360) | niwinz |
| 2026-12-11 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/504b72fc6af052599353e93d622e98b8bda9c02a) | niwinz |
| 2026-12-11 | [:wrench: Fix small inconsistency on tests-backend workflow](https://github.com/penpot/penpot/commit/de008bf6848fc6875fc2a9332d509621501d802a) | niwinz |
| 2026-12-11 | [:zap: Skip file-media prefetch when WASM is on (#13592)](https://github.com/penpot/penpot/commit/36a7938b66247b48e887b1714e7f8ef8dda24083) | superalex |
| 2026-12-11 | [:sparkles: Add paste without formatting for text (#13680)](https://github.com/penpot/penpot/commit/45cdf36330fb974789525a002bbbbdf33ea298e5) | belen-albeza |
| 2026-12-11 | [:bug: Accept the token values structure that develop saves in files (…](https://github.com/penpot/penpot/commit/3fd65ae9dbf48022a0e531434b5327ff08900962) | EvaMarco |
| 2026-12-11 | [:bug: Keep grid layouts with only 0fr tracks from freezing the tab (#…](https://github.com/penpot/penpot/commit/e6eee48013bcc1bad9aa43d4fb3cba3b592b6fc4) | elenatorro |
| 2026-12-11 | [:bug: Apply text case tokens written with capital letters (#13674)](https://github.com/penpot/penpot/commit/11584574513325866c5e2ff71312323031c8377b) | floscr |
| 2026-12-11 | [:bug: Show images larger than the GPU texture limit sharp on the canv…](https://github.com/penpot/penpot/commit/e5f6f52fe85d4063b55af72475e8d9cb528b5f6c) | elenatorro |
| 2026-12-11 | [:bug: Keep grid cells that span past the last track from breaking lay…](https://github.com/penpot/penpot/commit/0fdbbd6c2228396efa1fe15b65666dc7a2c380d4) | EvaMarco |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
