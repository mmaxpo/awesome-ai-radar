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
| 🐞 **Open issues + PRs** | [501](https://github.com/tinacms/tinacms/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `cms` `nextjs` `react` `content-management-system` `tinacms` `markdown` `typescript` `tina` `forestry` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2019-07-23 |
| 📦 **Latest release** | [next-tinacms-cloudinary@27.0.7](https://github.com/tinacms/tinacms/releases/tag/next-tinacms-cloudinary%4027.0.7) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 934.2 MB |
| 🌐 **Website** | https://tina.io |

## 📦 Recent releases

### [next-tinacms-cloudinary@27.0.7](https://github.com/tinacms/tinacms/releases/tag/next-tinacms-cloudinary%4027.0.7)
<sub>2026-12-29 · today</sub>

> **Patch Changes**
> - [`ba7c466`](https://github.com/tinacms/tinacms/commit/ba7c466db4fd4c3412e084bb0b5df292b286558f) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Tidy the output when listing Cloudinary media fails.

### [@tinacms/schema-tools@2.11.1](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/schema-tools%402.11.1)
<sub>2026-12-29 · today</sub>

> **Patch Changes**
> - [#8202](https://github.com/tinacms/tinacms/pull/8202) [`9f2e501`](https://github.com/tinacms/tinacms/commit/9f2e501feec20c195e7f54fe746d406a714c5249) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Add `loadTinaLock` to read v3 and v4 locks and `buildV4GraphQL` to build an indexable schema from v4 collections.
>   Use the new `needsSchemaBuild` export to detect locks that require schema generation before calling `loadTinaLock`.
>   For both v3 and v4 projects, omit empty filter types and unsupported rich-text list filters. Read and save datetime and rich-text lists item by item, preserve cleared optional lists as `null`, and reject explicit `null` for required datetime lists. Normalize datetime list entries to UTC and skip null entries when filtering.
>   Reference lists can target templated collections. Partial updates to templated documents preserve omitted rich-text lists.
>   V4 lists keep their stored values when omitted from an update. Required lists reject empty arrays, and scalar and reference lists respect required item validators.
> …

### [@tinacms/mdx@2.4.3](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/mdx%402.4.3)
<sub>2026-12-29 · today</sub>

> **Patch Changes**
> - [#8194](https://github.com/tinacms/tinacms/pull/8194) [`08a287d`](https://github.com/tinacms/tinacms/commit/08a287d63b011edd4bc63675af13542ea455fbd8) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Preserve rich-text embeds and shortcodes when saving MDX. When an embed cannot be edited safely, Tina keeps the original source and identifies the affected embed.
> - Updated dependencies [[`9f2e501`](https://github.com/tinacms/tinacms/commit/9f2e501feec20c195e7f54fe746d406a714c5249)]:
>   - @tinacms/schema-tools@2.11.1

### [@tinacms/graphql@4.2.0](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/graphql%404.2.0)
<sub>2026-12-29 · today</sub>

> **Minor Changes**
> - [#8202](https://github.com/tinacms/tinacms/pull/8202) [`9f2e501`](https://github.com/tinacms/tinacms/commit/9f2e501feec20c195e7f54fe746d406a714c5249) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Add `loadTinaLock` to read v3 and v4 locks and `buildV4GraphQL` to build an indexable schema from v4 collections.
>   Use the new `needsSchemaBuild` export to detect locks that require schema generation before calling `loadTinaLock`.
>   For both v3 and v4 projects, omit empty filter types and unsupported rich-text list filters. Read and save datetime and rich-text lists item by item, preserve cleared optional lists as `null`, and reject explicit `null` for required datetime lists. Normalize datetime list entries to UTC and skip null entries when filtering.
>   Reference lists can target templated collections. Partial updates to templated documents preserve omitted rich-text lists.
>   V4 lists keep their stored values when omitted from an update. Required lists reject empty arrays, and scalar and reference lists respect required item validators.
> …

### [create-tina-app@2.2.6](https://github.com/tinacms/tinacms/releases/tag/create-tina-app%402.2.6)
<sub>2026-12-21 · 7d ago</sub>

> **Patch Changes**
> - [#8195](https://github.com/tinacms/tinacms/pull/8195) [`4135c5b`](https://github.com/tinacms/tinacms/commit/4135c5b8a655b3cf6c8e29581aff9473bbfbcf1d) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Add the `TinaDocs (Astro)` starter (`--template tina-docs-astro`). Also keep the chosen theme when scaffolding a TinaDocs starter, and drop a starter's `packageManager` field when you pick a different package manager.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Version Packages (#8203)](https://github.com/tinacms/tinacms/commit/fbb4f06be46980019ce0088271efd46a529b5f57) | release-bot-allow-prs-and-push[bot] |
| 2026-12-29 | [Merge commit from fork](https://github.com/tinacms/tinacms/commit/ba7c466db4fd4c3412e084bb0b5df292b286558f) | joshbermanssw |
| 2026-12-29 | [docs(v4): make the standalone field examples parse (#8260)](https://github.com/tinacms/tinacms/commit/7fba62d0b59011b2c00e1de30bba0812d3eb2f8a) | joshbermanssw |
| 2026-12-29 | [fix(graphql): read v3 millisecond date filters and keep body sort ord…](https://github.com/tinacms/tinacms/commit/03c2e6e8d1868da4db4462307e09b8d1a13cc06c) | joshbermanssw |
| 2026-12-29 | [feat(v4): write every field as a plain object (#8220)](https://github.com/tinacms/tinacms/commit/768d254c6da8f70b06e53b37c4da2e6127bb6b4b) | joshbermanssw |
| 2026-12-29 | [feat(graphql): read v3 and v4 Tina locks for indexing (#8202)](https://github.com/tinacms/tinacms/commit/9f2e501feec20c195e7f54fe746d406a714c5249) | joshbermanssw |
| 2026-12-29 | [fix(v4): make tinacms codegen work after tinacms init (#8219)](https://github.com/tinacms/tinacms/commit/f653d92d815b346a730c91709a1f3446168ac766) | joshbermanssw |
| 2026-12-28 | [fix(v4): keep all of a Markdown body that starts with --- (#8213)](https://github.com/tinacms/tinacms/commit/66648e118887f912f554adc298c9b636ae260edf) | joshbermanssw |
| 2026-12-28 | [test(mdx): give the prettier snapshot test 30 seconds (#8222)](https://github.com/tinacms/tinacms/commit/df89f3181fa243797b513d1e82d2a849fdde69ed) | joshbermanssw |
| 2026-12-24 | [chore(v4): fail lint on unused imports in @tinacms/tinacms (#8221)](https://github.com/tinacms/tinacms/commit/d242c7346292f90f89521a81e723608b656e3c9e) | wicksipedia |

[See all commits ↗](https://github.com/tinacms/tinacms/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tinacms/tinacms.git
```
