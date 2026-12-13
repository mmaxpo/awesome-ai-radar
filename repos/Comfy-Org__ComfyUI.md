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
| ⭐ **Stars** | 151.2k |
| 🍴 **Forks** | 18.2k |
| 🐞 **Open issues + PRs** | [5.8k](https://github.com/Comfy-Org/ComfyUI/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | GPL-3.0 |
| 🏷 **Topics** | `stable-diffusion` `pytorch` `ai` `python` `comfy` `comfyui` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2023-01-17 |
| 📦 **Latest release** | [v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0) — 2026-12-09 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 108.0 MB |
| 🌐 **Website** | https://www.comfy.org/ |

## 📦 Recent releases

### [v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)
<sub>2026-12-09 · 3d ago</sub>

> **Highlights**
> * Ideogram 4.6
> * Spark attention on both Nvidia and AMD: use the "Model Sparse Attention" node.
> * Fast PAN2
> * [38 layers yue 2 finetune](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B)
> * Direct3D-V3
> …

### [v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)
<sub>2026-12-02 · 11d ago</sub>

> **What's Changed**
> * Add Partner Node PR title check by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/16918
> * Preserve frontend contract evidence in CodeRabbit reviews by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/17173
> * [Partner Nodes] feat(Tripo): add Smart UV node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17827
> * [Partner Nodes] feat(Ideogram): add Ideogram 4.6 to the Ideogram Text to Image, Edit and Precise Edit nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17854
> * Update workflow templates to v0.11.112 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/17856
> …

### [v0.46.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.46.0)
<sub>2026-11-18 · 24d ago</sub>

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
| 2026-12-13 | [Avoid useless weight dequantization in some cases. (#18415)](https://github.com/Comfy-Org/ComfyUI/commit/6fe8a34635f29664a0e2b12cc135c4426fe24dda) | comfyanonymous |
| 2026-12-13 | [Fix SAM3 Detect node not detecting faces properly (#18394)](https://github.com/Comfy-Org/ComfyUI/commit/fb1f86977b238c494089f0c41ef76f2222835060) | ryukbk |
| 2026-12-12 | [Support Direct3D-V3-1.1 (#18397)](https://github.com/Comfy-Org/ComfyUI/commit/6e6edc6617abd25c22ee730eee65404aa7dd7236) | kijai |
| 2026-12-12 | [[Partner Nodes] feat(Meshy): move nodes to Meshy API v2 and Router (#…](https://github.com/Comfy-Org/ComfyUI/commit/be34b49236c3ff049328c9c10582f6e5e3cb8126) | bigcat88 |
| 2026-12-11 | [Increase loop_depth maximum from 3 to 20 in ace music nodes. (#18386)](https://github.com/Comfy-Org/ComfyUI/commit/35415aed11de69d5aee991790e29648e3dabfacd) | comfyanonymous |
| 2026-12-11 | [Update workflow templates to v0.11.134 (#18384)](https://github.com/Comfy-Org/ComfyUI/commit/dedcfbdae7098df6cf0db96a12a74f72a94a5ad3) | comfyui-wiki |
| 2026-12-11 | [Fix ace music crash on low vram. (#18385)](https://github.com/Comfy-Org/ComfyUI/commit/874504880f534992fd16400b208dd191b7711b37) | comfyanonymous |
| 2026-12-11 | [Add tags to SaveLoRA output (#18382)](https://github.com/Comfy-Org/ComfyUI/commit/2c266a2b1f5ae0a03c18aaf5ee3c84aafa841a0d) | guill |
| 2026-12-11 | [Revert "[Partner Nodes] feat(ByteDance): add Seed3D 3.0 nodes" (#18383)](https://github.com/Comfy-Org/ComfyUI/commit/9cdcb79fe64a505628a2d9ed43e91c9316ed3f22) | bigcat88 |
| 2026-12-11 | [Update workflow templates to v0.11.133 (#18380)](https://github.com/Comfy-Org/ComfyUI/commit/5dda050c4d4e2e9196a30d8f92e35984700e43bb) | comfyui-wiki |

[See all commits ↗](https://github.com/Comfy-Org/ComfyUI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Comfy-Org/ComfyUI.git
```
