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
| ⭐ **Stars** | 24.5k |
| 🍴 **Forks** | 2.1k |
| 🐞 **Open issues + PRs** | [114](https://github.com/img2threejs/img2threejs/issues) |
| 💻 **Languages** | Python 89% · JavaScript 10% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `3d` `ai-agents` `claude-code` `computer-graphics` `generative` `image-to-3d` `procedural-generation` `threejs` `typescript` `webgl` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2026-07-15 |
| 📦 **Latest release** | [v2.6.1](https://github.com/img2threejs/img2threejs/releases/tag/v2.6.1) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 49.0 MB |
| 🌐 **Website** | https://img2threejs.io |

## 📦 Recent releases

### [v2.6.1](https://github.com/img2threejs/img2threejs/releases/tag/v2.6.1)
<sub>2026-12-29 · 3d ago</sub>

> **Highlights**
> - **Wind effects.** The weapon VFX library can now make flying wind blades, a tornado and a sweeping gust, carrying petals or leaves, dust and stones. It has 13 effects and 7 ready-made ultimates. See the [wind guide](https://github.com/img2threejs/img2threejs/blob/v2.6.1/docs/vfx/wind.md).
> - **Gale Dance.** A new ultimate on a simple folding fan: three cuts, a tornado, a short pause, then a gust across the arena. It is in the weapon demo next to the six hammer presets. See the [library guide](https://github.com/img2threejs/img2threejs/blob/v2.6.1/docs/weapon-vfx.md).
> - **The demo says when it is ready.** It prepares its effects in the background and shows "Effects ready", so the first run does not have to build them.
> - **For custom effects.** A module can ask for the particles and debris that are still free with `budgeted: true`, and a preset can mark weapon trails as `optional`. Modules and presets made for 2.6.0 keep working, unless they already use these two field names.
> **Known limits**
> …

### [v2.6.0](https://github.com/img2threejs/img2threejs/releases/tag/v2.6.0)
<sub>2026-12-29 · 3d ago</sub>

> **Highlights**
> - **Weapon VFX library.** Twelve independent effects, including branching lightning, fire, smoke, destruction, spirits, weapon trails and sound, plus six ready-made presets. They share one set of mobile-to-cinematic budgets and replay exactly from any point. See the [guide](https://github.com/img2threejs/img2threejs/blob/v2.6.0/docs/weapon-vfx.md).
> - **VFX director.** An offline loop your agent can follow: it briefs the weapon's sockets, checks the planned effects, and asks for desktop and mobile captures before it keeps a revision. See [how it works](https://github.com/img2threejs/img2threejs/blob/v2.6.0/docs/vfx-director.md).
> - **Warhammer prompt.** Attach a reference image and [copy the prompt from the README](https://github.com/img2threejs/img2threejs/blob/v2.6.0/README.md#create-a-weapon-with-an-epic-ultimate).
> - **Three.js 0.188.0.** The runtime and its examples are now tested and drawn with this version. The character route stays on 0.186.1.
> **Known limits**
> …

### [v2.5.1](https://github.com/img2threejs/img2threejs/releases/tag/v2.5.1)
<sub>2026-12-28 · 4d ago</sub>

> **Highlights**
> - **Optional action runtime.** One action clock drives a ring that follows a socket and a sound the user explicitly enables. A projected-size triangle budget swaps a static mesh for lighter geometry your application supplies, then restores the original up close. See the [guide and example](https://github.com/img2threejs/img2threejs/blob/v2.5.1/docs/action-runtime.md).
> - **Weapon prompt.** Attach a weapon reference image and [copy the prompt from the README](https://github.com/img2threejs/img2threejs/blob/v2.5.1/README.md#create-a-weapon-with-an-epic-ultimate).
> - **Fix.** Instanced clusters now emit the helper their base geometry needs.
> The runtime is opt-in and does not change reconstruction defaults. The npm installer is versioned separately and is not part of this release.
> **What's Changed**
> …

### [v2.5.0](https://github.com/img2threejs/img2threejs/releases/tag/v2.5.0)
<sub>2026-12-16 · 16d ago</sub>

> **What's Changed**
> **Other Changes**
> * fix: restore standalone procedural guidance and test both entry paths by @hoainho in https://github.com/img2threejs/img2threejs/pull/211
> **Full Changelog**: https://github.com/img2threejs/img2threejs/compare/v2.5...v2.5.0

### [v2.5](https://github.com/img2threejs/img2threejs/releases/tag/v2.5)
<sub>2026-12-16 · 16d ago</sub>

> **What's Changed**
> **Other Changes**
> * feat: guide single-image procedural intake and local method selection by @hoainho in https://github.com/img2threejs/img2threejs/pull/210
> * feat: teach editable procedural construction from a single image by @hoainho in https://github.com/img2threejs/img2threejs/pull/209
> **Full Changelog**: https://github.com/img2threejs/img2threejs/compare/v2.4...v2.5

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [feat(gates): check a body's width at declared stations along its leng…](https://github.com/img2threejs/img2threejs/commit/f2a5f3d62133f590eb364402680401e79d8c44b0) | hoainho |
| 2027-01-01 | [fix(character): use the measured head count and face landmarks (#239)](https://github.com/img2threejs/img2threejs/commit/2483f1d8817635caacd2045de1c49c9d22d7e6f8) | hoainho |
| 2027-01-01 | [fix(cli): print on consoles that are not UTF-8 (#242)](https://github.com/img2threejs/img2threejs/commit/15eb80cd3007512d78d2a76fc81703b3667338eb) | hoainho |
| 2027-01-01 | [fix(review): stop small images from hashing invented black cells (#226)](https://github.com/img2threejs/img2threejs/commit/67a8d9f05c82dab7fd16e1cca1ff1a57b902e637) | hoainho |
| 2027-01-01 | [fix(character): keep the head, face and hands whole when a bone turns…](https://github.com/img2threejs/img2threejs/commit/963f73cb0f0025e12a5250cf60de094882ddd7bd) | hoainho |
| 2027-01-01 | [fix(generator): build parts at the size in dimensions (#241)](https://github.com/img2threejs/img2threejs/commit/811a8d35d8763e47125ec94ddb0cbf6f68fde8b8) | hoainho |
| 2026-12-31 | [fix(review): cut the same feature from reference and render (#237)](https://github.com/img2threejs/img2threejs/commit/6ea58e11068dcc4fd4bb57730e23b32e258f56d9) | hoainho |
| 2026-12-31 | [fix(character): join the built-in figure's parts and seat its face fe…](https://github.com/img2threejs/img2threejs/commit/9b81f82c9c50c454f65cb122b36abaeacdb1bfd0) | hoainho |
| 2026-12-31 | [Merge pull request #234 from img2threejs/fix/issue-74-character-scaffold](https://github.com/img2threejs/img2threejs/commit/6516ceb7fe9f8ea78c2da9cfffde00b7dc695186) | hoainho |
| 2026-12-31 | [Merge pull request #233 from img2threejs/fix/issue-33-blockout-eviden…](https://github.com/img2threejs/img2threejs/commit/511e5a10430e1ed1756e82b016e965c42a199816) | hoainho |

[See all commits ↗](https://github.com/img2threejs/img2threejs/commits)

## ⬇️ Get it

```bash
git clone https://github.com/img2threejs/img2threejs.git
```
