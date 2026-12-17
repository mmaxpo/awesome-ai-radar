# img2threejs/img2threejs

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/img2threejs/img2threejs)

> Rebuild the object in a reference image as a code-only, procedural, quality-gated, animation-ready Three.js model. Token-efficient image-to-3D.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🎨 Design & creative |
| **Project** | — |
| **Why it's worth a look** | Turn images into Three.js scenes |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 23.3k |
| 🍴 **Forks** | 2.0k |
| 🐞 **Open issues + PRs** | [128](https://github.com/img2threejs/img2threejs/issues) |
| 💻 **Languages** | Python 97% · JavaScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `3d` `ai-agents` `claude-code` `computer-graphics` `generative` `image-to-3d` `procedural-generation` `threejs` `typescript` `webgl` |
| 🕒 **Last activity** | 2026-12-16 (yesterday) |
| 📅 **Created** | 2026-07-15 |
| 📦 **Latest release** | [v2.5.0](https://github.com/img2threejs/img2threejs/releases/tag/v2.5.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.8 MB |
| 🌐 **Website** | https://img2threejs.io |

## 📦 Recent releases

### [v2.5.0](https://github.com/img2threejs/img2threejs/releases/tag/v2.5.0)
<sub>2026-12-16 · yesterday</sub>

> **What's Changed**
> **Other Changes**
> * fix: restore standalone procedural guidance and test both entry paths by @hoainho in https://github.com/img2threejs/img2threejs/pull/211
> **Full Changelog**: https://github.com/img2threejs/img2threejs/compare/v2.5...v2.5.0

### [v2.5](https://github.com/img2threejs/img2threejs/releases/tag/v2.5)
<sub>2026-12-16 · yesterday</sub>

> **What's Changed**
> **Other Changes**
> * feat: guide single-image procedural intake and local method selection by @hoainho in https://github.com/img2threejs/img2threejs/pull/210
> * feat: teach editable procedural construction from a single image by @hoainho in https://github.com/img2threejs/img2threejs/pull/209
> **Full Changelog**: https://github.com/img2threejs/img2threejs/compare/v2.4...v2.5

### [v2.4](https://github.com/img2threejs/img2threejs/releases/tag/v2.4)
<sub>2026-12-14 · 3d ago</sub>

> **What's Changed**
> **Other Changes**
> * docs(readme): add Infistar sponsor by @hoainho in https://github.com/img2threejs/img2threejs/pull/202
> * docs(readme): replace raw Infistar URL with an Open Infistar link by @hoainho in https://github.com/img2threejs/img2threejs/pull/203
> * Textured 3D build path, runtime selectors and routing fixes by @hoainho in https://github.com/img2threejs/img2threejs/pull/195
> * Ship the browser mesh exporters by @hoainho in https://github.com/img2threejs/img2threejs/pull/205
> …

### [v2.0.1](https://github.com/img2threejs/img2threejs/releases/tag/v2.0.1)
<sub>2026-11-05 · 1mo ago</sub>

> **What's Changed**
> **Other Changes**
> * docs(skill): document the img2 harness in SKILL.md by @kokorolx in https://github.com/img2threejs/img2threejs/pull/132
> * feat: img2threejs CLI package (npx img2threejs install) by @kokorolx in https://github.com/img2threejs/img2threejs/pull/146
> * ci: add docs-quality gates and stricter PR template by @kokorolx in https://github.com/img2threejs/img2threejs/pull/173
> * docs: add PLUGINS.md — installing and using plugins from the pipeline side by @kokorolx in https://github.com/img2threejs/img2threejs/pull/166
> …

### [v2.0.0](https://github.com/img2threejs/img2threejs/releases/tag/v2.0.0) — 2.0.0: The Plugin Update
<sub>2026-09-06 · 3mo ago</sub>

> **The Plugin Update.** The plugin ecosystem — domain registry, img2 harness, plugin-served domains — ships as its own major, pulled forward from the original Procedural World bundle.
> **Breaking**
> - **`animated-character` is served by the installed [plugin-character](https://github.com/img2threejs/plugin-character)** (`img2 add img2threejs/plugin-character`, harness >= 0.2.3). The in-repo domain module is removed; without the plugin the profile fails loud naming what is available, and an in-flight workspace is refused while the provider is absent, resuming unchanged on reinstall.
> - **CS2 is extracted into [plugin-cs2](https://github.com/img2threejs/plugin-cs2)** and **a domain is no longer inferred from the target's name** — `detect_cs2_intent` and its 17-keyword table are removed; declare the domain (`--profile cs2`) instead.
> - Local spec search defaults to `core_3d` rather than `cs2`; `objectClass.cs2` is replaced by `objectClass.domain: "<id>"`; `weapon-v1.4` no longer requires a CS2 marker to pass strict validation.
> **Added**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [Merge pull request #211 from img2threejs/hoainho/fix-209-procedural-g…](https://github.com/img2threejs/img2threejs/commit/6717911d843785cbd9c7f5dadc2f1730c4fc4830) | hoainho |
| 2026-12-16 | [test: bind agent no-proof and mandatory-stop rules to whole clauses](https://github.com/img2threejs/img2threejs/commit/a452a3ffde2b44a0742d5b5a43bc86a4f0496d46) | hoainho |
| 2026-12-16 | [test: pin agent install rule, restored safeguards and real domain amb…](https://github.com/img2threejs/img2threejs/commit/f4c85c4f0caef3bb0b394a4d87738b1d9fc2037d) | hoainho |
| 2026-12-16 | [fix: restore standalone procedural guidance after #209](https://github.com/img2threejs/img2threejs/commit/9f751a45d20bd0c038a7d426cdcf367f35f5f0dc) | hoainho |
| 2026-12-16 | [Merge pull request #209 from img2threejs/hoainho/procedural-object-co…](https://github.com/img2threejs/img2threejs/commit/79a683fb92526b5126b92a76686d59c58f4b9a78) | hoainho |
| 2026-12-16 | [Merge origin/main into procedural object construction](https://github.com/img2threejs/img2threejs/commit/9fc70947ccfb975078895c211ac1c007328a7b93) | hoainho |
| 2026-12-16 | [Merge pull request #210 from img2threejs/hoainho/img2-300-standalone-…](https://github.com/img2threejs/img2threejs/commit/bae986c8112ac579873a7368ec6ebd8e13ca0b59) | hoainho |
| 2026-12-16 | [chore: set current core to 2.5.0 and align the roadmap](https://github.com/img2threejs/img2threejs/commit/c618e965fa834b12749577395bf15bccf6d365be) | hoainho |
| 2026-12-16 | [docs: offer Hyper3D exports or Tripo MCP for optional GLB drafts](https://github.com/img2threejs/img2threejs/commit/99d888736aa8e5f427ad9a7635153806c5645942) | hoainho |
| 2026-12-16 | [docs: recommend native procedural Three.js and clarify optional Tripo…](https://github.com/img2threejs/img2threejs/commit/745f4eb28d65af5626d02088e8716178f840365e) | hoainho |

[See all commits ↗](https://github.com/img2threejs/img2threejs/commits)

## ⬇️ Get it

```bash
git clone https://github.com/img2threejs/img2threejs.git
```
