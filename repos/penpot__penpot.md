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
| 🐞 **Open issues + PRs** | [910](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 81% · Rust 5% · TypeScript 5% · JavaScript 4% · SCSS 2% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0) — 2026-12-09 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 449.5 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.20.0](https://github.com/penpot/penpot/releases/tag/2.20.0)
<sub>2026-12-09 · 19d ago</sub>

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
| 2026-12-28 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/ff0dd2134b9b08e02ba95f6bed42b76fcd8656c0) | niwinz |
| 2026-12-28 | [Merge remote-tracking branch 'origin/main' into staging](https://github.com/penpot/penpot/commit/17a15597b8ab9a4bda3f61e6928bb32d7dabb27c) | niwinz |
| 2026-12-28 | [Merge remote-tracking branch 'origin/develop' into develop](https://github.com/penpot/penpot/commit/d7f0f5d72210624cd294af7ba873c4b008575c5c) | niwinz |
| 2026-12-28 | [:globe_with_meridians: Rehash and validate translations](https://github.com/penpot/penpot/commit/654d259bb7e85b7bf4e922eb5c73732fa8bce7f4) | niwinz |
| 2026-12-28 | [:arrow_up: Update GitHub Actions (#13905)](https://github.com/penpot/penpot/commit/a98a1cb2e1b665e1edec0c9de6fd2062a157729e) | penpot-renovate[bot] |
| 2026-12-28 | [:arrow_up: Update DHI base images (#13981)](https://github.com/penpot/penpot/commit/059cf1724541aa2cf1d08af00e2ed3ab4b6dac01) | penpot-renovate[bot] |
| 2026-12-28 | [:arrow_up: Update dependency pnpm to v12.31.0 (#14035)](https://github.com/penpot/penpot/commit/27163ccb1dbb5484a993934671b1af5c08451ffe) | penpot-renovate[bot] |
| 2026-12-28 | [:globe_with_meridians: Add translations for: French (Canada)](https://github.com/penpot/penpot/commit/ad346abbd807c9f1bd9b6b96e26a2c109c537380) | Andrey Antukh |
| 2026-12-28 | [:globe_with_meridians: Add translations for: Hindi](https://github.com/penpot/penpot/commit/94707f34ef62ccef307c0e499b2472038b105eda) | Andrey Antukh |
| 2026-12-28 | [:globe_with_meridians: Add translations for: Swedish](https://github.com/penpot/penpot/commit/74ad291328e96a90882aa80972f6e9f9ead80e65) | Andrey Antukh |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
