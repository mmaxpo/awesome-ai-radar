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
| ⭐ **Stars** | 63.0k |
| 🍴 **Forks** | 4.5k |
| 🐞 **Open issues + PRs** | [938](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 76% · JavaScript 6% · Rust 6% · TypeScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5) — 2026-11-24 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 438.0 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 6d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 7d ago</sub>

> **:bug: Bugs fixed**
> - Fix importing large `.penpot` files in Chrome [#13165](https://github.com/penpot/penpot/issues/13165) (PR: [#13183](https://github.com/penpot/penpot/pull/13183))

### [2.19.3](https://github.com/penpot/penpot/releases/tag/2.19.3)
<sub>2026-11-18 · 12d ago</sub>

> No changes for 2.19.3 according to CHANGES.md

### [2.19.2](https://github.com/penpot/penpot/releases/tag/2.19.2)
<sub>2026-11-16 · 14d ago</sub>

> **:bug: Bugs fixed**
> - Fix referential integrity error when copying component variants with nested components across libraries and teams [#10704](https://github.com/penpot/penpot/issues/10704) (PR: [#12928](https://github.com/penpot/penpot/pull/12928))
> - Fix migration 0033 inserting nil shape entries for dangling child references that blocked file opening [#12936](https://github.com/penpot/penpot/issues/12936) (PR: [#12979](https://github.com/penpot/penpot/pull/12979))
> - Fix switching a variant and adding a component instance taking over 10 seconds in files with many token-styled shapes [#13019](https://github.com/penpot/penpot/issues/13019) (PR: [#13021](https://github.com/penpot/penpot/pull/13021))
> - Fix autosave failing after uploading an SVG as a component in the assets panel, and on other mains named unlike their component [#12773](https://github.com/penpot/penpot/issues/12773) (PR: [#12794](https://github.com/penpot/penpot/pull/12794))
> - Fix `enable-oidc-registration` not working when password login is disabled [#12964](https://github.com/penpot/penpot/issues/12964) (PR: [#12974](https://github.com/penpot/penpot/pull/12974))
> …

### [2.19.1](https://github.com/penpot/penpot/releases/tag/2.19.1)
<sub>2026-11-11 · 19d ago</sub>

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
| 2026-11-30 | [:bug: Stop stale WebGL page loads and empty text position data (#13357)](https://github.com/penpot/penpot/commit/29e916cbaa3408e94eca74772f5eafafc1289a19) | belen-albeza |
| 2026-11-30 | [:bug: Show the Dimension token type in singular in the Tokens panel (…](https://github.com/penpot/penpot/commit/d97e2ffc422743cdf19bd9ed28b18a16ef093f66) | myfunnyandy |
| 2026-11-30 | [:bug: Guard blur-selection entity against stale text selections (#11668)](https://github.com/penpot/penpot/commit/3e00cd44d11743acd2eff8d65e81952a6275a49e) | niwinz |
| 2026-11-30 | [Revert ":sparkles: Add tokens lazy loading and performance improvemen…](https://github.com/penpot/penpot/commit/ad8c6c09b20588b92fe6b9425a1430704a28a70c) | superalex |
| 2026-11-30 | [:arrow_up: Update GitHub Actions](https://github.com/penpot/penpot/commit/fbff224d407493e3ebc47be7d70ee94d2ac038b6) | penpot-renovate[bot] |
| 2026-11-30 | [:recycle: Fix render wasm playwright tests (#13398)](https://github.com/penpot/penpot/commit/48e001763078be736978dc16f7648f76101d7c0a) | elenatorro |
| 2026-11-30 | [:wrench: Label Renovate PRs as not requiring an issue](https://github.com/penpot/penpot/commit/dd1799d979c13e8387a7f4aaeb8d59b26c9db098) | bameda |
| 2026-11-30 | [:sparkles: Add tokens lazy loading and performance improvements (#13236)](https://github.com/penpot/penpot/commit/dedab94fd7d062ea9c19b65056e45f4c0afe00c1) | Alotor |
| 2026-11-30 | [:bug: Close History menus with Escape before the panel (#13064)](https://github.com/penpot/penpot/commit/e6ce42e52cdb2c5c8e6cab6c4cae2747eb3693df) | Pranav-Conova |
| 2026-11-30 | [:recycle: Use the DS select for the colorpicker color mode (#13300)](https://github.com/penpot/penpot/commit/53fca149fcb723c5add49f9fbe72e673add314de) | EvaMarco |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
