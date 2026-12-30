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
| 🐞 **Open issues + PRs** | [502](https://github.com/tinacms/tinacms/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `cms` `nextjs` `react` `content-management-system` `tinacms` `markdown` `typescript` `tina` `forestry` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2019-07-23 |
| 📦 **Latest release** | [next-tinacms-cloudinary@27.0.7](https://github.com/tinacms/tinacms/releases/tag/next-tinacms-cloudinary%4027.0.7) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 933.0 MB |
| 🌐 **Website** | https://tina.io |

## 📦 Recent releases

### [next-tinacms-cloudinary@27.0.7](https://github.com/tinacms/tinacms/releases/tag/next-tinacms-cloudinary%4027.0.7)
<sub>2026-12-29 · yesterday</sub>

> **Patch Changes**
> - [`ba7c466`](https://github.com/tinacms/tinacms/commit/ba7c466db4fd4c3412e084bb0b5df292b286558f) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Tidy the output when listing Cloudinary media fails.
> **Security**
> This release fixes a security issue: the Cloudinary API secret could be written to server logs when listing media failed. See [GHSA-9g9g-2pxq-cwcg](https://github.com/tinacms/tinacms/security/advisories/GHSA-9g9g-2pxq-cwcg) for the affected versions and what to do.

### [@tinacms/schema-tools@2.11.1](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/schema-tools%402.11.1)
<sub>2026-12-29 · yesterday</sub>

> **Patch Changes**
> - [#8202](https://github.com/tinacms/tinacms/pull/8202) [`9f2e501`](https://github.com/tinacms/tinacms/commit/9f2e501feec20c195e7f54fe746d406a714c5249) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Add `loadTinaLock` to read v3 and v4 locks and `buildV4GraphQL` to build an indexable schema from v4 collections.
>   Use the new `needsSchemaBuild` export to detect locks that require schema generation before calling `loadTinaLock`.
>   For both v3 and v4 projects, omit empty filter types and unsupported rich-text list filters. Read and save datetime and rich-text lists item by item, preserve cleared optional lists as `null`, and reject explicit `null` for required datetime lists. Normalize datetime list entries to UTC and skip null entries when filtering.
>   Reference lists can target templated collections. Partial updates to templated documents preserve omitted rich-text lists.
>   V4 lists keep their stored values when omitted from an update. Required lists reject empty arrays, and scalar and reference lists respect required item validators.
> …

### [@tinacms/mdx@2.4.3](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/mdx%402.4.3)
<sub>2026-12-29 · yesterday</sub>

> **Patch Changes**
> - [#8194](https://github.com/tinacms/tinacms/pull/8194) [`08a287d`](https://github.com/tinacms/tinacms/commit/08a287d63b011edd4bc63675af13542ea455fbd8) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Preserve rich-text embeds and shortcodes when saving MDX. When an embed cannot be edited safely, Tina keeps the original source and identifies the affected embed.
> - Updated dependencies [[`9f2e501`](https://github.com/tinacms/tinacms/commit/9f2e501feec20c195e7f54fe746d406a714c5249)]:
>   - @tinacms/schema-tools@2.11.1

### [@tinacms/graphql@4.2.0](https://github.com/tinacms/tinacms/releases/tag/%40tinacms/graphql%404.2.0)
<sub>2026-12-29 · yesterday</sub>

> **Minor Changes**
> - [#8202](https://github.com/tinacms/tinacms/pull/8202) [`9f2e501`](https://github.com/tinacms/tinacms/commit/9f2e501feec20c195e7f54fe746d406a714c5249) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Add `loadTinaLock` to read v3 and v4 locks and `buildV4GraphQL` to build an indexable schema from v4 collections.
>   Use the new `needsSchemaBuild` export to detect locks that require schema generation before calling `loadTinaLock`.
>   For both v3 and v4 projects, omit empty filter types and unsupported rich-text list filters. Read and save datetime and rich-text lists item by item, preserve cleared optional lists as `null`, and reject explicit `null` for required datetime lists. Normalize datetime list entries to UTC and skip null entries when filtering.
>   Reference lists can target templated collections. Partial updates to templated documents preserve omitted rich-text lists.
>   V4 lists keep their stored values when omitted from an update. Required lists reject empty arrays, and scalar and reference lists respect required item validators.
> …

### [create-tina-app@2.2.6](https://github.com/tinacms/tinacms/releases/tag/create-tina-app%402.2.6)
<sub>2026-12-21 · 8d ago</sub>

> **Patch Changes**
> - [#8195](https://github.com/tinacms/tinacms/pull/8195) [`4135c5b`](https://github.com/tinacms/tinacms/commit/4135c5b8a655b3cf6c8e29581aff9473bbfbcf1d) Thanks [@joshbermanssw](https://github.com/joshbermanssw)! - Add the `TinaDocs (Astro)` starter (`--template tina-docs-astro`). Also keep the chosen theme when scaffolding a TinaDocs starter, and drop a starter's `packageManager` field when you pick a different package manager.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(next-tinacms-dos): keep non-English filenames on upload (#8226)](https://github.com/tinacms/tinacms/commit/bb480dc5a83698e76da154c65d970c8544f1c74a) | joshbermanssw |
| 2026-12-30 | [fix(media): open S3 and DigitalOcean folders whose name has &, + or #…](https://github.com/tinacms/tinacms/commit/c08e326d2cb09fc8b5df874f2b1cf768952e1d86) | joshbermanssw |
| 2026-12-30 | [feat(v4): convert a v3 Tina config and collections with tinacms codem…](https://github.com/tinacms/tinacms/commit/ab23c588e9074a12ac8933e0a3f8e7d69be72751) | joshbermanssw |
| 2026-12-30 | [fix(media): delete the S3 file that was uploaded (#8236)](https://github.com/tinacms/tinacms/commit/feb1a2794667ac41b71a4beafb795d99b94b6dce) | joshbermanssw |
| 2026-12-29 | [Version Packages (#8203)](https://github.com/tinacms/tinacms/commit/fbb4f06be46980019ce0088271efd46a529b5f57) | release-bot-allow-prs-and-push[bot] |
| 2026-12-29 | [Merge commit from fork](https://github.com/tinacms/tinacms/commit/ba7c466db4fd4c3412e084bb0b5df292b286558f) | joshbermanssw |
| 2026-12-29 | [docs(v4): make the standalone field examples parse (#8260)](https://github.com/tinacms/tinacms/commit/7fba62d0b59011b2c00e1de30bba0812d3eb2f8a) | joshbermanssw |
| 2026-12-29 | [fix(graphql): read v3 millisecond date filters and keep body sort ord…](https://github.com/tinacms/tinacms/commit/03c2e6e8d1868da4db4462307e09b8d1a13cc06c) | joshbermanssw |
| 2026-12-29 | [feat(v4): write every field as a plain object (#8220)](https://github.com/tinacms/tinacms/commit/768d254c6da8f70b06e53b37c4da2e6127bb6b4b) | joshbermanssw |
| 2026-12-29 | [feat(graphql): read v3 and v4 Tina locks for indexing (#8202)](https://github.com/tinacms/tinacms/commit/9f2e501feec20c195e7f54fe746d406a714c5249) | joshbermanssw |

[See all commits ↗](https://github.com/tinacms/tinacms/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tinacms/tinacms.git
```
