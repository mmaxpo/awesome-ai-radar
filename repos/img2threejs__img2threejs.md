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
| ⭐ **Stars** | 23.2k |
| 🍴 **Forks** | 2.0k |
| 🐞 **Open issues + PRs** | [133](https://github.com/img2threejs/img2threejs/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `3d` `ai-agents` `claude-code` `computer-graphics` `generative` `image-to-3d` `procedural-generation` `threejs` `typescript` `webgl` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2026-07-15 |
| 📦 **Latest release** | [v2.4](https://github.com/img2threejs/img2threejs/releases/tag/v2.4) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 46.5 MB |
| 🌐 **Website** | https://img2threejs.io |

## 📦 Recent releases

### [v2.4](https://github.com/img2threejs/img2threejs/releases/tag/v2.4)
<sub>2026-12-14 · yesterday</sub>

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

### [v1.5.2](https://github.com/img2threejs/img2threejs/releases/tag/v1.5.2) — 1.5.2: Support VFX / Animation for character
<sub>2026-09-03 · 3mo ago</sub>

> **Changelog**
> **[1.5.2] — 2026-09-03**
> **Theme: a clip that exists is not a clip that plays, and rigging may only add.** Rigging failures
> in 1.5.1 were total and silent: clips held actions, the mixer held state, buttons dispatched, and
> nothing moved. This release turns the measured repair pipeline into executable modules, wires it
> into the workflow, and freezes the source geometry so binding cannot silently damage the model.
> …

### [v1.5.1](https://github.com/img2threejs/img2threejs/releases/tag/v1.5.1) — 1.5.1: add the GLB-reference route
<sub>2026-08-23 · 3mo ago</sub>

> **[1.5.1] — 2026-08-23**
> **Theme: the GLB-reference route.** A GLB stops being an informal aid and becomes a measurement
> instrument with a packaged pipeline, three bounded prompts, and an explicit statement of which
> parameters it can be held to 1:1 and which it cannot.
> **Added**
> - Add `integrations/glb_character_pipeline`, an opt-in three-stage reconstruction — cross-section
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-10 | [Merge pull request #206 from img2threejs/hoainho/fix-267-optional-jev](https://github.com/img2threejs/img2threejs/commit/fe2b55080d5413cfd7adfa46168e8afca69e493a) | hoainho |
| 2026-12-10 | [Merge pull request #205 from img2threejs/hoainho/feat-267-mesh-exporters](https://github.com/img2threejs/img2threejs/commit/486896cdc916037e00a15c2b10081fec45677d9a) | hoainho |
| 2026-12-10 | [fix: report the textured decider and preserve subject kinds](https://github.com/img2threejs/img2threejs/commit/e436e2d65645c47ff9f52eefb6fe330e7b7693b3) | hoainho |
| 2026-12-10 | [ci: pin the mesh exporter job to Ubuntu 24.04](https://github.com/img2threejs/img2threejs/commit/ecfa334c6b11f5b20884db22fea92b4ba697c2c4) | hoainho |
| 2026-12-10 | [fix: preserve decision evidence when renewing likeness](https://github.com/img2threejs/img2threejs/commit/5e631b54a71258cc830014ce6a16bbe36c035b12) | hoainho |
| 2026-12-10 | [ci: run the packaged mesh exporter browser tests](https://github.com/img2threejs/img2threejs/commit/fda987bb8e7911e91aa1fdc5c031e6bc9ac59777) | hoainho |
| 2026-12-10 | [fix: keep textured review and delivery bindings current](https://github.com/img2threejs/img2threejs/commit/403e0f5f1171f1e3070a6638991e8b45581ee0fb) | hoainho |
| 2026-12-10 | [fix: preserve mesh diagnostics and instance filters](https://github.com/img2threejs/img2threejs/commit/7d380ae76aee3565308d4ef0f49fda2b4b01160e) | hoainho |
| 2026-12-10 | [fix: audit instanced and deformed mesh surfaces](https://github.com/img2threejs/img2threejs/commit/6db6542da89757741ad1aa432705f5e6f8b79a1f) | hoainho |
| 2026-12-10 | [fix: make Jev optional for textured review](https://github.com/img2threejs/img2threejs/commit/915b2ec4654f15cbe2b65454d257f4a72e949d20) | hoainho |

[See all commits ↗](https://github.com/img2threejs/img2threejs/commits)

## ⬇️ Get it

```bash
git clone https://github.com/img2threejs/img2threejs.git
```
