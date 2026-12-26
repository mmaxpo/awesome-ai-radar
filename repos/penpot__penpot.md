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
| ⭐ **Stars** | 63.8k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [909](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 80% · Rust 5% · TypeScript 5% · JavaScript 4% · SCSS 2% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 448.6 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 16d ago</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 1mo ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 1mo ago</sub>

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
| 2026-12-25 | [:sparkles: Separate editor saves from recovery and preserve file hist…](https://github.com/penpot/penpot/commit/7d269efb394d2a54f0b4c7faf637c87a1e2d1a45) | niwinz |
| 2026-12-24 | [:sparkles: Accept duration values for audit consumer pauses](https://github.com/penpot/penpot/commit/7a27d5e1ab79636a59c01a9169dc4074d000a46a) | niwinz |
| 2026-12-24 | [Merge pull request #13997 from penpot/alotor-component-improvements](https://github.com/penpot/penpot/commit/9546b1947221fbc2259ad275fce96cda15b48a51) | niwinz |
| 2026-12-24 | [:lipstick: Format the plugin file export options](https://github.com/penpot/penpot/commit/e7f3143527ad29b7a33d083f0e5acb273284072d) | niwinz |
| 2026-12-24 | [:bug: Preserve converted text overrides after a rollback](https://github.com/penpot/penpot/commit/811170d8425191cb1593b30058adcf0c30b87c34) | niwinz |
| 2026-12-24 | [:zap: Leave the generated component tests out of the CI](https://github.com/penpot/penpot/commit/34a084a1cb10ab618e90e026b40a0424831dc435) | Alotor |
| 2026-12-24 | [:fire: Drop the keyboard test of the components v2 info dialog](https://github.com/penpot/penpot/commit/522c131557d64d01ea7c37c04f37141bf768c7c6) | Alotor |
| 2026-12-24 | [:bug: Let the component tests clean up a store never filled](https://github.com/penpot/penpot/commit/0fbeb9fd3f86902548b776f834badd8da9c68b95) | Alotor |
| 2026-12-24 | [:recycle: Drop the exclamation mark from the new test helpers](https://github.com/penpot/penpot/commit/baf2823e66024e7f138f01b03ec2b62b387621d5) | Alotor |
| 2026-12-24 | [:sparkles: Let migrated component overrides survive a rollback](https://github.com/penpot/penpot/commit/214582dc98c1505f51a927ba55d3676bbcf48f12) | Alotor |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
