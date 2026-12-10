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
| ⭐ **Stars** | 63.4k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [904](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 77% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 443.0 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · yesterday</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 16d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 17d ago</sub>

> **:bug: Bugs fixed**
> - Fix importing large `.penpot` files in Chrome [#13165](https://github.com/penpot/penpot/issues/13165) (PR: [#13183](https://github.com/penpot/penpot/pull/13183))

### [2.19.3](https://github.com/penpot/penpot/releases/tag/2.19.3)
<sub>2026-11-18 · 22d ago</sub>

> No changes for 2.19.3 according to CHANGES.md

### [2.19.2](https://github.com/penpot/penpot/releases/tag/2.19.2)
<sub>2026-11-16 · 24d ago</sub>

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
| 2026-12-10 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/bd4423b24be8af6af7f7778a0673145da5bfb632) | niwinz |
| 2026-12-10 | [:books: Adapt conflict checks to rebase strategy](https://github.com/penpot/penpot/commit/2c56d02c306b524353b0e2ff7f578498e69b9334) | niwinz |
| 2026-12-10 | [:books: Set plan verification and concurrency rules](https://github.com/penpot/penpot/commit/ac960d490d4db47b7614029a2c736f4ab56a4e33) | niwinz |
| 2026-12-10 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/2c9c568027921d0e36ae9a28ab59eb95bca911ec) | niwinz |
| 2026-12-10 | [:bug: Generate WASM in local CI builds and name the target exporter](https://github.com/penpot/penpot/commit/85742c04b9a8bc0b329dbc18f0227b68262f0a96) | niwinz |
| 2026-12-10 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/a13b14504685ef5827e42ac5b32275d02b0ae442) | niwinz |
| 2026-12-10 | [:bug: Isolate external errors before reloading stale assets](https://github.com/penpot/penpot/commit/27e28129d6ad40fdd4e967908fb5702a431b4900) | niwinz |
| 2026-12-10 | [:bug: Reload after dynamic import failures](https://github.com/penpot/penpot/commit/9e374f98c77a6941de6e0cd6b4ff4361244de18a) | niwinz |
| 2026-12-10 | [:recycle: Version frontend assets by build directory](https://github.com/penpot/penpot/commit/ef5e7e7083e92617b3ef9446fbbc11326d84d842) | niwinz |
| 2026-12-10 | [:arrow_up: Update shadow-cljs to 3.5.15](https://github.com/penpot/penpot/commit/5e18c72ef31e5e448a4348a5e6efcdae23d44903) | niwinz |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
