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
| 🍴 **Forks** | 877 |
| 🐞 **Open issues + PRs** | [659](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 179.0 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — ModelOpt 0.48.1 Release
<sub>2026-12-09 · 5d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.48.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1rc0) _(pre-release)_
<sub>2026-12-09 · 5d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.48.1rc0/nvidia_modelopt-0.48.1rc0-py3-none-any.whl"
> ```

### [0.49.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0) — ModelOpt 0.49.0 Release
<sub>2026-12-09 · 5d ago</sub>

> **New Features**
> **Quantization - ONNX**
> - The Windows ONNX LLM quantization example supports text calibration for hybrid decoder inputs, including embedding-only exports and linear-attention states, and keeps small constants inline when exporting external weights. Install the example requirements with Transformers `>=5.5,<5.19` (previously `<5.0.0`).
> - Add opt-in `awqlite_reuse_activations` (default: False) to share calibration activations across adjacent weights with the same input in per-node ONNX AWQ Lite/Full. For stochastic graphs, enabling reuse shares captured samples across those weights.
> - ONNX AutoTune can now upload its remote safety engine to a chosen path with `autotune_remote_model_path` / `--autotune_remote_model_path` (`--remote_model_path` in the AutoTune CLI); its unique temporary filename remains the default.
> - On Linux x86-64, the ONNX extra now selects ONNX Runtime 1.30.x and CUDA 13 packages by default. GPU calibration requires a compatible CUDA 13 runtime and driver; other platforms retain their existing dependency selections.
> …

### [0.49.0rc2](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc2) _(pre-release)_
<sub>2026-12-08 · 5d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc2/nvidia_modelopt-0.49.0rc2-py3-none-any.whl"
> ```

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 12d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [Fix per-stage recompute hook crash on KD-converted VLMs (#3856)](https://github.com/NVIDIA/Model-Optimizer/commit/e64b98bf6b3a352078a5593959914681f0ef1d10) | younes-hourri |
| 2026-12-14 | [Export PRQ weights to unified HF checkpoints (#3809)](https://github.com/NVIDIA/Model-Optimizer/commit/1069db83bf52cdfbe73ae0d84c6b7f8a0312c33f) | Fridah-nv |
| 2026-12-14 | [Fix VLM data collator for batches of unequal-length samples (#3857)](https://github.com/NVIDIA/Model-Optimizer/commit/4c67b9dfbb63d40fac41eef6700e07ac76ab1220) | yeyu-nvidia |
| 2026-12-14 | [Generate responses and the teacher policy in one vLLM pass for extern…](https://github.com/NVIDIA/Model-Optimizer/commit/43c425ae79224b6dcf05153348a39b84a469fc66) | phicksy |
| 2026-12-14 | [[4/12] SoloSpec: the objective and the solospec mode (#3837)](https://github.com/NVIDIA/Model-Optimizer/commit/ad29af54820738876157ea7121cb5cf181e3698f) | h-guo18 |
| 2026-12-14 | [[chore]: weekly bump of uv.lock on main (2026-12-14) (#3855)](https://github.com/NVIDIA/Model-Optimizer/commit/fb3b3f26082a6a1e1b448bb31e2dec574d137e10) | github-actions[bot] |
| 2026-12-14 | [[3/12] SoloSpec: the draft pass, and NemotronH's spec and state advan…](https://github.com/NVIDIA/Model-Optimizer/commit/4c130937b32259cc3c9b5442a47506d1956d0d6c) | h-guo18 |
| 2026-12-14 | [[2/12] SoloSpec: the mode config, the per-model spec section and the …](https://github.com/NVIDIA/Model-Optimizer/commit/6f32ad3398f02b547c78606c6a88f433627aaeee) | h-guo18 |
| 2026-12-14 | [[OMNIML-6281] Deploy-test DeepSeek-V4.1-Flash-1017 and V4-Pro-0813 NV…](https://github.com/NVIDIA/Model-Optimizer/commit/478cd12cad8f313736a67405ff7336b0f2ea9348) | yingguo-trt |
| 2026-12-13 | [[4/5] Integrate native MTP boosting into speculative training (#3620)](https://github.com/NVIDIA/Model-Optimizer/commit/66422a195996351edbe8a1fdbe63353338b241b2) | talorabr |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
