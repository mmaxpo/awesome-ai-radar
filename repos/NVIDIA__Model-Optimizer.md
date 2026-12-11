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
| 🍴 **Forks** | 875 |
| 🐞 **Open issues + PRs** | [641](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 179.7 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — ModelOpt 0.48.1 Release
<sub>2026-12-09 · 2d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.48.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1rc0) _(pre-release)_
<sub>2026-12-09 · 2d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.48.1rc0/nvidia_modelopt-0.48.1rc0-py3-none-any.whl"
> ```

### [0.49.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0) — ModelOpt 0.49.0 Release
<sub>2026-12-09 · yesterday</sub>

> **New Features**
> **Quantization - ONNX**
> - The Windows ONNX LLM quantization example supports text calibration for hybrid decoder inputs, including embedding-only exports and linear-attention states, and keeps small constants inline when exporting external weights. Install the example requirements with Transformers `>=5.5,<5.19` (previously `<5.0.0`).
> - Add opt-in `awqlite_reuse_activations` (default: False) to share calibration activations across adjacent weights with the same input in per-node ONNX AWQ Lite/Full. For stochastic graphs, enabling reuse shares captured samples across those weights.
> - ONNX AutoTune can now upload its remote safety engine to a chosen path with `autotune_remote_model_path` / `--autotune_remote_model_path` (`--remote_model_path` in the AutoTune CLI); its unique temporary filename remains the default.
> - On Linux x86-64, the ONNX extra now selects ONNX Runtime 1.30.x and CUDA 13 packages by default. GPU calibration requires a compatible CUDA 13 runtime and driver; other platforms retain their existing dependency selections.
> …

### [0.49.0rc2](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc2) _(pre-release)_
<sub>2026-12-08 · 2d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc2/nvidia_modelopt-0.49.0rc2-py3-none-any.whl"
> ```

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 9d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [[launcher] query: drop truncated and empty rows; record enable_thinki…](https://github.com/NVIDIA/Model-Optimizer/commit/2d4efa1e8a8bbc726079cf5e650813f930b66181) | Zhehao-Hu |
| 2026-12-11 | [Add export_megatron_speculative_draft for Megatron EAGLE-3 drafts (#3…](https://github.com/NVIDIA/Model-Optimizer/commit/fc5e81dc2165811b5352a0fc986ba1f2a9fce7c3) | kevalmorabia97 |
| 2026-12-11 | [Pin model-card downloads in the evaluation skill and stop pre-trustin…](https://github.com/NVIDIA/Model-Optimizer/commit/4c44a98161c0122817c7bda9fe0233f15e29fea3) | kevalmorabia97 |
| 2026-12-11 | [[minor][fix] Round FP8 E4M3 casts in Triton kernels to nearest on sm_…](https://github.com/NVIDIA/Model-Optimizer/commit/be1bfe5af2643c7746b826b0d705f4cd63c23b66) | Fridah-nv |
| 2026-12-11 | [Fix dflash_freeze_base_model=False never training the base (DFlash, D…](https://github.com/NVIDIA/Model-Optimizer/commit/4a4b4c6a933accd064079bf719fb8952ca98f83d) | yeyu-nvidia |
| 2026-12-10 | [Calibrate MTP heads that the model forward skips (#3701)](https://github.com/NVIDIA/Model-Optimizer/commit/3183e37d81874920b73200d48733263a11dbed7c) | meenchen |
| 2026-12-10 | [Add an opt-in q_fp8_cast unit that casts the attention query to FP8 (…](https://github.com/NVIDIA/Model-Optimizer/commit/a5a141483767de9a67129782fe325783bbca887d) | mxinO |
| 2026-12-10 | [Warn when exporting MoE experts quantized in more than one format (#3…](https://github.com/NVIDIA/Model-Optimizer/commit/377b40e7e0052f3e5dc71d5b3cd26bb2ea7bdb65) | kevalmorabia97 |
| 2026-12-10 | [[NVBug 7221487] Update torch and transformers versions in Windows exa…](https://github.com/NVIDIA/Model-Optimizer/commit/b6362e853541b5ac8b6b576c76302749648eedb5) | aimee-hou |
| 2026-12-10 | [fix: name LiLiCorr reranker MLPs as the serving loaders do (#3061)](https://github.com/NVIDIA/Model-Optimizer/commit/bdccf223ec8334c6dd15d78ad91d7777683ed9b2) | yeyu-nvidia |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
