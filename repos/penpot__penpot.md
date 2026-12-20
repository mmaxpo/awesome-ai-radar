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
| 🐞 **Open issues + PRs** | [917](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 78% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-19 (yesterday) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 445.7 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 10d ago</sub>

> **:boom: Breaking changes & Deprecations**
> **Make the legacy-db file data backend read-only**
> Reading legacy file data keeps working; writing to the legacy-db location does not. `PENPOT_FILE_DATA_BACKEND=legacy-db` becomes read-only: `fdata/upsert!` rejects it with `:legacy-backend-read-only`, the legacy write paths into `file.data` and `file_change.data` are removed, and the default stays `db`.
> If you upgrade with `PENPOT_FILE_DATA_BACKEND=legacy-db` still set nothing breaks: the backend reads `legacy-db` as `db` at startup and logs a warning, so saves keep working and file data lands in `file_data`. Remove the variable (or set it to `db`) anyway, so the deployment does not claim a read-only backend. Deployments that never set the variable are unaffected.
> [#13101](https://github.com/penpot/penpot/issues/13101) (PR: [#13102](https://github.com/penpot/penpot/pull/13102))
> **Group the 2.20.0 breaking-change database migrations under one upgrade runbook**
> …

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 26d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 27d ago</sub>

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
| 2026-12-18 | [:bug: Keep text editing active on double-click inside a grid (#13386)](https://github.com/penpot/penpot/commit/366d8de68a3d90dc2e0eaa732cdecf43a6224156) | makesomethingshit |
| 2026-12-18 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/b6152b1378367ba4fbc80a69e0f1425304bc7d01) | niwinz |
| 2026-12-18 | [:books: Genericize agent skills and mirror the shared canonical wordi…](https://github.com/penpot/penpot/commit/ff2ae6b794c52856032c5f1c1d355239b0b8cfad) | niwinz |
| 2026-12-18 | [:recycle: Use the DS input for the export suffix (#13851)](https://github.com/penpot/penpot/commit/5ef4e22da3f356c02faf85933463b6b4952230d0) | EvaMarco |
| 2026-12-18 | [:wrench: Label DS migration PRs with DS in the migrate-ds-area skill …](https://github.com/penpot/penpot/commit/9f91f12bbe61a2f40b2fcf50e20975401a5f01ba) | EvaMarco |
| 2026-12-17 | [:bug: Keep the request cfg when adding a requester to the team (#13474)](https://github.com/penpot/penpot/commit/30f47a0f55a26b0bc525740f436a8d975e4105f2) | EvaMarco |
| 2026-12-17 | [:bug: Fix swapped Spanish names of the layer order shortcuts (#13872)](https://github.com/penpot/penpot/commit/d0d9cdecd9ad8b8e09ec1ab61882843a7a2f75ed) | myfunnyandy |
| 2026-12-17 | [:arrow_up: Update DHI base images (#13442)](https://github.com/penpot/penpot/commit/7ef2c90cb7a9890e402e01436bf147b81d58ef52) | penpot-renovate[bot] |
| 2026-12-17 | [:books: Document audit buffer draining and SaaS shadow absence](https://github.com/penpot/penpot/commit/2b78516b2bf592b3dd9ea060028e7e67aa271db1) | niwinz |
| 2026-12-17 | [:recycle: Use DS radio buttons in the component swap listing style (#…](https://github.com/penpot/penpot/commit/7ab63a1ca464ee3585ca5d95ced3dd65cf53b29c) | EvaMarco |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
