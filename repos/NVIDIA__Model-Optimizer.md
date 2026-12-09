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
| 🍴 **Forks** | 871 |
| 🐞 **Open issues + PRs** | [644](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 246.5 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.48.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.1rc0) _(pre-release)_
<sub>2026-12-09 · today</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.48.1rc0/nvidia_modelopt-0.48.1rc0-py3-none-any.whl"
> ```

### [0.49.0rc2](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc2) _(pre-release)_
<sub>2026-12-08 · today</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc2/nvidia_modelopt-0.49.0rc2-py3-none-any.whl"
> ```

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 7d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

### [0.49.0rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc0) _(pre-release)_
<sub>2026-11-16 · 23d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc0/nvidia_modelopt-0.49.0rc0-py3-none-any.whl"
> ```

### [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — ModelOpt 0.47.1 Release
<sub>2026-11-06 · 1mo ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [Refuse calibrated quantizer state a Megatron checkpoint wouldn't save…](https://github.com/NVIDIA/Model-Optimizer/commit/50735d9f830702ee6a14a10fb1e7c7fdefa71b2f) | kevalmorabia97 |
| 2026-12-09 | [Add stable Megatron-LM checkpoint hooks for ModelOpt state (#3791)](https://github.com/NVIDIA/Model-Optimizer/commit/f3713dd9b0d0de2da3d1808060d0848d1b088b04) | kevalmorabia97 |
| 2026-12-09 | [Add a skill that measures drafter acceptance length with AIPerf (#3411)](https://github.com/NVIDIA/Model-Optimizer/commit/d5b21416879c99b16eac527c606b72ae3119136e) | h-guo18 |
| 2026-12-09 | [[2/5] Prevent future-state leakage in HSM token alignment (#3573)](https://github.com/NVIDIA/Model-Optimizer/commit/2385726f4c387a5d0d116f50403fcae08e34e9d5) | talorabr |
| 2026-12-09 | [[1/5] Add native DeepSeek-V4 checkpoint conversion utilities (#3577)](https://github.com/NVIDIA/Model-Optimizer/commit/65826c0872f7ff70d58b50eafc0fb60f9a07ff2a) | talorabr |
| 2026-12-09 | [[OMNIML-6679] Add QAKTO loop-escape ablation (#3682)](https://github.com/NVIDIA/Model-Optimizer/commit/fd27ccf5b48538db4e60c7b241481d57ff49dd89) | danielkorzekwa |
| 2026-12-09 | [[3/4] Share main-model HF export configuration and checks (#3736)](https://github.com/NVIDIA/Model-Optimizer/commit/471cd83687a4b05a85ce0ebef947f8f61a50ae6d) | hychiang-git |
| 2026-12-09 | [[NVBug 7221080] Commit extensible KV-cache blocks during vLLM fakequa…](https://github.com/NVIDIA/Model-Optimizer/commit/2d66afcb22494c52607a268d2de7ae0b3309a0d9) | yingguo-trt |
| 2026-12-09 | [Warn when the Megatron-Bridge export example falls back to the deprec…](https://github.com/NVIDIA/Model-Optimizer/commit/93fdf94f4642de0236b5dbb21f91820eaa7bdd07) | kevalmorabia97 |
| 2026-12-09 | [Simulate the FP8 read of NVFP4 KV caches (fp8_upcast) and make it the…](https://github.com/NVIDIA/Model-Optimizer/commit/4281c4dcd4b083d671d6eb7f6b2a247f9097297b) | mxinO |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
