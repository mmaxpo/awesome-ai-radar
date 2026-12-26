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
| ⭐ **Stars** | 23.8k |
| 🍴 **Forks** | 2.0k |
| 🐞 **Open issues + PRs** | [130](https://github.com/img2threejs/img2threejs/issues) |
| 💻 **Languages** | Python 97% · JavaScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `3d` `ai-agents` `claude-code` `computer-graphics` `generative` `image-to-3d` `procedural-generation` `threejs` `typescript` `webgl` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2026-07-15 |
| 📦 **Latest release** | [v2.5.0](https://github.com/img2threejs/img2threejs/releases/tag/v2.5.0) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.9 MB |
| 🌐 **Website** | https://img2threejs.io |

## 📦 Recent releases

### [v2.5.0](https://github.com/img2threejs/img2threejs/releases/tag/v2.5.0)
<sub>2026-12-16 · 10d ago</sub>

> **What's Changed**
> **Other Changes**
> * fix: restore standalone procedural guidance and test both entry paths by @hoainho in https://github.com/img2threejs/img2threejs/pull/211
> **Full Changelog**: https://github.com/img2threejs/img2threejs/compare/v2.5...v2.5.0

### [v2.5](https://github.com/img2threejs/img2threejs/releases/tag/v2.5)
<sub>2026-12-16 · 10d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat: guide single-image procedural intake and local method selection by @hoainho in https://github.com/img2threejs/img2threejs/pull/210
> * feat: teach editable procedural construction from a single image by @hoainho in https://github.com/img2threejs/img2threejs/pull/209
> **Full Changelog**: https://github.com/img2threejs/img2threejs/compare/v2.4...v2.5

### [v2.4](https://github.com/img2threejs/img2threejs/releases/tag/v2.4)
<sub>2026-12-14 · 12d ago</sub>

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
| 2026-12-22 | [Merge pull request #214 from gn01763009/fix/instanced-cluster-helper-…](https://github.com/img2threejs/img2threejs/commit/d4a67955a83f4b8c9a2a4da02fe9443f13c560e4) | hoainho |
| 2026-12-21 | [test(routing): replay frozen Core with current producer bytes](https://github.com/img2threejs/img2threejs/commit/711c748544709c8993e6ac37a88a5b5d93101135) | gn01763009 |
| 2026-12-21 | [fix(stage3): emit the helper an instanced-cluster's baseGeometry needs](https://github.com/img2threejs/img2threejs/commit/0ffb3a7e1af4299b5cead0567d7fe8a170244b5c) | gn01763009 |
| 2026-12-19 | [Merge pull request #212 from img2threejs/hoainho/download-stats](https://github.com/img2threejs/img2threejs/commit/959fb8ee7efb1d6a3fa29c670866517c60c0814f) | hoainho |
| 2026-12-19 | [fix: prefer the Actions token and show cumulative npm downloads](https://github.com/img2threejs/img2threejs/commit/e3dd6edd980dc795d11a69d792bc751762486a1c) | hoainho |
| 2026-12-19 | [feat: record all-time download stats and prepare npm CLI 0.3.0](https://github.com/img2threejs/img2threejs/commit/6822e16caeaf67c9a3b57e4a40054bfca2fd76fc) | hoainho |
| 2026-12-16 | [Merge pull request #211 from img2threejs/hoainho/fix-209-procedural-g…](https://github.com/img2threejs/img2threejs/commit/6717911d843785cbd9c7f5dadc2f1730c4fc4830) | hoainho |
| 2026-12-16 | [test: bind agent no-proof and mandatory-stop rules to whole clauses](https://github.com/img2threejs/img2threejs/commit/a452a3ffde2b44a0742d5b5a43bc86a4f0496d46) | hoainho |
| 2026-12-16 | [test: pin agent install rule, restored safeguards and real domain amb…](https://github.com/img2threejs/img2threejs/commit/f4c85c4f0caef3bb0b394a4d87738b1d9fc2037d) | hoainho |
| 2026-12-16 | [fix: restore standalone procedural guidance after #209](https://github.com/img2threejs/img2threejs/commit/9f751a45d20bd0c038a7d426cdcf367f35f5f0dc) | hoainho |

[See all commits ↗](https://github.com/img2threejs/img2threejs/commits)

## ⬇️ Get it

```bash
git clone https://github.com/img2threejs/img2threejs.git
```
