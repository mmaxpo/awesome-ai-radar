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
| ⭐ **Stars** | 63.9k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [926](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 81% · Rust 5% · TypeScript 5% · JavaScript 4% · SCSS 2% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.19.6](https://github.com/penpot/penpot/releases/tag/2.19.6) — 2026-12-29 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 452.8 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.19.6](https://github.com/penpot/penpot/releases/tag/2.19.6)
<sub>2026-12-29 · yesterday</sub>

> **:lock: Security fixes**
> - Fix SQL injection through map keys in the legacy (v1) .penpot importer gives any user full database access (https://github.com/penpot/penpot/security/advisories/GHSA-hj6w-xhw9-4j85) (PR: [#14067](https://github.com/penpot/penpot/pull/14067))
> - Fix credentials set by someone who never proved the address survive the owner's own registration: the owner's verification mail activates the earlier registrant's profile with the earlier registrant's password or provider identity (https://github.com/penpot/penpot/security/advisories/GHSA-rm42-fgjx-722p) (PR: [#14070](https://github.com/penpot/penpot/pull/14070))

### [2.20.2](https://github.com/penpot/penpot/releases/tag/2.20.2)
<sub>2026-12-29 · yesterday</sub>

> **:lock: Security fixes**
> - Fix SQL injection through map keys in the legacy (v1) .penpot importer gives any user full database access (https://github.com/penpot/penpot/security/advisories/GHSA-hj6w-xhw9-4j85) (PR: [#14067](https://github.com/penpot/penpot/pull/14067))
> - Fix credentials set by someone who never proved the address survive the owner's own registration: the owner's verification mail activates the earlier registrant's profile with the earlier registrant's password or provider identity (https://github.com/penpot/penpot/security/advisories/GHSA-rm42-fgjx-722p)

### [2.20.1](https://github.com/penpot/penpot/releases/tag/2.20.1)
<sub>2026-12-28 · yesterday</sub>

> **:bug: Bugs**
> - Fix file export failing and storage GC stalling when media references point to storage objects of another bucket [#12272](https://github.com/penpot/penpot/issues/12272) (PR: [#12273](https://github.com/penpot/penpot/pull/12273))
> - Fix copy actions failing silently and reporting false success across settings, inspect, viewer and workspace on insecure origins (e.g. plain HTTP deployments) [#12648](https://github.com/penpot/penpot/issues/12648) (PR: [#13556](https://github.com/penpot/penpot/pull/13556))
> - Fix saves being rejected with params-validation when a prototype flow has no starting board [#13244](https://github.com/penpot/penpot/issues/13244) (PR: [#13626](https://github.com/penpot/penpot/pull/13626))
> - Fix workspace saving stopping when a main boolean becomes a group and its copy was moved [#13336](https://github.com/penpot/penpot/issues/13336) (PR: [#13630](https://github.com/penpot/penpot/pull/13630))
> - Fix design panel crashing when the path being edited is deleted [#13369](https://github.com/penpot/penpot/issues/13369) (PR: [#13500](https://github.com/penpot/penpot/pull/13500))
> …

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 20d ago</sub>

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [:bug: Resize the plugin modal from a grip of its own (#12514)](https://github.com/penpot/penpot/commit/7ac64c89e7ea091f79d8b9f3f557a6d9c264da42) | girafic |
| 2026-12-29 | [:recycle: Use the DS modal for the token rename node dialog (#14000)](https://github.com/penpot/penpot/commit/779bb1b15c8b7fff6c447dbebd7cb7fb7fbbc73e) | luisddm |
| 2026-12-29 | [:recycle: Use the DS modal for the token settings dialog (#13998)](https://github.com/penpot/penpot/commit/3f4cf3a93b70c63e318440b3745332d6bb9618d0) | luisddm |
| 2026-12-29 | [:recycle: Use the DS modal for the token import from library dialog (…](https://github.com/penpot/penpot/commit/f670af92136fc3f58c89c189c50083e83de9051f) | luisddm |
| 2026-12-29 | [:recycle: Use the DS modal for the viewer login dialog (#13983)](https://github.com/penpot/penpot/commit/3b2b5699d03c6797fc8f8b1147c5bf380e7b8056) | luisddm |
| 2026-12-29 | [:recycle: Use the DS modal for the file restored dialog (#13971)](https://github.com/penpot/penpot/commit/ee7896baf01313d0927b2d9976121ffc0ea70b67) | luisddm |
| 2026-12-29 | [:recycle: Use the DS modal for the WebGL unavailable dialog (#13968)](https://github.com/penpot/penpot/commit/b586049f1857a2082a49e06734c90e4a38d08485) | luisddm |
| 2026-12-29 | [:bug: Let Enter activate focused buttons (#13959)](https://github.com/penpot/penpot/commit/f1484d4b29fbcbe35974ef24780e719a542d0366) | minwookshin |
| 2026-12-29 | [:bug: Keep &section out of generated share links and emails (#13814)](https://github.com/penpot/penpot/commit/6327d3023665de7a6c907f9da33ba4670e2eb0fd) | VVege |
| 2026-12-29 | [Merge remote-tracking branch 'origin/staging-2.20.x' into staging](https://github.com/penpot/penpot/commit/7e1e9fe5d7bf8beaff7545c4b89d293b0e34cf7c) | niwinz |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
