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
| ⭐ **Stars** | 24.3k |
| 🍴 **Forks** | 2.1k |
| 🐞 **Open issues + PRs** | [138](https://github.com/img2threejs/img2threejs/issues) |
| 💻 **Languages** | Python 89% · JavaScript 11% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `3d` `ai-agents` `claude-code` `computer-graphics` `generative` `image-to-3d` `procedural-generation` `threejs` `typescript` `webgl` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2026-07-15 |
| 📦 **Latest release** | [v2.6.1](https://github.com/img2threejs/img2threejs/releases/tag/v2.6.1) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 48.4 MB |
| 🌐 **Website** | https://img2threejs.io |

## 📦 Recent releases

### [v2.6.1](https://github.com/img2threejs/img2threejs/releases/tag/v2.6.1)
<sub>2026-12-29 · yesterday</sub>

> **Highlights**
> - **Wind effects.** The weapon VFX library can now make flying wind blades, a tornado and a sweeping gust, carrying petals or leaves, dust and stones. It has 13 effects and 7 ready-made ultimates. See the [wind guide](https://github.com/img2threejs/img2threejs/blob/v2.6.1/docs/vfx/wind.md).
> - **Gale Dance.** A new ultimate on a simple folding fan: three cuts, a tornado, a short pause, then a gust across the arena. It is in the weapon demo next to the six hammer presets. See the [library guide](https://github.com/img2threejs/img2threejs/blob/v2.6.1/docs/weapon-vfx.md).
> - **The demo says when it is ready.** It prepares its effects in the background and shows "Effects ready", so the first run does not have to build them.
> - **For custom effects.** A module can ask for the particles and debris that are still free with `budgeted: true`, and a preset can mark weapon trails as `optional`. Modules and presets made for 2.6.0 keep working, unless they already use these two field names.
> **Known limits**
> …

### [v2.6.0](https://github.com/img2threejs/img2threejs/releases/tag/v2.6.0)
<sub>2026-12-29 · yesterday</sub>

> **Highlights**
> - **Weapon VFX library.** Twelve independent effects, including branching lightning, fire, smoke, destruction, spirits, weapon trails and sound, plus six ready-made presets. They share one set of mobile-to-cinematic budgets and replay exactly from any point. See the [guide](https://github.com/img2threejs/img2threejs/blob/v2.6.0/docs/weapon-vfx.md).
> - **VFX director.** An offline loop your agent can follow: it briefs the weapon's sockets, checks the planned effects, and asks for desktop and mobile captures before it keeps a revision. See [how it works](https://github.com/img2threejs/img2threejs/blob/v2.6.0/docs/vfx-director.md).
> - **Warhammer prompt.** Attach a reference image and [copy the prompt from the README](https://github.com/img2threejs/img2threejs/blob/v2.6.0/README.md#create-a-weapon-with-an-epic-ultimate).
> - **Three.js 0.188.0.** The runtime and its examples are now tested and drawn with this version. The character route stays on 0.186.1.
> **Known limits**
> …

### [v2.5.1](https://github.com/img2threejs/img2threejs/releases/tag/v2.5.1)
<sub>2026-12-28 · 2d ago</sub>

> **Highlights**
> - **Optional action runtime.** One action clock drives a ring that follows a socket and a sound the user explicitly enables. A projected-size triangle budget swaps a static mesh for lighter geometry your application supplies, then restores the original up close. See the [guide and example](https://github.com/img2threejs/img2threejs/blob/v2.5.1/docs/action-runtime.md).
> - **Weapon prompt.** Attach a weapon reference image and [copy the prompt from the README](https://github.com/img2threejs/img2threejs/blob/v2.5.1/README.md#create-a-weapon-with-an-epic-ultimate).
> - **Fix.** Instanced clusters now emit the helper their base geometry needs.
> The runtime is opt-in and does not change reconstruction defaults. The npm installer is versioned separately and is not part of this release.
> **What's Changed**
> …

### [v2.5.0](https://github.com/img2threejs/img2threejs/releases/tag/v2.5.0)
<sub>2026-12-16 · 14d ago</sub>

> **What's Changed**
> **Other Changes**
> * fix: restore standalone procedural guidance and test both entry paths by @hoainho in https://github.com/img2threejs/img2threejs/pull/211
> **Full Changelog**: https://github.com/img2threejs/img2threejs/compare/v2.5...v2.5.0

### [v2.5](https://github.com/img2threejs/img2threejs/releases/tag/v2.5)
<sub>2026-12-16 · 14d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat: guide single-image procedural intake and local method selection by @hoainho in https://github.com/img2threejs/img2threejs/pull/210
> * feat: teach editable procedural construction from a single image by @hoainho in https://github.com/img2threejs/img2threejs/pull/209
> **Full Changelog**: https://github.com/img2threejs/img2threejs/compare/v2.4...v2.5

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-30 | [fix(intake): refuse a metal finish for fabric and record replaced val…](https://github.com/img2threejs/img2threejs/commit/16a211aee2b0466888be6700e42deb4794ce770b) | hoainho |
| 2026-12-30 | [fix(surface-pass): say how to judge relief on dark matte materials (#…](https://github.com/img2threejs/img2threejs/commit/aa49110171a766d8ef796d1fd4262e7eed47572e) | hoainho |
| 2026-12-30 | [fix(intake): keep id-named output files inside the output directory (…](https://github.com/img2threejs/img2threejs/commit/b2a6ea81be2eb1039106b81e2536412a87ab2b8f) | hoainho |
| 2026-12-30 | [feat(generator): let a component fold about an off-centre hinge (#228)](https://github.com/img2threejs/img2threejs/commit/875818c4829842346348e98dd6e89e0c050db7c4) | hoainho |
| 2026-12-30 | [fix(gates): refuse completedPasses the review ledger never credited (…](https://github.com/img2threejs/img2threejs/commit/33c2d4b7977e5bdc51afc3b929dabed086b5db5b) | hoainho |
| 2026-12-30 | [fix(stage3): build an attached curve along the path it authors (#224)](https://github.com/img2threejs/img2threejs/commit/39360e088a58d4eb5ff90f449067fe562c47889b) | hoainho |
| 2026-12-30 | [Merge pull request #218 from Level99Intern/fix/vision-python-venv-sym…](https://github.com/img2threejs/img2threejs/commit/dbb11aba53a5082eabb4d98a390ad37c846e8f4c) | hoainho |
| 2026-12-30 | [Merge pull request #199 from thegoatofficial/fix/transformers-cves](https://github.com/img2threejs/img2threejs/commit/409437277e81487dd5d2de73ae8d4af0019e2592) | hoainho |
| 2026-12-30 | [Merge pull request #215 from gn01763009/fix/repetition-system-helper-…](https://github.com/img2threejs/img2threejs/commit/b0a7e9e2d52bb1768b18e353389d2a4268ab4d41) | hoainho |
| 2026-12-29 | [Merge pull request #222 from img2threejs/hoainho/feat-vfx-wind](https://github.com/img2threejs/img2threejs/commit/48067c2180e78882ab3f1ca5020bbbaa8c3c732d) | hoainho |

[See all commits ↗](https://github.com/img2threejs/img2threejs/commits)

## ⬇️ Get it

```bash
git clone https://github.com/img2threejs/img2threejs.git
```
