# tinacms/tinacms

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/tinacms/tinacms)

> TinaCMS is the leading open-source headless CMS that supports Markdown and Visual Editing. Your content is stored in your own GitHub repo 🦙 ❤️

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Open-source headless CMS on top of Git |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 13.9k |
| 🍴 **Forks** | 778 |
| 🐞 **Open issues + PRs** | [498](https://github.com/tinacms/tinacms/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `cms` `nextjs` `react` `content-management-system` `tinacms` `markdown` `typescript` `tina` `forestry` |
| 🕒 **Last activity** | 2026-12-25 (3d ago) |
| 📅 **Created** | 2019-07-23 |
| 📦 **Latest release** | [create-tina-app@2.2.6](https://github.com/tinacms/tinacms/releases/tag/create-tina-app%402.2.6) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 934.2 MB |
| 🌐 **Website** | https://tina.io |

## 📦 Recent releases

### [create-tina-app@2.2.6](https://github.com/tinacms/tinacms/releases/tag/create-tina-app%402.2.6)
<sub>2026-12-21 · 6d ago</sub>

> **Patch Changes**
> - [#8195](https://github.com/tinacms/tinacms/pull/8195) [`4135c5b`](https://github.com/tinacms/tinacms/commit/4135c5b8a655b3cf6c8e29581aff9473bbfbcf1d) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Add the `TinaDocs (Astro)` starter (`--template tina-docs-astro`). Also keep the chosen theme when scaffolding a TinaDocs starter, and drop a starter's `packageManager` field when you pick a different package manager.

### [tinacms@3.15.4](https://github.com/tinacms/tinacms/releases/tag/tinacms%403.15.4)
<sub>2026-12-17 · 11d ago</sub>

> **Patch Changes**
> - [#8150](https://github.com/tinacms/tinacms/pull/8150) [`e188f34`](https://github.com/tinacms/tinacms/commit/e188f346563b87ff2ba3ebafbe95e16a7737d31b) Thanks [@harley-j](https://github.com/harley-j)! - The editor no longer keeps a refresh token that works on its own, or an access token, in localStorage when signed in to TinaCloud. The stored refresh token only works together with a signing key that stays in this browser and cannot be exported, so a copy of localStorage does not work anywhere else. It does not protect against script running on the editor page, which can still use the key while it runs there. Editing feels the same: after a reload the editor renews the session with one background request, without a redirect or a sign-in prompt. This takes effect once TinaCloud supports it; until then the editor behaves as before.
> - [#8149](https://github.com/tinacms/tinacms/pull/8149) [`bd74b86`](https://github.com/tinacms/tinacms/commit/bd74b863d83dfa624aef6cea626e1a29de6ac725) Thanks [@harley-j](https://github.com/harley-j)! - Editors are no longer signed out when TinaCloud is briefly unavailable during a session refresh. The editor now sends one refresh request at a time instead of one for every waiting request, and keeps using a session that is still valid while TinaCloud is unavailable. The error shown at load now offers **Retry**, which checks the session again, alongside **Sign in again**. Signing out while a refresh is in flight now stays signed out. A custom auth provider can throw the new `SessionCheckUnavailableError` from `getUser` or `isAuthenticated` to get the same **Retry** when it cannot reach its own service.
> - [#8105](https://github.com/tinacms/tinacms/pull/8105) [`5bace2f`](https://github.com/tinacms/tinacms/commit/5bace2fa7fe74cb9c1bb79006c2246247a8baed5) Thanks [@kulesy](https://github.com/kulesy)! - Keep the TinaCloud login modal open with the Log in button busy while the browser redirects to sign in. Before, the modal closed and came back with an idle button until the sign-in page loaded. The site's `onLogin` hook no longer runs before the redirect without a token. It now runs once after the redirect login with the real token, and if it throws, the login is dropped and the error shows in the modal. `TinaCloudAuthProvider.authenticate()` now resolves to an internal marker on the redirect path, where it used to resolve to `undefined`.
> - [#8176](https://github.com/tinacms/tinacms/pull/8176) [`68326c7`](https://github.com/tinacms/tinacms/commit/68326c71348a94795dc2090db0df0df06fc843b4) Thanks [@kulesy](https://github.com/kulesy)! - Remove the old TinaCloud login popup. Logging in to TinaCloud now goes straight to the TinaCloud sign-in page and back, with no request to check which login to use first.
> - Updated dependencies [[`47c17ff`](https://github.com/tinacms/tinacms/commit/47c17ffe683894216b6029a98cacb694281adc9d)]:
> …

### [create-tina-app@2.2.5](https://github.com/tinacms/tinacms/releases/tag/create-tina-app%402.2.5)
<sub>2026-12-17 · 11d ago</sub>

> **Patch Changes**
> - [#7960](https://github.com/tinacms/tinacms/pull/7960) [`b3d1976`](https://github.com/tinacms/tinacms/commit/b3d19763a9910de79ae5fb01f15c314e818f4b4f) Thanks [@dependabot](https://github.com/apps/dependabot)! - Bump `systeminformation` from 5.33.15 to 5.33.16.

### [@tinacms/web-components@0.2.4](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/web-components%400.2.4)
<sub>2026-12-17 · 11d ago</sub>

> **Patch Changes**
> - Updated dependencies [[`47c17ff`](https://github.com/tinacms/tinacms/commit/47c17ffe683894216b6029a98cacb694281adc9d)]:
>   - @tinacms/bridge@0.4.0

### [@tinacms/scripts@1.6.5](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/scripts%401.6.5)
<sub>2026-12-17 · 11d ago</sub>

> **Patch Changes**
> - [#8179](https://github.com/tinacms/tinacms/pull/8179) [`d3bba5a`](https://github.com/tinacms/tinacms/commit/d3bba5a8e11bcc6fd85c58c0fb54fe17464387e9) Thanks [@KahaMason](https://github.com/KahaMason)! - Bump `vite` to ^7.3.8 in `@tinacms/cli` and ^6.4.6 in `@tinacms/scripts`.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [chore(v4): fail lint on unused imports in @tinacms/tinacms (#8221)](https://github.com/tinacms/tinacms/commit/d242c7346292f90f89521a81e723608b656e3c9e) | wicksipedia |
| 2026-12-23 | [docs: name the public docs repo in AGENTS.md (#8200)](https://github.com/tinacms/tinacms/commit/8e65769212487c9557b2bcfb271edbccb617729b) | kulesy |
| 2026-12-22 | [feat(v4): create a new document from the collection table (#8129)](https://github.com/tinacms/tinacms/commit/04183e5dc4d1b9aedd78dbf36dbc5578a5374d2f) | joshbermanssw |
| 2026-12-22 | [feat(v4): choose per field whether nested content opens in place (#8201)](https://github.com/tinacms/tinacms/commit/66b3d4109244d87b3d422e7b237d3f9a7b7e2705) | joshbermanssw |
| 2026-12-22 | [test(v4): fix the flaky save toast test (#8198)](https://github.com/tinacms/tinacms/commit/07af1a40d84fd804bc70c30475f486ee05085049) | joshbermanssw |
| 2026-12-21 | [fix(mdx): preserve rich-text embeds when editing surrounding content …](https://github.com/tinacms/tinacms/commit/08a287d63b011edd4bc63675af13542ea455fbd8) | joshbermanssw |
| 2026-12-21 | [test(v4): make the save-failed Retry tests independent of machine spe…](https://github.com/tinacms/tinacms/commit/4a52f7c66ebead94cbc77af235eb38630e9837eb) | joshbermanssw |
| 2026-12-21 | [Version Packages (#8196)](https://github.com/tinacms/tinacms/commit/ac3c6a74aff9c99e4525237e6692a8893222853f) | release-bot-allow-prs-and-push[bot] |
| 2026-12-21 | [feat(create-tina-app): add the TinaDocs Astro starter (#8195)](https://github.com/tinacms/tinacms/commit/4135c5b8a655b3cf6c8e29581aff9473bbfbcf1d) | joshbermanssw |
| 2026-12-20 | [fix(v4): hold absent object fields as skeletons to prevent list-item …](https://github.com/tinacms/tinacms/commit/ce9a943c43d7c92089baf93acda204b573c775a5) | joshbermanssw |

[See all commits ↗](https://github.com/tinacms/tinacms/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tinacms/tinacms.git
```
