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
| ⭐ **Stars** | 5.9k |
| 🍴 **Forks** | 913 |
| 🐞 **Open issues + PRs** | [730](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 190.3 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.48.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1) — ModelOpt 0.48.1 Release
<sub>2026-12-09 · 23d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.48.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1rc0) _(pre-release)_
<sub>2026-12-09 · 23d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.48.1rc0/nvidia_modelopt-0.48.1rc0-py3-none-any.whl"
> ```

### [0.49.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0) — ModelOpt 0.49.0 Release
<sub>2026-12-09 · 23d ago</sub>

> **New Features**
> **Quantization - ONNX**
> - The Windows ONNX LLM quantization example supports text calibration for hybrid decoder inputs, including embedding-only exports and linear-attention states, and keeps small constants inline when exporting external weights. Install the example requirements with Transformers `>=5.5,<5.19` (previously `<5.0.0`).
> - Add opt-in `awqlite_reuse_activations` (default: False) to share calibration activations across adjacent weights with the same input in per-node ONNX AWQ Lite/Full. For stochastic graphs, enabling reuse shares captured samples across those weights.
> - ONNX AutoTune can now upload its remote safety engine to a chosen path with `autotune_remote_model_path` / `--autotune_remote_model_path` (`--remote_model_path` in the AutoTune CLI); its unique temporary filename remains the default.
> - On Linux x86-64, the ONNX extra now selects ONNX Runtime 1.30.x and CUDA 13 packages by default. GPU calibration requires a compatible CUDA 13 runtime and driver; other platforms retain their existing dependency selections.
> …

### [0.49.0rc2](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc2) _(pre-release)_
<sub>2026-12-08 · 24d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc2/nvidia_modelopt-0.49.0rc2-py3-none-any.whl"
> ```

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 1mo ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [[SpecDec] Preserve sampled training examples across transient streami…](https://github.com/NVIDIA/Model-Optimizer/commit/06d4f9248a729f137376fd40b186f879b54cb4ef) | adamkbaranowski |
| 2027-01-01 | [Build(deps): Bump the github-actions group across 2 directories with …](https://github.com/NVIDIA/Model-Optimizer/commit/354a73ab65dd415b7b6bd96f7bb7e8c3b6414f57) | dependabot[bot] |
| 2027-01-01 | [[4/4] mse/local_hessian: free the calibrators' copies of the weight b…](https://github.com/NVIDIA/Model-Optimizer/commit/ca2e5d8fbb0b7afc72f954e98595d4d33d93d16d) | meenchen |
| 2027-01-01 | [Fix ONNX Runtime on ARM64 and use ONNX Runtime 1.32 on Linux (#3961)](https://github.com/NVIDIA/Model-Optimizer/commit/26a8198a46860098f33570abd216d7238b0d643d) | haoxiz-nvidia |
| 2026-12-31 | [[SpecDec] Invalidate RDMA reads before overwriting a hidden-state slo…](https://github.com/NVIDIA/Model-Optimizer/commit/aaa472c1cc88b89fb2c155bb84b47a1bdb5b66b7) | adamkbaranowski |
| 2026-12-31 | [[SpecDec] Require sidecar confirmation before using streamed hidden s…](https://github.com/NVIDIA/Model-Optimizer/commit/76819ba782b301510f6467326db33a1b14e2c003) | adamkbaranowski |
| 2026-12-31 | [[SpecDec] Cache NIXL agents by sidecar host and port (#4019)](https://github.com/NVIDIA/Model-Optimizer/commit/b03503f86f08f3ed6c7f27afaa1d4fcd33190f92) | adamkbaranowski |
| 2026-12-31 | [[3/4] local_hessian: sum the per-block Hessians over data-parallel ra…](https://github.com/NVIDIA/Model-Optimizer/commit/f91ca52ad3c3d5343d62bbb6a2f5d9181cc0aefa) | meenchen |
| 2026-12-31 | [Save calibrated Hugging Face PTQ checkpoints before deployment export…](https://github.com/NVIDIA/Model-Optimizer/commit/5d2fa5585b2af3aedd034a884a01253c3c135fef) | sychen52 |
| 2026-12-31 | [Fix TensorRT parse of ONNX models over 2 GiB with empty initializers …](https://github.com/NVIDIA/Model-Optimizer/commit/1c6322d7b45d8a8781361b63578a89e21f911760) | jai17 |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
