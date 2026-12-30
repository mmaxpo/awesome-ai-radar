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
| 🍴 **Forks** | 5.2k |
| 🐞 **Open issues + PRs** | [97](https://github.com/openai/openai-python/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `openai` `python` |
| 🕒 **Last activity** | 2026-12-29 (yesterday) |
| 📅 **Created** | 2020-10-25 |
| 📦 **Latest release** | [v3.76.1](https://github.com/openai/openai-python/releases/tag/v3.76.1) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 34.5 MB |
| 🌐 **Website** | https://pypi.org/project/openai/ |

## 📦 Recent releases

### [v3.76.1](https://github.com/openai/openai-python/releases/tag/v3.76.1)
<sub>2026-12-23 · 7d ago</sub>

> **[3.76.1](https://github.com/openai/openai-python/compare/v3.76.0...v3.76.1) (2026-12-23)**
> **Bug Fixes**
> * **api:** remove source fields from project rate limits ([#4549](https://github.com/openai/openai-python/issues/4549)) ([bd0b6f5](https://github.com/openai/openai-python/commit/bd0b6f51b859466393fbefa0a4ec46d689efd795))

### [v3.76.0](https://github.com/openai/openai-python/releases/tag/v3.76.0)
<sub>2026-12-23 · 7d ago</sub>

> **[3.76.0](https://github.com/openai/openai-python/compare/v3.75.0...v3.76.0) (2026-12-23)**
> **Features**
> * **api:** show which project rate limits inherit organization defaults ([#4547](https://github.com/openai/openai-python/issues/4547)) ([11629a3](https://github.com/openai/openai-python/commit/11629a3033f0bbaaf8249eccd5c2a6c0be7eaab7))

### [v3.75.0](https://github.com/openai/openai-python/releases/tag/v3.75.0)
<sub>2026-12-22 · 7d ago</sub>

> **[3.75.0](https://github.com/openai/openai-python/compare/v3.74.1...v3.75.0) (2026-12-22)**
> **Features**
> * **api:** add model family and API source cost filters ([#4434](https://github.com/openai/openai-python/issues/4434)) ([0f1856b](https://github.com/openai/openai-python/commit/0f1856bcae86860967a1025f242cc92c9aae57e5))
> * **api:** support image edits by saved request ID or image reference ([#4543](https://github.com/openai/openai-python/issues/4543)) ([309c255](https://github.com/openai/openai-python/commit/309c25535c453c73124d7e5fa7e1cd10e0ebe759))
> * **embeddings:** share verified billing pauses across async workers ([#4528](https://github.com/openai/openai-python/issues/4528)) ([16c8f48](https://github.com/openai/openai-python/commit/16c8f487853b7a69793ac5ab35104e3178a24d73))
> * **examples:** pace Responses workers sharing rate limits ([#4512](https://github.com/openai/openai-python/issues/4512)) ([f1bed0b](https://github.com/openai/openai-python/commit/f1bed0b29f822c69cb6a915856440b3c64ad69cc))
> …

### [v3.74.1](https://github.com/openai/openai-python/releases/tag/v3.74.1)
<sub>2026-12-18 · 11d ago</sub>

> **[3.74.1](https://github.com/openai/openai-python/compare/v3.74.0...v3.74.1) (2026-12-18)**
> **Performance Improvements**
> * avoid copying growing text while draining Responses streams ([#4495](https://github.com/openai/openai-python/issues/4495)) ([0512170](https://github.com/openai/openai-python/commit/0512170184dd7b40a053c1330949388dbce9fd60))
> * avoid copying unused initial WebSocket metadata ([#4501](https://github.com/openai/openai-python/issues/4501)) ([a142b53](https://github.com/openai/openai-python/commit/a142b53ef29695e4023ef15cf723e4445c664660))
> * avoid importing NumPy for the first embedding ([#4484](https://github.com/openai/openai-python/issues/4484)) ([6928eb8](https://github.com/openai/openai-python/commit/6928eb862bbf72d956b9912ca0359971cfb4d262))
> * consider the combined size of inline images ([#4498](https://github.com/openai/openai-python/issues/4498)) ([644a9c1](https://github.com/openai/openai-python/commit/644a9c12bff29fd8e9ce8815b0fa24c02689eb0a))
> …

### [v3.74.0](https://github.com/openai/openai-python/releases/tag/v3.74.0)
<sub>2026-12-18 · 11d ago</sub>

> **[3.74.0](https://github.com/openai/openai-python/compare/v3.73.0...v3.74.0) (2026-12-18)**
> **Features**
> * **api:** add Live speech eagerness, audio delegation and WebRTC video ([#4469](https://github.com/openai/openai-python/issues/4469)) ([e5c61a9](https://github.com/openai/openai-python/commit/e5c61a964e4c0a20a5018d2bbdc1d17c220ed327))
> * **api:** support Responses tool updates and preserve replayed fields ([#4459](https://github.com/openai/openai-python/issues/4459)) ([1675455](https://github.com/openai/openai-python/commit/16754553ca4abc146c08a5be9e64ce29d44bda0c))
> * **examples:** share embedding billing pauses across local workers ([#4467](https://github.com/openai/openai-python/issues/4467)) ([a271f60](https://github.com/openai/openai-python/commit/a271f60225a19749441079d7bcb7ba2685c477d2))

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [chore(api): separate fresh and saved image edit examples (#4584)](https://github.com/openai/openai-python/commit/bf69c6d0b4cd2891da381c2caff3f16048f998b3) | jbeckwith-oai |
| 2026-12-29 | [chore(api): clarify PDF uploads and audio translation inputs (#4583)](https://github.com/openai/openai-python/commit/a44f21b02af2982727e5fa7b58f3be820e58115c) | jbeckwith-oai |
| 2026-12-28 | [chore(deps): bump the python-maintenance group with 4 updates (#4569)](https://github.com/openai/openai-python/commit/253c13aa809269857f2f6f9164fe005b1d9b43a8) | dependabot[bot] |
| 2026-12-28 | [chore(deps): bump openai/codex-action from 1.15 to 1.16 (#4571)](https://github.com/openai/openai-python/commit/8aa5ecc547e5d3f563d6b22669265d17ac2541a4) | dependabot[bot] |
| 2026-12-28 | [chore(deps): bump googleapis/release-please-action from 5.0.2 to 5.0.…](https://github.com/openai/openai-python/commit/20a36d638384db3e4fdb7fb0fd870d06a802a6c2) | dependabot[bot] |
| 2026-12-28 | [chore(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0…](https://github.com/openai/openai-python/commit/0474c8fc18f136d0a34be627e10d9637733a651e) | dependabot[bot] |
| 2026-12-28 | [chore(deps): bump the codeql group with 2 updates (#4570)](https://github.com/openai/openai-python/commit/afa7ba95353001646332e3aca6c9bcc0073951ea) | dependabot[bot] |
| 2026-12-27 | [feat(api): expand model listing, agent, media, and admin APIs (#4546)](https://github.com/openai/openai-python/commit/0804861b046b819b56c0ad619a0db4ca06c7a235) | dpiet-oai |
| 2026-12-24 | [feat(api): support organization profiles and policy settings (#4551)](https://github.com/openai/openai-python/commit/feea9da036222246eecef6fcdd8778c57734be6b) | jbeckwith-oai |
| 2026-12-23 | [chore(deps-dev): bump the python-maintenance group with 5 updates (#4…](https://github.com/openai/openai-python/commit/3e432ed070623e8b2ea7e131d06b297ca0d36b73) | dependabot[bot] |

[See all commits ↗](https://github.com/openai/openai-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/openai/openai-python.git
```
