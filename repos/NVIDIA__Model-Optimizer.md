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
| 🍴 **Forks** | 883 |
| 🐞 **Open issues + PRs** | [669](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 187.8 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — ModelOpt 0.48.1 Release
<sub>2026-12-09 · 8d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.48.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1rc0) _(pre-release)_
<sub>2026-12-09 · 8d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.48.1rc0/nvidia_modelopt-0.48.1rc0-py3-none-any.whl"
> ```

### [0.49.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0) — ModelOpt 0.49.0 Release
<sub>2026-12-09 · 8d ago</sub>

> **New Features**
> **Quantization - ONNX**
> - The Windows ONNX LLM quantization example supports text calibration for hybrid decoder inputs, including embedding-only exports and linear-attention states, and keeps small constants inline when exporting external weights. Install the example requirements with Transformers `>=5.5,<5.19` (previously `<5.0.0`).
> - Add opt-in `awqlite_reuse_activations` (default: False) to share calibration activations across adjacent weights with the same input in per-node ONNX AWQ Lite/Full. For stochastic graphs, enabling reuse shares captured samples across those weights.
> - ONNX AutoTune can now upload its remote safety engine to a chosen path with `autotune_remote_model_path` / `--autotune_remote_model_path` (`--remote_model_path` in the AutoTune CLI); its unique temporary filename remains the default.
> - On Linux x86-64, the ONNX extra now selects ONNX Runtime 1.30.x and CUDA 13 packages by default. GPU calibration requires a compatible CUDA 13 runtime and driver; other platforms retain their existing dependency selections.
> …

### [0.49.0rc2](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc2) _(pre-release)_
<sub>2026-12-08 · 9d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc2/nvidia_modelopt-0.49.0rc2-py3-none-any.whl"
> ```

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 16d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [Remove PGP key line from SECURITY.md (#3923)](https://github.com/NVIDIA/Model-Optimizer/commit/a74d041ba116f6a0c824a37108e6abcd5e59fd0f) | kevalmorabia97 |
| 2026-12-18 | [Use canonical LICENSE_HEADER in existing deploy_cases YAML files (#3908)](https://github.com/NVIDIA/Model-Optimizer/commit/639f0cba7fb0e60f7815e6b974552bbb4e1fedb7) | yingguo-trt |
| 2026-12-18 | [Fix int32 offset overflow in the NVFP4 FP8 scale sweep kernels (#3920)](https://github.com/NVIDIA/Model-Optimizer/commit/dbae63ecc154f2720774c9d2b98ea5c8b65af4a7) | MeileiJiang |
| 2026-12-17 | [Cap PyTorch below 2.16 to prevent quantization import failures (#3913)](https://github.com/NVIDIA/Model-Optimizer/commit/0b7b2c1471416a2c63cd55f72a4dba331cbd061d) | chadvoegele |
| 2026-12-17 | [Add hierarchical LM head router training for speculative-decoding dra…](https://github.com/NVIDIA/Model-Optimizer/commit/06e6fc92b043462e74a5f48d2b468ea6ad159bf9) | yeyu-nvidia |
| 2026-12-17 | [Fix engine_args path in the Lightning DSpark PTQ recipes (#3818)](https://github.com/NVIDIA/Model-Optimizer/commit/2d0eafb66ab26e4638eb78fbf0cf06c4e7c587f7) | yeyu-nvidia |
| 2026-12-17 | [Add NVFP4 deployment cases for DeepSeek-V4/V4.1, Qwen3.5/3.6, MiniMax…](https://github.com/NVIDIA/Model-Optimizer/commit/85ded84cf1ee9d1f870750c379aa3cd2de95ff74) | yingguo-trt |
| 2026-12-17 | [Add NVFP4 deployment cases for Muse-Glimmer-30B, Mistral-Medium-3.5-1…](https://github.com/NVIDIA/Model-Optimizer/commit/06c3449b99fe92af38e754d7b1b98e7cc734ae80) | yingguo-trt |
| 2026-12-17 | [[Test] Increase default timeout for Hugging Face deployment tests (#3…](https://github.com/NVIDIA/Model-Optimizer/commit/526888d00039e047539f3a42c719264de798f18b) | yingguo-trt |
| 2026-12-17 | [[3/5] Evaluation guidance for NeMo Gym only: interpret and verify, ru…](https://github.com/NVIDIA/Model-Optimizer/commit/8920cd47c9043065243afd483babe03ad1d85687) | juhi10071998 |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
