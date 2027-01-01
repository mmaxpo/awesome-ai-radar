# openai/openai-python

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/openai/openai-python)

> The official Python library for the OpenAI API

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔌 MCP & SDKs |
| **Project** | — |
| **Why it's worth a look** | Official OpenAI Python library |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 32.5k |
| 🍴 **Forks** | 5.3k |
| 🐞 **Open issues + PRs** | [101](https://github.com/openai/openai-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `openai` `python` |
| 🕒 **Last activity** | 2026-12-30 (yesterday) |
| 📅 **Created** | 2020-10-25 |
| 📦 **Latest release** | [v3.77.0](https://github.com/openai/openai-python/releases/tag/v3.77.0) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 32.5 MB |
| 🌐 **Website** | https://pypi.org/project/openai/ |

## 📦 Recent releases

### [v3.77.0](https://github.com/openai/openai-python/releases/tag/v3.77.0)
<sub>2026-12-30 · yesterday</sub>

> **[3.77.0](https://github.com/openai/openai-python/compare/v3.76.1...v3.77.0) (2026-12-29)**
> **Compatibility notes**
> * **Video inputs.** In stable and beta Responses requests, omit `prompt_cache_breakpoint` when you do not need it. The field remains optional, but type checkers now reject an explicit `None`.
> * **Model pagination.** On a Models page, `next_page_info()` still returns `None` for compatibility. Use `next_page_info(include_cursor=True)` to inspect the next request or `has_next_page()` to check for more results. Both clients support these methods.
> **Features**
> * **Models.** List models with cursor pagination and automatic iteration. Use `after`, `limit`, and `order` to control the results. ([#4546](https://github.com/openai/openai-python/issues/4546)) ([0804861](https://github.com/openai/openai-python/commit/0804861b046b819b56c0ad619a0db4ca06c7a235))
> …

### [v3.76.1](https://github.com/openai/openai-python/releases/tag/v3.76.1)
<sub>2026-12-23 · 9d ago</sub>

> **[3.76.1](https://github.com/openai/openai-python/compare/v3.76.0...v3.76.1) (2026-12-23)**
> **Bug Fixes**
> * **api:** remove source fields from project rate limits ([#4549](https://github.com/openai/openai-python/issues/4549)) ([bd0b6f5](https://github.com/openai/openai-python/commit/bd0b6f51b859466393fbefa0a4ec46d689efd795))

### [v3.76.0](https://github.com/openai/openai-python/releases/tag/v3.76.0)
<sub>2026-12-23 · 9d ago</sub>

> **[3.76.0](https://github.com/openai/openai-python/compare/v3.75.0...v3.76.0) (2026-12-23)**
> **Features**
> * **api:** show which project rate limits inherit organization defaults ([#4547](https://github.com/openai/openai-python/issues/4547)) ([11629a3](https://github.com/openai/openai-python/commit/11629a3033f0bbaaf8249eccd5c2a6c0be7eaab7))

### [v3.75.0](https://github.com/openai/openai-python/releases/tag/v3.75.0)
<sub>2026-12-22 · 9d ago</sub>

> **[3.75.0](https://github.com/openai/openai-python/compare/v3.74.1...v3.75.0) (2026-12-22)**
> **Features**
> * **api:** add model family and API source cost filters ([#4434](https://github.com/openai/openai-python/issues/4434)) ([0f1856b](https://github.com/openai/openai-python/commit/0f1856bcae86860967a1025f242cc92c9aae57e5))
> * **api:** support image edits by saved request ID or image reference ([#4543](https://github.com/openai/openai-python/issues/4543)) ([309c255](https://github.com/openai/openai-python/commit/309c25535c453c73124d7e5fa7e1cd10e0ebe759))
> * **embeddings:** share verified billing pauses across async workers ([#4528](https://github.com/openai/openai-python/issues/4528)) ([16c8f48](https://github.com/openai/openai-python/commit/16c8f487853b7a69793ac5ab35104e3178a24d73))
> * **examples:** pace Responses workers sharing rate limits ([#4512](https://github.com/openai/openai-python/issues/4512)) ([f1bed0b](https://github.com/openai/openai-python/commit/f1bed0b29f822c69cb6a915856440b3c64ad69cc))
> …

### [v3.74.1](https://github.com/openai/openai-python/releases/tag/v3.74.1)
<sub>2026-12-18 · 13d ago</sub>

> **[3.74.1](https://github.com/openai/openai-python/compare/v3.74.0...v3.74.1) (2026-12-18)**
> **Performance Improvements**
> * avoid copying growing text while draining Responses streams ([#4495](https://github.com/openai/openai-python/issues/4495)) ([0512170](https://github.com/openai/openai-python/commit/0512170184dd7b40a053c1330949388dbce9fd60))
> * avoid copying unused initial WebSocket metadata ([#4501](https://github.com/openai/openai-python/issues/4501)) ([a142b53](https://github.com/openai/openai-python/commit/a142b53ef29695e4023ef15cf723e4445c664660))
> * avoid importing NumPy for the first embedding ([#4484](https://github.com/openai/openai-python/issues/4484)) ([6928eb8](https://github.com/openai/openai-python/commit/6928eb862bbf72d956b9912ca0359971cfb4d262))
> * consider the combined size of inline images ([#4498](https://github.com/openai/openai-python/issues/4498)) ([644a9c1](https://github.com/openai/openai-python/commit/644a9c12bff29fd8e9ce8815b0fa24c02689eb0a))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [chore(api): clarify PDF uploads and file expiration (#4596)](https://github.com/openai/openai-python/commit/3b72e6a13e23e746405fd3fe0b30746cda2c5532) | jbeckwith-oai |
| 2026-12-30 | [release: 3.77.0 (#4552)](https://github.com/openai/openai-python/commit/c1ee46e954813e38003f6c892360dd2b61a9c257) | openai-sdks[bot] |
| 2026-12-29 | [chore(api): separate fresh and saved image edit examples (#4584)](https://github.com/openai/openai-python/commit/bf69c6d0b4cd2891da381c2caff3f16048f998b3) | jbeckwith-oai |
| 2026-12-29 | [chore(api): clarify PDF uploads and audio translation inputs (#4583)](https://github.com/openai/openai-python/commit/a44f21b02af2982727e5fa7b58f3be820e58115c) | jbeckwith-oai |
| 2026-12-28 | [chore(deps): bump the python-maintenance group with 4 updates (#4569)](https://github.com/openai/openai-python/commit/253c13aa809269857f2f6f9164fe005b1d9b43a8) | dependabot[bot] |
| 2026-12-28 | [chore(deps): bump openai/codex-action from 1.15 to 1.16 (#4571)](https://github.com/openai/openai-python/commit/8aa5ecc547e5d3f563d6b22669265d17ac2541a4) | dependabot[bot] |
| 2026-12-28 | [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.…](https://github.com/openai/openai-python/commit/20a36d638384db3e4fdb7fb0fd870d06a802a6c2) | dependabot[bot] |
| 2026-12-28 | [chore(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0…](https://github.com/openai/openai-python/commit/0474c8fc18f136d0a34be627e10d9637733a651e) | dependabot[bot] |
| 2026-12-28 | [chore(deps): bump the codeql group with 2 updates (#4570)](https://github.com/openai/openai-python/commit/afa7ba95353001646332e3aca6c9bcc0073951ea) | dependabot[bot] |
| 2026-12-27 | [feat(api): expand model listing, agent, media, and admin APIs (#4546)](https://github.com/openai/openai-python/commit/0804861b046b819b56c0ad619a0db4ca06c7a235) | dpiet-oai |

[See all commits ↗](https://github.com/openai/openai-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-python.git
```
