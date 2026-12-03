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
| ⭐ **Stars** | 63.1k |
| 🍴 **Forks** | 4.5k |
| 🐞 **Open issues + PRs** | [969](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 76% · JavaScript 6% · Rust 6% · TypeScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5) — 2026-11-24 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 438.7 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 8d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 9d ago</sub>

> **:bug: Bugs fixed**
> - Fix importing large `.penpot` files in Chrome [#13165](https://github.com/penpot/penpot/issues/13165) (PR: [#13183](https://github.com/penpot/penpot/pull/13183))

### [2.19.3](https://github.com/penpot/penpot/releases/tag/2.19.3)
<sub>2026-11-18 · 14d ago</sub>

> No changes for 2.19.3 according to CHANGES.md

### [2.19.2](https://github.com/penpot/penpot/releases/tag/2.19.2)
<sub>2026-11-16 · 16d ago</sub>

> **:bug: Bugs fixed**
> - Fix referential integrity error when copying component variants with nested components across libraries and teams [#10704](https://github.com/penpot/penpot/issues/10704) (PR: [#12928](https://github.com/penpot/penpot/pull/12928))
> - Fix migration 0033 inserting nil shape entries for dangling child references that blocked file opening [#12936](https://github.com/penpot/penpot/issues/12936) (PR: [#12979](https://github.com/penpot/penpot/pull/12979))
> - Fix switching a variant and adding a component instance taking over 10 seconds in files with many token-styled shapes [#13019](https://github.com/penpot/penpot/issues/13019) (PR: [#13021](https://github.com/penpot/penpot/pull/13021))
> - Fix autosave failing after uploading an SVG as a component in the assets panel, and on other mains named unlike their component [#12773](https://github.com/penpot/penpot/issues/12773) (PR: [#12794](https://github.com/penpot/penpot/pull/12794))
> - Fix `enable-oidc-registration` not working when password login is disabled [#12964](https://github.com/penpot/penpot/issues/12964) (PR: [#12974](https://github.com/penpot/penpot/pull/12974))
> …

### [2.19.1](https://github.com/penpot/penpot/releases/tag/2.19.1)
<sub>2026-11-11 · 21d ago</sub>

> **:lock: Security fixes**
> - Fix editor-role team members retrieving the signed invitation token of any pending invitation (https://github.com/penpot/penpot/security/advisories/GHSA-4mmc-j8rh-74pf) (PR: [#12892](https://github.com/penpot/penpot/pull/12892))
> - Fix share-link page-scope escape in `get-profiles-for-file-comments` leaking the identity of comment authors outside the link's scope (https://github.com/penpot/penpot/security/advisories/GHSA-89cq-3wv7-987r) (PR: [#12888](https://github.com/penpot/penpot/pull/12888))
> - Fix missing authorization and unbounded array in mark-all-threads-as-read that let any authenticated user write the status of inaccessible threads (https://github.com/penpot/penpot/security/advisories/GHSA-j4vc-cmf6-jhr7) (PR: [#12894](https://github.com/penpot/penpot/pull/12894))
> - Fix incomplete SVG sanitizer escaping that let a "sanitized" SVG carry live script (CVE-2026-105694) (https://github.com/penpot/penpot/security/advisories/GHSA-qwhj-rchj-58mg) (PR: [#12887](https://github.com/penpot/penpot/pull/12887))
> **:bug: Bugs fixed**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/4473b71b1371ebe24c3f0c1d426d029bf7eaa6e8) | niwinz |
| 2026-12-02 | [:wrench: Renew the devenv HTTPS certificate](https://github.com/penpot/penpot/commit/d8704ccc0af4c21f9da353c72d0fd24ebe3e3f47) | niwinz |
| 2026-12-02 | [:books: Correct graph experiment memory](https://github.com/penpot/penpot/commit/de934e8364d552ffa10dcb410ab3ed1ba2af00bf) | niwinz |
| 2026-12-02 | [:bug: Check the climit config path instead of reading it blindly (#13…](https://github.com/penpot/penpot/commit/a3f2d9c42d1b4728d5a4510c992135dd4946092b) | bameda |
| 2026-12-02 | [:wrench: Add firefox to devenv setup (#13453)](https://github.com/penpot/penpot/commit/d99494a98d4b20b82a7f4a49adc020cbecf65b2e) | mdbenito |
| 2026-12-02 | [:sparkles: Keep org viewers as viewers in their teams (#13479)](https://github.com/penpot/penpot/commit/6a0c07e3e637225bdfbbd26468c99b918bf41cb6) | cocotime |
| 2026-12-02 | [Merge pull request #13478 from penpot/docs-token-themes-per-file](https://github.com/penpot/penpot/commit/a1803780ac4fd3172dccd03fd97c419cc61e9586) | claragvinola |
| 2026-12-02 | [:books: Explain that active token themes are saved per file](https://github.com/penpot/penpot/commit/4388029eb2f6d7afdcbfa59dab75e6ebd1e7deba) | claragvinola |
| 2026-12-02 | [:recycle: Migrate benchmarking common JS scripts to ESM (#13414)](https://github.com/penpot/penpot/commit/a85aa58037981d3e6a3a2e9f2382dbb53346928c) | mdbenito |
| 2026-12-02 | [:bug: Reduce stale plugin resources (#13464)](https://github.com/penpot/penpot/commit/7aa8a7f0a32fcdd5e165221c6136bf505e110def) | niwinz |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
