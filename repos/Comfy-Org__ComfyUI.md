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
| ⭐ **Stars** | 153.3k |
| 🍴 **Forks** | 18.5k |
| 🐞 **Open issues + PRs** | [6.0k](https://github.com/Comfy-Org/ComfyUI/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | GPL-3.0 |
| 🏷 **Topics** | `stable-diffusion` `pytorch` `ai` `python` `comfy` `comfyui` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2023-01-17 |
| 📦 **Latest release** | [v0.50.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.50.0) — 2026-12-23 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 110.1 MB |
| 🌐 **Website** | https://www.comfy.org/ |

## 📦 Recent releases

### [v0.50.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.50.0)
<sub>2026-12-23 · 3d ago</sub>

> **What's Changed**
> * Optimize resident quantized weights for GEMM by @rattus128 in https://github.com/Comfy-Org/ComfyUI/pull/17861
> * Fix portable release CI. by @comfyanonymous in https://github.com/Comfy-Org/ComfyUI/pull/18461
> * Update workflow templates to v0.11.136 by @comfyui-wiki in https://github.com/Comfy-Org/ComfyUI/pull/18463
> * Use comfy-kitchen mesh ops on HIP as well as CUDA by @0xDELUXA in https://github.com/Comfy-Org/ComfyUI/pull/17581
> * Support bundled DFlash M8/M16 decoding for Qwen by @rattus128 in https://github.com/Comfy-Org/ComfyUI/pull/18078
> …

### [v0.49.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.49.0)
<sub>2026-12-15 · 12d ago</sub>

> **Highlights**
> * ACE Music V1 Flash
> * Seemless Tiling nodes that work on many modern models to generate seemless textures. Use the "Seemless Tiling" and "Seemless Tiling (VAE)" nodes. Supported model families: Flux, Ideogram, Krea, MOSS, Qwen Image, Z image, Minimax Image.
> * Spark attention now works on GPUs as old as the 20 and 16 series. If you don't know what spark attention is try the "Model Sparse Attention" node in your favourite video workflow and enjoy the speed boost at the cost of some quality.
> * Various fixes, improvements and optimizations.
> **What's Changed**
> …

### [v0.48.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0)
<sub>2026-12-09 · 17d ago</sub>

> **Highlights**
> * Ideogram 4.6
> * Spark attention on both Nvidia and AMD: use the "Model Sparse Attention" node.
> * Fast PAN2
> * [38 layers yue 2 finetune](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B)
> * Direct3D-V3
> …

### [v0.47.0](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0)
<sub>2026-12-02 · 25d ago</sub>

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
| 2026-12-27 | [Switch lanczos to use pytorch code when present instead of pillow. (#…](https://github.com/Comfy-Org/ComfyUI/commit/3640a9fa3db75e9cfc47a5f6f80e20f0ed6008ed) | comfyanonymous |
| 2026-12-25 | [Add RAVU as one of the standard upscaling methods. (#18674)](https://github.com/Comfy-Org/ComfyUI/commit/42fcf290e59d10fc02f0ffeda9a2be8232402b88) | comfyanonymous |
| 2026-12-25 | [[Partner Nodes] fix: poll Topaz, HitPaw and HappyWan videos for 4h (#…](https://github.com/Comfy-Org/ComfyUI/commit/9d14e3326bcb3e7ada2afbd12ec6d19cd92c9935) | bigcat88 |
| 2026-12-24 | [Update readme with some new models. (#18673)](https://github.com/Comfy-Org/ComfyUI/commit/f9d2c1082613bce3cbf0c41a8285bc6a91a9f9a6) | comfyanonymous |
| 2026-12-24 | [perf(assets): skip the total count when include_total=false (#18344)](https://github.com/Comfy-Org/ComfyUI/commit/934c2c68a64adcc0e4b7dce23a1fb3f203704556) | jaeone94 |
| 2026-12-24 | [Skip frontend prereleases without dist.zip (#17462)](https://github.com/Comfy-Org/ComfyUI/commit/d51e0b502e359624dcd56175097055a8d8080158) | christian-byrne |
| 2026-12-24 | [feat: Support SDForcer (CORE-824) (#18610)](https://github.com/Comfy-Org/ComfyUI/commit/25c0ed2844592eb4cf4a49513dd3822c0d4991e5) | kijai |
| 2026-12-24 | [[Partner Nodes] feat(ByteDance): add 480p to Seedance 2.6 Flash (#18659)](https://github.com/Comfy-Org/ComfyUI/commit/d4cc7afb428f4ccb51ba8392c7e107e53a308e72) | bigcat88 |
| 2026-12-23 | [Make portable smaller by removing images from some templates. (#18661)](https://github.com/Comfy-Org/ComfyUI/commit/c7f421e4e2c63c4823047c0a51b123ce9a714f80) | comfyanonymous |
| 2026-12-23 | [[Partner Nodes] feat(BFL): update Flux Video Upscale to V2 (#18647)](https://github.com/Comfy-Org/ComfyUI/commit/0044fea85e9e7d1bfadddbcae4140d52c21fbdcc) | bigcat88 |

[See all commits ↗](https://github.com/Comfy-Org/ComfyUI/commits)

## ⬇️ Get it

```bash
git clone https://github.com/Comfy-Org/ComfyUI.git
```
