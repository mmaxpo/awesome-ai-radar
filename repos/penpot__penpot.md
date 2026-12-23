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
| 🐞 **Open issues + PRs** | [899](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 78% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 2% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 446.4 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 13d ago</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 29d ago</sub>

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
| 2026-12-23 | [:bug: Prefer the exact name in the plugin fonts findByName (#13821)](https://github.com/penpot/penpot/commit/3f62967dd1b53205f3cfbb31c3df3e49f48da434) | samuelmbabhazi |
| 2026-12-23 | [:bug: Let pointer events pass through tooltips (#13958)](https://github.com/penpot/penpot/commit/3139f07c54ff64de64160a2b6d3ec0f76b405610) | minwookshin |
| 2026-12-23 | [:bug: Match the font name in font family tokens applied to texts (#14…](https://github.com/penpot/penpot/commit/f8e36ddf139888a08c2bb6c739fbeefa68493a4d) | myfunnyandy |
| 2026-12-23 | [:books: Fix three more help labels that no longer match the app (#14007)](https://github.com/penpot/penpot/commit/4b84971fbcaeb9664b77c7162f0216ad5476b5f3) | madalenapmelo-kp |
| 2026-12-23 | [:bug: Repair stale component copies when they are pasted (#13711)](https://github.com/penpot/penpot/commit/1775305788fd41f7e5237ba25512f93b9578d9e8) | pabloalba |
| 2026-12-23 | [:bug: Keep component data when a stale session touches a main (#13902)](https://github.com/penpot/penpot/commit/ba998fa6810d517034b8c015ef00df7802c68129) | pabloalba |
| 2026-12-23 | [:bug: Make Plugin API export wait until the page is ready (#13994)](https://github.com/penpot/penpot/commit/702f62a3d69e4436d699ce41c66a26785b43bb3d) | superalex |
| 2026-12-23 | [:bug: Stop the dashboard from flickering at some window sizes (#13434)](https://github.com/penpot/penpot/commit/1a35ea4514e06f5a20d62ec3d29a72796965d2cf) | OowhitecatoO |
| 2026-12-23 | [:bug: Classify expected OIDC callback rejections (#13598)](https://github.com/penpot/penpot/commit/133cad4ba7037342fb118a14ef113c6ce0d53d4a) | niwinz |
| 2026-12-23 | [:bug: Accept negative spread in shadow token values (#13625)](https://github.com/penpot/penpot/commit/394a7edf269206174a9edb59c6ed3461c658ee76) | myagizmaktav |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
