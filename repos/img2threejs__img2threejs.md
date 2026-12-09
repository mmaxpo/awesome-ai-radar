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
| ⭐ **Stars** | 22.9k |
| 🍴 **Forks** | 2.0k |
| 🐞 **Open issues + PRs** | [131](https://github.com/img2threejs/img2threejs/issues) |
| 💻 **Languages** | Python 98% · JavaScript 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `3d` `ai-agents` `claude-code` `computer-graphics` `generative` `image-to-3d` `procedural-generation` `threejs` `typescript` `webgl` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-07-15 |
| 📦 **Latest release** | [v2.0.1](https://github.com/img2threejs/img2threejs/releases/tag/v2.0.1) — 2026-11-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 45.0 MB |
| 🌐 **Website** | https://img2threejs.io |

## 📦 Recent releases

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

### [v1.5-beta](https://github.com/img2threejs/img2threejs/releases/tag/v1.5-beta) — v1.5 beta — character track, material pipeline, and a release path that actually…
<sub>2026-08-06 · 4mo ago</sub>

> **Why this is a beta of scripts only**
> The per-subject tuning artifacts (sculpt specs, assessments, feedback plans, comparison renders for
> individual characters and objects) are excluded and now git-ignored. They are outputs of a tuning
> session, never inputs to a build, and they carried multi-megabyte PNGs. Same reasoning `.gitignore`
> already applied to `.screenshot/`.
> **Added**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [Merge pull request #195 from img2threejs/feat/textured-routing-install](https://github.com/img2threejs/img2threejs/commit/0c5e020e6cde917046d9048e193d04d84307239f) | hoainho |
| 2026-12-09 | [docs: trim skill routing and installation preamble](https://github.com/img2threejs/img2threejs/commit/93b150a39db93def088e383c4bb6178d1af968af) | hoainho |
| 2026-12-09 | [fix: close routing-only review gaps and restore status](https://github.com/img2threejs/img2threejs/commit/1ebc0e4d3c1d80a7693925e296998bb253a72322) | hoainho |
| 2026-12-09 | [fix: limit routed integration to routing and pending children](https://github.com/img2threejs/img2threejs/commit/fd38fe6679d3ddbb3ce57710096a1eeb9de6b9a2) | hoainho |
| 2026-12-08 | [docs(readme): replace raw Infistar URL with an Open Infistar link (#203)](https://github.com/img2threejs/img2threejs/commit/eabbda4d282e8005c48ea7d3e31637ea37bd2200) | hoainho |
| 2026-12-08 | [docs(readme): add Infistar sponsor (#202)](https://github.com/img2threejs/img2threejs/commit/a99a32298ca892091218dcb1f9ef5fcdc6d8133c) | hoainho |
| 2026-12-01 | [test(routing): include reflogs in the self-contained sentinel snapshot](https://github.com/img2threejs/img2threejs/commit/d348e1cebb1fec99728021fdee57336310542ed2) | hoainho |
| 2026-12-01 | [test(routing): make the Git-override regression self-contained for de…](https://github.com/img2threejs/img2threejs/commit/1eef0530ab6f543e286b8a637798a600000fc49b) | hoainho |
| 2026-12-01 | [fix(routing): drop host usage rows on post-route errors; make frozen-…](https://github.com/img2threejs/img2threejs/commit/0b8df5c59fbe742a4773984e73d4d9db2a2029b3) | hoainho |
| 2026-12-01 | [fix(routing): disclose v1 host usage counters as unverified per record](https://github.com/img2threejs/img2threejs/commit/9f9b3e2674c286567c98bf05c3a7f67b30120254) | hoainho |

[See all commits ↗](https://github.com/img2threejs/img2threejs/commits)

## ⬇️ Get it

```bash
git clone https://github.com/img2threejs/img2threejs.git
```
