# NVIDIA/Model-Optimizer

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/NVIDIA/Model-Optimizer)

> A unified library of SOTA model optimization techniques like quantization, distillation, pruning, neural architecture search, speculative decoding, etc. It compresses deep learning models for downstream deployment frameworks like TensorRT-LLM, TensorRT, vLLM, etc. to optimize inference speed.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Quantize and optimize models for local hardware |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 5.8k |
| 🍴 **Forks** | 879 |
| 🐞 **Open issues + PRs** | [662](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 184.3 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — ModelOpt 0.48.1 Release
<sub>2026-12-09 · 7d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.48.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1rc0) _(pre-release)_
<sub>2026-12-09 · 7d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.48.1rc0/nvidia_modelopt-0.48.1rc0-py3-none-any.whl"
> ```

### [0.49.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0) — ModelOpt 0.49.0 Release
<sub>2026-12-09 · 7d ago</sub>

> **New Features**
> **Quantization - ONNX**
> - The Windows ONNX LLM quantization example supports text calibration for hybrid decoder inputs, including embedding-only exports and linear-attention states, and keeps small constants inline when exporting external weights. Install the example requirements with Transformers `>=5.5,<5.19` (previously `<5.0.0`).
> - Add opt-in `awqlite_reuse_activations` (default: False) to share calibration activations across adjacent weights with the same input in per-node ONNX AWQ Lite/Full. For stochastic graphs, enabling reuse shares captured samples across those weights.
> - ONNX AutoTune can now upload its remote safety engine to a chosen path with `autotune_remote_model_path` / `--autotune_remote_model_path` (`--remote_model_path` in the AutoTune CLI); its unique temporary filename remains the default.
> - On Linux x86-64, the ONNX extra now selects ONNX Runtime 1.30.x and CUDA 13 packages by default. GPU calibration requires a compatible CUDA 13 runtime and driver; other platforms retain their existing dependency selections.
> …

### [0.49.0rc2](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc2) _(pre-release)_
<sub>2026-12-08 · 8d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc2/nvidia_modelopt-0.49.0rc2-py3-none-any.whl"
> ```

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 15d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [Add NVFP4 deployment cases for DeepSeek-V4/V4.1, Qwen3.5/3.6, MiniMax…](https://github.com/NVIDIA/Model-Optimizer/commit/85ded84cf1ee9d1f870750c379aa3cd2de95ff74) | yingguo-trt |
| 2026-12-17 | [Add NVFP4 deployment cases for Muse-Glimmer-30B, Mistral-Medium-3.5-1…](https://github.com/NVIDIA/Model-Optimizer/commit/06c3449b99fe92af38e754d7b1b98e7cc734ae80) | yingguo-trt |
| 2026-12-17 | [[Test] Increase default timeout for Hugging Face deployment tests (#3…](https://github.com/NVIDIA/Model-Optimizer/commit/526888d00039e047539f3a42c719264de798f18b) | yingguo-trt |
| 2026-12-17 | [[3/5] Evaluation guidance for NeMo Gym only: interpret and verify, ru…](https://github.com/NVIDIA/Model-Optimizer/commit/8920cd47c9043065243afd483babe03ad1d85687) | juhi10071998 |
| 2026-12-16 | [Batch NVFP4 weight fake quantization in Transformer Engine GroupedLin…](https://github.com/NVIDIA/Model-Optimizer/commit/1f8b1abc0a93c69d31bfd80be359c32276d2b269) | sychen52 |
| 2026-12-16 | [docs: add DSV4 IQ2_XXS blog to Latest News (#3898)](https://github.com/NVIDIA/Model-Optimizer/commit/c8f8998be800b7a9a3e52b11db3ef63b43c807bf) | hychiang-git |
| 2026-12-16 | [Add optional chunked KL and preserve distillation logits (#3413)](https://github.com/NVIDIA/Model-Optimizer/commit/7446eac6630ef59f666d2d2d6bd4d55102e10aa8) | yueshen2016 |
| 2026-12-16 | [Add opt-in GPU-efficient mode for agentic evals to the evaluation ski…](https://github.com/NVIDIA/Model-Optimizer/commit/1226ccc46574c8bf5c2b5f34c175079ab07ab36e) | cjluo-nv |
| 2026-12-16 | [[2/3] [OMNIML-6340] Add quantize_iq_gsq and GPTQ capture (#3288)](https://github.com/NVIDIA/Model-Optimizer/commit/7e23b9d60cad74e77215c1e826bd1eb9c9f3aae0) | ajrasane |
| 2026-12-16 | [specdec_bench: DFlash --block_size on vLLM is the block size minus 1 …](https://github.com/NVIDIA/Model-Optimizer/commit/47477de9d26c2866bfc330b79e7b735c8ba52684) | Zhehao-Hu |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
