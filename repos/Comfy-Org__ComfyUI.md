# Comfy-Org/ComfyUI

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/Comfy-Org/ComfyUI)

> The most powerful and modular diffusion model GUI, api and backend with a graph/nodes interface. The fastest local inference engine in the world.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖼 Image & video generation |
| **Project** | — |
| **Why it's worth a look** | Node-based diffusion GUI/API — image & video pipelines |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 151.3k |
| 🍴 **Forks** | 18.2k |
| 🐞 **Open issues + PRs** | [5.9k](https://github.com/Comfy-Org/ComfyUI/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | GPL-3.0 |
| 🏷 **Topics** | `stable-diffusion` `pytorch` `ai` `python` `comfy` `comfyui` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2023-01-17 |
| 📦 **Latest release** | [v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0) — 2026-12-09 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 108.2 MB |
| 🌐 **Website** | https://www.comfy.org/ |

## 📦 Recent releases

### [v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)
<sub>2026-12-09 · 5d ago</sub>

> **Highlights**
> * Ideogram 4.6
> * Spark attention on both Nvidia and AMD: use the "Model Sparse Attention" node.
> * Fast PAN2
> * [38 layers yue 2 finetune](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B)
> * Direct3D-V3
> …

### [v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)
<sub>2026-12-02 · 12d ago</sub>

> **What's Changed**
> * Add Partner Node PR title check by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/16918
> * Preserve frontend contract evidence in CodeRabbit reviews by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/17173
> * [Partner Nodes] feat(Tripo): add Smart UV node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17827
> * [Partner Nodes] feat(Ideogram): add Ideogram 4.6 to the Ideogram Text to Image, Edit and Precise Edit nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17854
> * Update workflow templates to v0.11.112 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/17856
> …

### [v0.46.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.46.0)
<sub>2026-11-18 · 25d ago</sub>

> **What's Changed**
> * [Partner Nodes] feat(LTX): add AlphaGen, SDR to HDR, Reframe and Upscale nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17664
> * [Partner Nodes] feat(MiniMax): add MiniMax H3 Image node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17661
> * Update workflow templates to v0.11.106 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/17668
> * Fix for some workflows not working properly. by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/17675
> * Conform Concatenate Video clips to the first clip's frame rate and audio (FRONT-3775) by @jtydhr88 in https://github.com/Comfy-Org/ComfyUI/pull/17621
> …

### [v0.45.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.45.0)
<sub>2026-11-10 · 1mo ago</sub>

> **What's Changed**
> * Bump comfyui-frontend-package to 1.58.5 by @comfy-pr-bot in https://github.com/Comfy-Org/ComfyUI/pull/17442
> * Add better error for when pixel_space VAE wrongly selected. by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/17518
> * Make SeedVR2 VAE slice length adaptive to free memory by @kijai in https://github.com/Comfy-Org/ComfyUI/pull/17508
> * [Partner Nodes] feat(Pika): add Pika H3 Flex nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17509
> * [Partner Nodes] feat(Pika): add Pika Soundtrack, SFX and Music nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17328
> …

### [v0.44.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.44.0)
<sub>2026-11-04 · 1mo ago</sub>

> **What's Changed**
> * [Partner Nodes] feat(Patina): add Patina texture nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17384
> * [Partner Nodes] feat(VEED): add VEED Dubbing node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17388
> * Update workflow templates to v0.11.98 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/17391
> * Switch pylint py version to 3.12 by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/17398
> * anonymous_file: bypass python for memfd_create by @rattus128 in https://github.com/Comfy-Org/ComfyUI/pull/17386
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [Don't cast to bf16 when using sparse attention on turing. (#18460)](https://github.com/Comfy-Org/ComfyUI/commit/70aef70d31996fdc4ce4d24c73092215acee46b7) | comfyanonymous |
| 2026-12-14 | [Bump comfyui-frontend-package to 1.61.21 (#18457)](https://github.com/Comfy-Org/ComfyUI/commit/121c58570c0afae799a3f383bf6a8f2fe04b2ec1) | comfy-pr-bot |
| 2026-12-14 | [Fix krea 2 regressions with kv cache and training. (#18459)](https://github.com/Comfy-Org/ComfyUI/commit/ffe833f0b9d85603b54cf0587d402b8a218ef56a) | comfyanonymous |
| 2026-12-14 | [[Partner Nodes] feat(Kling): add Kling 4.5 nodes (#18449)](https://github.com/Comfy-Org/ComfyUI/commit/61a333b81d5240502f66ec7afe0405385160c12f) | bigcat88 |
| 2026-12-14 | [Fix chat unit tests for PromptRun results (#18456)](https://github.com/Comfy-Org/ComfyUI/commit/2e985f38b7e71a26fed4255a976e24f180905225) | rattus128 |
| 2026-12-14 | [Add core Chat and Chat Input nodes (#18150)](https://github.com/Comfy-Org/ComfyUI/commit/6ad0654248be5e807a0dfb4416651b7ab2aa617c) | rattus128 |
| 2026-12-14 | [feat: Add seamless tiling nodes (#18431)](https://github.com/Comfy-Org/ComfyUI/commit/491f22aebccf83c583d72b1ad8a50afb51250d53) | alexisrolland |
| 2026-12-14 | [[Partner Nodes] feat(OpenAI): add GPT-6.3 Astra model (#18442)](https://github.com/Comfy-Org/ComfyUI/commit/a6449848ec6cdd0658d530f877fdada66bdd663d) | bigcat88 |
| 2026-12-14 | [Support top and bottom views in Direct3D-V3 Conditioning (#18444)](https://github.com/Comfy-Org/ComfyUI/commit/07b61ff0916fea567d2f162d003d7be8f4ce870b) | kijai |
| 2026-12-14 | [Fix SAM3 input range, position grid and SAM3.1 object pointers (#18453)](https://github.com/Comfy-Org/ComfyUI/commit/3f83bfff4a06b0b8b6611a9245b5c95a4e02ab7c) | kijai |

[See all commits ↗](https://github.com/Comfy-Org/ComfyUI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Comfy-Org/ComfyUI.git
```
