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
| 🍴 **Forks** | 777 |
| 🐞 **Open issues + PRs** | [465](https://github.com/tinacms/tinacms/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `cms` `nextjs` `react` `content-management-system` `tinacms` `markdown` `typescript` `tina` `forestry` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2019-07-23 |
| 📦 **Latest release** | [tinacms@3.15.4](https://github.com/tinacms/tinacms/releases/tag/tinacms%403.15.4) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 930.3 MB |
| 🌐 **Website** | https://tina.io |

## 📦 Recent releases

### [tinacms@3.15.4](https://github.com/tinacms/tinacms/releases/tag/tinacms%403.15.4)
<sub>2026-12-17 · yesterday</sub>

> **Patch Changes**
> - [#8150](https://github.com/tinacms/tinacms/pull/8150) [`e188f34`](https://github.com/tinacms/tinacms/commit/e188f346563b87ff2ba3ebafbe95e16a7737d31b) Thanks [@harley-j](https://github.com/harley-j)! - The editor no longer keeps a refresh token that works on its own, or an access token, in localStorage when signed in to TinaCloud. The stored refresh token only works together with a signing key that stays in this browser and cannot be exported, so a copy of localStorage does not work anywhere else. It does not protect against script running on the editor page, which can still use the key while it runs there. Editing feels the same: after a reload the editor renews the session with one background request, without a redirect or a sign-in prompt. This takes effect once TinaCloud supports it; until then the editor behaves as before.
> - [#8149](https://github.com/tinacms/tinacms/pull/8149) [`bd74b86`](https://github.com/tinacms/tinacms/commit/bd74b863d83dfa624aef6cea626e1a29de6ac725) Thanks [@harley-j](https://github.com/harley-j)! - Editors are no longer signed out when TinaCloud is briefly unavailable during a session refresh. The editor now sends one refresh request at a time instead of one for every waiting request, and keeps using a session that is still valid while TinaCloud is unavailable. The error shown at load now offers **Retry**, which checks the session again, alongside **Sign in again**. Signing out while a refresh is in flight now stays signed out. A custom auth provider can throw the new `SessionCheckUnavailableError` from `getUser` or `isAuthenticated` to get the same **Retry** when it cannot reach its own service.
> - [#8105](https://github.com/tinacms/tinacms/pull/8105) [`5bace2f`](https://github.com/tinacms/tinacms/commit/5bace2fa7fe74cb9c1bb79006c2246247a8baed5) Thanks [@kulesy](https://github.com/kulesy)! - Keep the TinaCloud login modal open with the Log in button busy while the browser redirects to sign in. Before, the modal closed and came back with an idle button until the sign-in page loaded. The site's `onLogin` hook no longer runs before the redirect without a token. It now runs once after the redirect login with the real token, and if it throws, the login is dropped and the error shows in the modal. `TinaCloudAuthProvider.authenticate()` now resolves to an internal marker on the redirect path, where it used to resolve to `undefined`.
> - [#8176](https://github.com/tinacms/tinacms/pull/8176) [`68326c7`](https://github.com/tinacms/tinacms/commit/68326c71348a94795dc2090db0df0df06fc843b4) Thanks [@kulesy](https://github.com/kulesy)! - Remove the old TinaCloud login popup. Logging in to TinaCloud now goes straight to the TinaCloud sign-in page and back, with no request to check which login to use first.
> - Updated dependencies [[`47c17ff`](https://github.com/tinacms/tinacms/commit/47c17ffe683894216b6029a98cacb694281adc9d)]:
> …

### [create-tina-app@2.2.5](https://github.com/tinacms/tinacms/releases/tag/create-tina-app%402.2.5)
<sub>2026-12-17 · yesterday</sub>

> **Patch Changes**
> - [#7960](https://github.com/tinacms/tinacms/pull/7960) [`b3d1976`](https://github.com/tinacms/tinacms/commit/b3d19763a9910de79ae5fb01f15c314e818f4b4f) Thanks [@dependabot](https://github.com/apps/dependabot)! - Bump `systeminformation` from 5.33.15 to 5.33.16.

### [@tinacms/web-components@0.2.4](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/web-components%400.2.4)
<sub>2026-12-17 · yesterday</sub>

> **Patch Changes**
> - Updated dependencies [[`47c17ff`](https://github.com/tinacms/tinacms/commit/47c17ffe683894216b6029a98cacb694281adc9d)]:
>   - @tinacms/bridge@0.4.0

### [@tinacms/scripts@1.6.5](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/scripts%401.6.5)
<sub>2026-12-17 · yesterday</sub>

> **Patch Changes**
> - [#8179](https://github.com/tinacms/tinacms/pull/8179) [`d3bba5a`](https://github.com/tinacms/tinacms/commit/d3bba5a8e11bcc6fd85c58c0fb54fe17464387e9) Thanks [@KahaMason](https://github.com/KahaMason)! - Bump `vite` to ^7.3.8 in `@tinacms/cli` and ^6.4.6 in `@tinacms/scripts`.

### [@tinacms/graphql@4.1.2](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/graphql%404.1.2)
<sub>2026-12-17 · yesterday</sub>

> **Patch Changes**
> - [#8170](https://github.com/tinacms/tinacms/pull/8170) [`922845a`](https://github.com/tinacms/tinacms/commit/922845aeaea4d2318ee893736107816863f22ff5) Thanks [@kulesy](https://github.com/kulesy)! - Bump `isomorphic-git` to ^1.38.8 in `@tinacms/graphql` and `minimatch` to ^11.0.10 in `@tinacms/cli`.
> - Updated dependencies []:
>   - @tinacms/mdx@2.4.2
>   - @tinacms/schema-tools@2.11.0

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [chore: use the latest SSW pull request template (#8189)](https://github.com/tinacms/tinacms/commit/9488985c38bd98d41fad733f2bbd0046747baead) | joshbermanssw |
| 2026-12-17 | [feat(v4): show a running upload batch in the corner while Media is cl…](https://github.com/tinacms/tinacms/commit/327b7ae0076bf7c8bf9ab200ac51a53ce998946f) | kulesy |
| 2026-12-17 | [Version Packages (#8181)](https://github.com/tinacms/tinacms/commit/31e32b049d9772bb5c34f60313fe105d0cb19f42) | release-bot-allow-prs-and-push[bot] |
| 2026-12-17 | [chore(deps): update vite (#8179)](https://github.com/tinacms/tinacms/commit/d3bba5a8e11bcc6fd85c58c0fb54fe17464387e9) | KahaMason |
| 2026-12-17 | [fix(ci): remove the v4 changesets that stop npm publishing and fail P…](https://github.com/tinacms/tinacms/commit/3ba1d1489bb4f7267ddebdafbc543dc83f9f9a62) | kulesy |
| 2026-12-16 | [fix: remove the old TinaCloud login popup (#8176)](https://github.com/tinacms/tinacms/commit/68326c71348a94795dc2090db0df0df06fc843b4) | kulesy |
| 2026-12-16 | [chore(deps): bump astro to 7.5.1 and Node to 22.24.0 (#8175)](https://github.com/tinacms/tinacms/commit/64e331575261de6ff1114d7a09ea9dcba4941a44) | kulesy |
| 2026-12-16 | [feat(v4): show Save to new branch progress in a corner card (#8123)](https://github.com/tinacms/tinacms/commit/f9362aa043b21a34470f2b12fa42fb93a3f3e5aa) | joshbermanssw |
| 2026-12-16 | [fix(v4): keep a non-string value in a rich-text field on save (#8152)](https://github.com/tinacms/tinacms/commit/b3cf02505464b427a2a0d3172d6e30fbeae673df) | joshbermanssw |
| 2026-12-16 | [feat(v4): serve MCP from a server segment route (#8117)](https://github.com/tinacms/tinacms/commit/328f1bce136abb25b25defa23bd6e1e6462b9d03) | joshbermanssw |

[See all commits ↗](https://github.com/tinacms/tinacms/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tinacms/tinacms.git
```
