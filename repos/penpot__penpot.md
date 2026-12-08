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
| ⭐ **Stars** | 63.3k |
| 🍴 **Forks** | 4.5k |
| 🐞 **Open issues + PRs** | [882](https://github.com/penpot/penpot/issues) |
| 💻 **Languages** | Clojure 77% · Rust 6% · TypeScript 5% · JavaScript 5% · SCSS 3% |
| 📜 **License** | MPL-2.0 |
| 🏷 **Topics** | `ux-design` `ux-experience` `prototyping` `clojure` `clojurescript` `ui` `design` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2015-12-29 |
| 📦 **Latest release** | [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5) — 2026-11-24 |
| 🌿 **Default branch** | `develop` |
| 💾 **Size** | 442.2 MB |
| 🌐 **Website** | https://penpot.app |

## 📦 Recent releases

### [2.19.5](https://github.com/penpot/penpot/releases/tag/2.19.5)
<sub>2026-11-24 · 14d ago</sub>

> **:bug: Bugs fixed**
> - Revert [#13165](https://github.com/penpot/penpot/issues/13165), because it causes more regression, the issue is already correctly fixed on the upcoming 2.20.0

### [2.19.4](https://github.com/penpot/penpot/releases/tag/2.19.4)
<sub>2026-11-23 · 15d ago</sub>

> **:bug: Bugs fixed**
> - Fix importing large `.penpot` files in Chrome [#13165](https://github.com/penpot/penpot/issues/13165) (PR: [#13183](https://github.com/penpot/penpot/pull/13183))

### [2.19.3](https://github.com/penpot/penpot/releases/tag/2.19.3)
<sub>2026-11-18 · 20d ago</sub>

> No changes for 2.19.3 according to CHANGES.md

### [2.19.2](https://github.com/penpot/penpot/releases/tag/2.19.2)
<sub>2026-11-16 · 22d ago</sub>

> **:bug: Bugs fixed**
> - Fix referential integrity error when copying component variants with nested components across libraries and teams [#10704](https://github.com/penpot/penpot/issues/10704) (PR: [#12928](https://github.com/penpot/penpot/pull/12928))
> - Fix migration 0033 inserting nil shape entries for dangling child references that blocked file opening [#12936](https://github.com/penpot/penpot/issues/12936) (PR: [#12979](https://github.com/penpot/penpot/pull/12979))
> - Fix switching a variant and adding a component instance taking over 10 seconds in files with many token-styled shapes [#13019](https://github.com/penpot/penpot/issues/13019) (PR: [#13021](https://github.com/penpot/penpot/pull/13021))
> - Fix autosave failing after uploading an SVG as a component in the assets panel, and on other mains named unlike their component [#12773](https://github.com/penpot/penpot/issues/12773) (PR: [#12794](https://github.com/penpot/penpot/pull/12794))
> - Fix `enable-oidc-registration` not working when password login is disabled [#12964](https://github.com/penpot/penpot/issues/12964) (PR: [#12974](https://github.com/penpot/penpot/pull/12974))
> …

### [2.19.1](https://github.com/penpot/penpot/releases/tag/2.19.1)
<sub>2026-11-11 · 27d ago</sub>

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
| 2026-12-08 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/2ee01ced9f76849cf9d6295570ce664e9142a5b8) | niwinz |
| 2026-12-07 | [:zap: Don't traverse entire page when updating selection index (#13595)](https://github.com/penpot/penpot/commit/d31e951739e2a1d084dc4202d260a7a904584ea5) | lukel97 |
| 2026-12-07 | [:sparkles: Give HTTP error reports stable per-cluster hints (#13604)](https://github.com/penpot/penpot/commit/4e02ea48c5ab01d6da4100cf392f007f45db50aa) | niwinz |
| 2026-12-07 | [:sparkles: Keep script output plain and fix create-pr detection (#13599)](https://github.com/penpot/penpot/commit/7dfefc166c38fb42c35d6e5f3d1fcf0b3a79335c) | niwinz |
| 2026-12-07 | [Merge remote-tracking branch 'origin/staging' into develop](https://github.com/penpot/penpot/commit/58c4a1eeed2990929ea8927bf2cc731ca22267a6) | niwinz |
| 2026-12-06 | [:books: Decouple skills from local directory paths](https://github.com/penpot/penpot/commit/c896199170ea4b66d1de6c428416fd0600a16977) | niwinz |
| 2026-12-06 | [:bug: Default missing file version in v3 binfile imports (#13578)](https://github.com/penpot/penpot/commit/cb4173e92c0e18c73fe86148170a2e44910af52a) | niwinz |
| 2026-12-06 | [:bug: Downgrade transient Nexus audit failures to warnings (#13579)](https://github.com/penpot/penpot/commit/3ec24a8404a6fd82715d14082de4e9e91cd31dfe) | niwinz |
| 2026-12-06 | [:boom: Align deletion audit event object IDs (#13580)](https://github.com/penpot/penpot/commit/3df97800c9d5736139985f996899f0b794a14381) | niwinz |
| 2026-12-06 | [:books: Allow explicit push requests in agent instructions](https://github.com/penpot/penpot/commit/fc268fe20a3485cb89f351dc1028f0815d3c9737) | niwinz |

[See all commits ↗](https://github.com/penpot/penpot/commits)

## ⬇️ Get it

```bash
git clone https://github.com/penpot/penpot.git
```
