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
| 🐞 **Open issues + PRs** | [890](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 77% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 441.2 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 5d ago</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 20d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 21d ago</sub>

> **:bug: Bugs fixed**
> - Fix importing large `.penpot` files in Chrome [#13165](https://github.com/penpot/penpot/issues/13165) (PR: [#13183](https://github.com/penpot/penpot/pull/13183))

### [2.19.3](https://github.com/penpot/penpot/releases/tag/2.19.3)
<sub>2026-11-18 · 26d ago</sub>

> No changes for 2.19.3 according to CHANGES.md

### [2.19.2](https://github.com/penpot/penpot/releases/tag/2.19.2)
<sub>2026-11-16 · 28d ago</sub>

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
| 2026-12-14 | [:bug: Fix rejected saves after edits inside a main and after a rollba…](https://github.com/penpot/penpot/commit/b836e2d1d2eb2131524a39155c2cf136ecc95493) | pabloalba |
| 2026-12-14 | [:wrench: Point Serena's clojure-lsp at real source paths only (#13776)](https://github.com/penpot/penpot/commit/1e4ee553129f09ca604859244bece37bbb647d6d) | superalex |
| 2026-12-14 | [:bug: Stop clojure-lsp flagging RPC handlers as unused (#13772)](https://github.com/penpot/penpot/commit/0c6565939fe1f15b81e5b716e1bd3e90bd3f8ec0) | superalex |
| 2026-12-14 | [:bug: Send the internal error page back to the team of the file (#13510)](https://github.com/penpot/penpot/commit/3655115ad4f146b89b7bc3e0b22801a9d9556185) | Pranav-Conova |
| 2026-12-14 | [:sparkles: Publish the backend nREPL with cider-nrepl for host editor…](https://github.com/penpot/penpot/commit/a22be5bcff696581e238f1682243e3d4d077c37c) | superalex |
| 2026-12-14 | [:bug: Refuse a commit whose move has a missing parent or shape (#13733)](https://github.com/penpot/penpot/commit/a3c39e5f1af1013a2c1d1b3d5cd3c6ba7bc6ab04) | pabloalba |
| 2026-12-14 | [:bug: Resolve typography and shadow form fields with tokenscript (#13…](https://github.com/penpot/penpot/commit/eb3fbcb6501dd36446719d4f7bf001f0806f8523) | floscr |
| 2026-12-14 | [Merge remote-tracking branch 'origin/develop' into develop](https://github.com/penpot/penpot/commit/dd0d305832c15354a5564cc746e8e2a31ddc450f) | niwinz |
| 2026-12-14 | [:bug: Keep resources/public dirs and config.js across release builds …](https://github.com/penpot/penpot/commit/abced6e9bb1297463af36f03e1fd36fb3a118a33) | superalex |
| 2026-12-14 | [:bug: Lazy-import tomllib in the MCP config merger (#13765)](https://github.com/penpot/penpot/commit/616b72dfb66df0856a0a623910511c4c5ad834bd) | superalex |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
