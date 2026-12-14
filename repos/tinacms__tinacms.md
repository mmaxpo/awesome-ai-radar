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
| 🐞 **Open issues + PRs** | [479](https://github.com/tinacms/tinacms/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `cms` `nextjs` `react` `content-management-system` `tinacms` `markdown` `typescript` `tina` `forestry` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2019-07-23 |
| 📦 **Latest release** | [tinacms@3.15.2](https://github.com/tinacms/tinacms/releases/tag/tinacms%403.15.2) — 2026-11-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 929.0 MB |
| 🌐 **Website** | https://tina.io |

## 📦 Recent releases

### [tinacms@3.15.2](https://github.com/tinacms/tinacms/releases/tag/tinacms%403.15.2)
<sub>2026-11-09 · 1mo ago</sub>

> **Patch Changes**
> - [#7994](https://github.com/tinacms/tinacms/pull/7994) [`c91c528`](https://github.com/tinacms/tinacms/commit/c91c528f51171ee8a5955831738c2ece5ef8bed2) Thanks [@Tyagiquamar](https://github.com/Tyagiquamar)! - Focus the reference field combobox when visual editing selects it. The reference field ignored `experimental_focusIntent`, so clicking a reference in the preview opened the sidebar without focusing anything.

### [@tinacms/cli@4.0.5](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/cli%404.0.5)
<sub>2026-11-09 · 1mo ago</sub>

> **Patch Changes**
> - [#8019](https://github.com/tinacms/tinacms/pull/8019) [`a547b2f`](https://github.com/tinacms/tinacms/commit/a547b2f77b2b4807a4d4fb5feb1a9ecb73c046d1) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Cap Rollup's `maxParallelFileOps` at 100 in the production admin build, so `tinacms build` no longer fails with `EMFILE: too many open files` on hosts with a 1024 open-file limit, such as Cloudflare Workers Builds.
> - [#7966](https://github.com/tinacms/tinacms/pull/7966) [`96196d6`](https://github.com/tinacms/tinacms/commit/96196d6056bb61571088a3ca63680b4c2e2d12e8) Thanks [@Spence1115](https://github.com/Spence1115)! - Move `@graphql-tools/load` to 8.1.21 and `@graphql-tools/graphql-file-loader` to 8.1.24, so the CLI no longer pulls in `@graphql-tools/utils` 9.2.1, which is affected by GHSA-7mx3-vvmw-hjmv (prototype pollution in `mergeDeep`).
> - Updated dependencies [[`c91c528`](https://github.com/tinacms/tinacms/commit/c91c528f51171ee8a5955831738c2ece5ef8bed2)]:
>   - tinacms@3.15.2

### [tinacms@3.15.1](https://github.com/tinacms/tinacms/releases/tag/tinacms%403.15.1)
<sub>2026-11-01 · 1mo ago</sub>

> **Patch Changes**
> - [`124567b`](https://github.com/tinacms/tinacms/commit/124567b2e75e0f00b8d040d096532d8c6176f08f) Thanks [@Tyagiquamar](https://github.com/Tyagiquamar)! - Fix empty, index-less active field group when clicking a tinaField targeting an object list with fields.
> - [#7923](https://github.com/tinacms/tinacms/pull/7923) [`a3d56c0`](https://github.com/tinacms/tinacms/commit/a3d56c0272f967b3f7d5bef2143ca12a1b9b17ed) Thanks [@RaphaelFakhri](https://github.com/RaphaelFakhri)! - Validate `required` on string list fields that use `ui.component: 'tags'`. The tags field plugin had no `validate` function, so a required tags field showed no "Required" error and the document saved with no tags. The field now reports "Required" when it holds no tags.
> - Updated dependencies [[`80502f8`](https://github.com/tinacms/tinacms/commit/80502f86b0224fb67ec05f0644db71bf5d38fde4), [`19285c6`](https://github.com/tinacms/tinacms/commit/19285c6deeee52c380e8b2fdeafedc9530dc0618)]:
>   - @tinacms/mdx@2.4.2

### [@tinacms/mdx@2.4.2](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/mdx%402.4.2)
<sub>2026-11-01 · 1mo ago</sub>

> **Patch Changes**
> - [#7951](https://github.com/tinacms/tinacms/pull/7951) [`80502f8`](https://github.com/tinacms/tinacms/commit/80502f86b0224fb67ec05f0644db71bf5d38fde4) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Fix saving a rich-text field that contains an empty bullet.
> - [#7958](https://github.com/tinacms/tinacms/pull/7958) [`19285c6`](https://github.com/tinacms/tinacms/commit/19285c6deeee52c380e8b2fdeafedc9530dc0618) Thanks [@wicksipedia](https://github.com/wicksipedia)! - Rich-text component values that contain a quote, backslash or newline now save and load back unchanged. Tina writes each value in a string, datetime, reference or image list as a JSON string literal. Values without those characters stay exactly as before.
>   Negative numbers and image lists on rich-text components now load back. Before, a negative number turned the block into invalid markdown, and an image list failed to load.
>   Number and boolean values must be real numbers or booleans. If one is not, the save fails with a message that names the field. If you clear a number field, Tina saves it as `null`. Tina drops a highlight colour that contains characters a CSS colour cannot have, and the text stays highlighted.

### [@tinacms/mdx@2.4.1](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/mdx%402.4.1)
<sub>2026-10-27 · 1mo ago</sub>

> **Patch Changes**
> - [#7319](https://github.com/tinacms/tinacms/pull/7319) [`40cf662`](https://github.com/tinacms/tinacms/commit/40cf6628da02f81bd0cb5994a3ed78b71cba699a) Thanks [@Osamaali313](https://github.com/Osamaali313)! - Fix a crash when parsing rich-text containing an `image` field with `list: true`. The image-list branch called `.split(',')` on the array returned by `extractScalar`, throwing `TypeError: values.split is not a function`; the error was wrapped as a parse failure, so the block became an `invalid_markdown` node (content dropped in the editor) or failed `tinacms build`. It now maps over the array like the other list field types.
> - [#7861](https://github.com/tinacms/tinacms/pull/7861) [`33bb5f3`](https://github.com/tinacms/tinacms/commit/33bb5f3a1e0c178fac0d9b8c8547fd0a2e4cee9d) Thanks [@Deea222](https://github.com/Deea222)! - A rich-text field holding two lists of the same kind in a row now reopens after it is saved. The MDX serializer separated such lists with an HTML comment (`<!---->`), which MDX does not allow, so the whole document fell back to raw text on the next load. It now switches the list marker instead: `*` then `-`, `1.` then `1)`. Files already saved with the comment are not rewritten; remove the `<!---->` line by hand once. Fixes #5238.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [fix(cli): stop duplicating used input and enum types in generated typ…](https://github.com/tinacms/tinacms/commit/e48d9256c496c316600428666fa78d38f1f74820) | Tyagiquamar |
| 2026-12-14 | [fix(tinacms): keep the login modal busy during the TinaCloud sign-in …](https://github.com/tinacms/tinacms/commit/5bace2fa7fe74cb9c1bb79006c2246247a8baed5) | kulesy |
| 2026-12-14 | [fix(v4): show a save hook's reject message to the editor (#8138)](https://github.com/tinacms/tinacms/commit/f664a860a5c9b13b6758608bbaa8f9b8c7e324d4) | isaaclombardssw |
| 2026-12-14 | [fix(v4): tell referrers apart in the delete confirm (#8136)](https://github.com/tinacms/tinacms/commit/ad34a74090635ee77412de7028db2e5988be215c) | isaaclombardssw |
| 2026-12-14 | [chore(deps): bump cross-spawn from 7.0.6 to 7.1.1 (#8141)](https://github.com/tinacms/tinacms/commit/1af2d0d4b9703981e7d03938005d8005864f1edb) | dependabot[bot] |
| 2026-12-14 | [feat(bridge): shared server helpers for framework adapters (#8017)](https://github.com/tinacms/tinacms/commit/47c17ffe683894216b6029a98cacb694281adc9d) | abafdez |
| 2026-12-14 | [chore(deps): bump minimatch from 5.1.9 to 6.2.2 (#8078)](https://github.com/tinacms/tinacms/commit/a06594f56631e4622595beaffacd0417630a2fd3) | dependabot[bot] |
| 2026-12-14 | [chore(deps): bump dompurify from 3.4.17 to 3.5.0 (#8132)](https://github.com/tinacms/tinacms/commit/363e4ba4e9ac61b0e829b6286188e1a6b038e9b1) | dependabot[bot] |
| 2026-12-14 | [chore(deps): bump systeminformation from 5.33.15 to 5.33.16 (#7960)](https://github.com/tinacms/tinacms/commit/b3d19763a9910de79ae5fb01f15c314e818f4b4f) | dependabot[bot] |
| 2026-12-13 | [chore(deps): bump @astrojs/node from 11.1.7 to 11.1.12 (#8065)](https://github.com/tinacms/tinacms/commit/0494315e47dd1fe46ec71317029a09c71f2ada95) | dependabot[bot] |

[See all commits ↗](https://github.com/tinacms/tinacms/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tinacms/tinacms.git
```
