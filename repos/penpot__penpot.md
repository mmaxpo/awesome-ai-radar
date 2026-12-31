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
| ⭐ **Stars** | 64.0k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [926](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 81% · Rust 5% · TypeScript 5% · JavaScript 4% · SCSS 2% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.19.6](https://github.com/penpot/penpot/releases/tag/2.19.6) — 2026-12-29 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 452.9 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.19.6](https://github.com/penpot/penpot/releases/tag/2.19.6)
<sub>2026-12-29 · 2d ago</sub>

> **:lock: Security fixes**
> - Fix SQL injection through map keys in the legacy (v1) .penpot importer gives any user full database access (https://github.com/penpot/penpot/security/advisories/GHSA-hj6w-xhw9-4j85) (PR: [#14067](https://github.com/penpot/penpot/pull/14067))
> - Fix credentials set by someone who never proved the address survive the owner's own registration: the owner's verification mail activates the earlier registrant's profile with the earlier registrant's password or provider identity (https://github.com/penpot/penpot/security/advisories/GHSA-rm42-fgjx-722p) (PR: [#14070](https://github.com/penpot/penpot/pull/14070))

### [2.20.2](https://github.com/penpot/penpot/releases/tag/2.20.2)
<sub>2026-12-29 · 2d ago</sub>

> **:lock: Security fixes**
> - Fix SQL injection through map keys in the legacy (v1) .penpot importer gives any user full database access (https://github.com/penpot/penpot/security/advisories/GHSA-hj6w-xhw9-4j85) (PR: [#14067](https://github.com/penpot/penpot/pull/14067))
> - Fix credentials set by someone who never proved the address survive the owner's own registration: the owner's verification mail activates the earlier registrant's profile with the earlier registrant's password or provider identity (https://github.com/penpot/penpot/security/advisories/GHSA-rm42-fgjx-722p)

### [2.20.1](https://github.com/penpot/penpot/releases/tag/2.20.1)
<sub>2026-12-28 · 2d ago</sub>

> **:bug: Bugs**
> - Fix file export failing and storage GC stalling when media references point to storage objects of another bucket [#12272](https://github.com/penpot/penpot/issues/12272) (PR: [#12273](https://github.com/penpot/penpot/pull/12273))
> - Fix copy actions failing silently and reporting false success across settings, inspect, viewer and workspace on insecure origins (e.g. plain HTTP deployments) [#12648](https://github.com/penpot/penpot/issues/12648) (PR: [#13556](https://github.com/penpot/penpot/pull/13556))
> - Fix saves being rejected with params-validation when a prototype flow has no starting board [#13244](https://github.com/penpot/penpot/issues/13244) (PR: [#13626](https://github.com/penpot/penpot/pull/13626))
> - Fix workspace saving stopping when a main boolean becomes a group and its copy was moved [#13336](https://github.com/penpot/penpot/issues/13336) (PR: [#13630](https://github.com/penpot/penpot/pull/13630))
> - Fix design panel crashing when the path being edited is deleted [#13369](https://github.com/penpot/penpot/issues/13369) (PR: [#13500](https://github.com/penpot/penpot/pull/13500))
> …

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 21d ago</sub>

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
| 2026-12-30 | [:recycle: Use DS numeric inputs for typography spacing (#14116)](https://github.com/penpot/penpot/commit/1c868a6bf3bff543d555206f5776f910f1efaeb1) | luisddm |
| 2026-12-30 | [:recycle: Use the DS modal for the token themes dialog (#14099)](https://github.com/penpot/penpot/commit/b132cbf133719b93bb2153d1ba467d3c5a6be6c6) | luisddm |
| 2026-12-30 | [Merge remote-tracking branch 'origin/develop' into develop](https://github.com/penpot/penpot/commit/0142619abd43fe307c76b91bd0196062004c0164) | niwinz |
| 2026-12-30 | [:recycle: Use the DS modal for the token remapping dialog (#14098)](https://github.com/penpot/penpot/commit/63e91db55c4e4aa9bb011938b2a345d4e7ba020a) | luisddm |
| 2026-12-30 | [:recycle: Use the DS modal for the token export dialog (#13987)](https://github.com/penpot/penpot/commit/2d1f06958bcce00771dc1478a5447c6fb105ad8a) | luisddm |
| 2026-12-30 | [:recycle: Use the DS modal for the token import dialog (#13991)](https://github.com/penpot/penpot/commit/08c241d5e0118355d44f702ef3ff4dec305b87fe) | luisddm |
| 2026-12-30 | [:recycle: Use the DS modal for the asset group name dialog (#13972)](https://github.com/penpot/penpot/commit/00b2216ba63a64cc05802f98be3c75388c289537) | luisddm |
| 2026-12-30 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/8ce97987d849c108063f6ea28c81f7eadd13ae13) | niwinz |
| 2026-12-30 | [Merge remote-tracking branch 'origin/staging' into staging](https://github.com/penpot/penpot/commit/478d67f25a9289504b0fbf9ef51118ca76a33d84) | niwinz |
| 2026-12-30 | [Merge remote-tracking branch 'origin/staging-2.20.x' into staging](https://github.com/penpot/penpot/commit/baba8cda0ee4f45499d23d76eaa3f66a316b5fed) | niwinz |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
