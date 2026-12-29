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
| ⭐ **Stars** | 153.7k |
| 🍴 **Forks** | 18.6k |
| 🐞 **Open issues + PRs** | [6.0k](https://github.com/Comfy-Org/ComfyUI/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | GPL-3.0 |
| 🏷 **Topics** | `stable-diffusion` `pytorch` `ai` `python` `comfy` `comfyui` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2023-01-17 |
| 📦 **Latest release** | [v0.50.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.50.0) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 110.1 MB |
| 🌐 **Website** | https://www.comfy.org/ |

## 📦 Recent releases

### [v0.50.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.50.0)
<sub>2026-12-23 · 5d ago</sub>

> **What's Changed**
> * Optimize resident quantized weights for GEMM by @rattus128 in https://github.com/Comfy-Org/ComfyUI/pull/17861
> * Fix portable release CI. by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/18461
> * Update workflow templates to v0.11.136 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/18463
> * Use comfy-kitchen mesh ops on HIP as well as CUDA by @0xDELUXA in https://github.com/Comfy-Org/ComfyUI/pull/17581
> * Support bundled DFlash M8/M16 decoding for Qwen by @rattus128 in https://github.com/Comfy-Org/ComfyUI/pull/18078
> …

### [v0.49.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.49.0)
<sub>2026-12-15 · 14d ago</sub>

> **Highlights**
> * ACE Music V1 Flash
> * Seemless Tiling nodes that work on many modern models to generate seemless textures. Use the "Seemless Tiling" and "Seemless Tiling (VAE)" nodes. Supported model families: Flux, Ideogram, Krea, MOSS, Qwen Image, Z image, Minimax Image.
> * Spark attention now works on GPUs as old as the 20 and 16 series. If you don't know what spark attention is try the "Model Sparse Attention" node in your favourite video workflow and enjoy the speed boost at the cost of some quality.
> * Various fixes, improvements and optimizations.
> **What's Changed**
> …

### [v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)
<sub>2026-12-09 · 19d ago</sub>

> **Highlights**
> * Ideogram 4.6
> * Spark attention on both Nvidia and AMD: use the "Model Sparse Attention" node.
> * Fast PAN2
> * [38 layers yue 2 finetune](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B)
> * Direct3D-V3
> …

### [v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)
<sub>2026-12-02 · 27d ago</sub>

> **What's Changed**
> * Add Partner Node PR title check by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/16918
> * Preserve frontend contract evidence in CodeRabbit reviews by @christian-byrne in https://github.com/Comfy-Org/ComfyUI/pull/17173
> * [Partner Nodes] feat(Tripo): add Smart UV node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17827
> * [Partner Nodes] feat(Ideogram): add Ideogram 4.6 to the Ideogram Text to Image, Edit and Precise Edit nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17854
> * Update workflow templates to v0.11.112 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/17856
> …

### [v0.46.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.46.0)
<sub>2026-11-18 · 1mo ago</sub>

> **What's Changed**
> * [Partner Nodes] feat(LTX): add AlphaGen, SDR to HDR, Reframe and Upscale nodes by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17664
> * [Partner Nodes] feat(MiniMax): add MiniMax H3 Image node by @bigcat88 in https://github.com/Comfy-Org/ComfyUI/pull/17661
> * Update workflow templates to v0.11.106 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/17668
> * Fix for some workflows not working properly. by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/17675
> * Conform Concatenate Video clips to the first clip's frame rate and audio (FRONT-3775) by @jtydhr88 in https://github.com/Comfy-Org/ComfyUI/pull/17621
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [Make GetImageSize work with images and masks. (#18719)](https://github.com/Comfy-Org/ComfyUI/commit/cf82f2ac9899a04303c1b7cdbbfb17e5c74d0733) | comfyanonymous |
| 2026-12-28 | [[Partner Nodes] fix(Tencent): return GLB from Hy3D 3D Part and add Po…](https://github.com/Comfy-Org/ComfyUI/commit/f0c5e28f8d8e083bff003c144175964b94e40eaf) | bigcat88 |
| 2026-12-28 | [[Partner Nodes] feat(Google): move Nano Banana nodes to Comfy Router …](https://github.com/Comfy-Org/ComfyUI/commit/f62c5509f4d076c5981c37f3c1289c53bced039a) | bigcat88 |
| 2026-12-28 | [Make ImageFlip work with masks. (#18708)](https://github.com/Comfy-Org/ComfyUI/commit/b893c8950700d42762c6ce08dbd7acf659a384be) | comfyanonymous |
| 2026-12-27 | [Bump comfyui-frontend-package to 1.62.4 (#18692)](https://github.com/Comfy-Org/ComfyUI/commit/798b234e81e0ef4de497c88937c9bacc536d6986) | comfy-pr-bot |
| 2026-12-27 | [Switch lanczos to use pytorch code when present instead of pillow. (#…](https://github.com/Comfy-Org/ComfyUI/commit/3640a9fa3db75e9cfc47a5f6f80e20f0ed6008ed) | comfyanonymous |
| 2026-12-25 | [Add RAVU as one of the standard upscaling methods. (#18674)](https://github.com/Comfy-Org/ComfyUI/commit/42fcf290e59d10fc02f0ffeda9a2be8232402b88) | comfyanonymous |
| 2026-12-25 | [[Partner Nodes] fix: poll Topaz, HitPaw and HappyWan videos for 4h (#…](https://github.com/Comfy-Org/ComfyUI/commit/9d14e3326bcb3e7ada2afbd12ec6d19cd92c9935) | bigcat88 |
| 2026-12-24 | [Update readme with some new models. (#18673)](https://github.com/Comfy-Org/ComfyUI/commit/f9d2c1082613bce3cbf0c41a8285bc6a91a9f9a6) | comfyanonymous |
| 2026-12-24 | [perf(assets): skip the total count when include_total=false (#18344)](https://github.com/Comfy-Org/ComfyUI/commit/934c2c68a64adcc0e4b7dce23a1fb3f203704556) | jaeone94 |

[See all commits ↗](https://github.com/Comfy-Org/ComfyUI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Comfy-Org/ComfyUI.git
```
