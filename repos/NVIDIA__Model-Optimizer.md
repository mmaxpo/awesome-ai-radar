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
| 🍴 **Forks** | 865 |
| 🐞 **Open issues + PRs** | [642](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 245.5 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · 6d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

### [0.49.0rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc0) _(pre-release)_
<sub>2026-11-16 · 21d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc0/nvidia_modelopt-0.49.0rc0-py3-none-any.whl"
> ```

### [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — ModelOpt 0.47.1 Release
<sub>2026-11-06 · 1mo ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.47.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1rc0) _(pre-release)_
<sub>2026-11-05 · 1mo ago</sub>

> -

### [0.48.0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.48.0) — ModelOpt 0.48.0 Release
<sub>2026-11-02 · 1mo ago</sub>

> **New Features**
> **Sparsity**
> - Add skip-softmax calibration through vLLM for FlashAttention and FlashInfer, requiring `--validation_prompts_file` and validating serving sparsity on calibration and held-out prompts before exporting prefill/decode fits and their validation scope as `sparse_attention_config`. Calibration uses single-sequence, unchunked eager execution; serving preserves the calibrated 128-token KV-tile granularity and 128-row prefill Q tiles, autotunes only its execution schedule, and uses a smaller Q tile for one-token decode.
> - Sparse-only vLLM installs now reject unsupported DCP, DBO/ubatching, speculative decoding, and FULL mixed-batch CUDA graphs; calibrated decode also rejects FULL decode graphs.
> **Quantization**
> - Add metadata-only export specifications and non-mutating per-weight quantizer-state capture.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [Block on CodeRabbit Major and Critical findings only (#3785)](https://github.com/NVIDIA/Model-Optimizer/commit/5b7b3bce7e495f38ebcea17ace0e57a307308769) | kevalmorabia97 |
| 2026-12-08 | [fix(deploy): encode TensorRT 11 graph precision (#3550)](https://github.com/NVIDIA/Model-Optimizer/commit/80cd91e419908ce0c875f2ad9bb12112279f55d0) | joe-nv |
| 2026-12-08 | [Deprecate modelopt.torch.opt.plugins.mcore_dist_checkpointing with a …](https://github.com/NVIDIA/Model-Optimizer/commit/5780528c83eb541a6af6d3dfef2266e84b1c6d05) | kevalmorabia97 |
| 2026-12-08 | [[OMNIML-6689] Align Megatron MoE FC2 calibration with serving by defa…](https://github.com/NVIDIA/Model-Optimizer/commit/47353419cb01e8322b71dd7df993e662a46b69c3) | hychiang-git |
| 2026-12-08 | [fix(onnx): allow CPU PTQ without a CUDA device (#3549)](https://github.com/NVIDIA/Model-Optimizer/commit/282db57b281ac19f20117e5bee6a61a426556d1d) | joe-nv |
| 2026-12-08 | [[NVBug 7141993] Calibrate native FP8 linears on their scaled weights …](https://github.com/NVIDIA/Model-Optimizer/commit/aed25ca26e32ffa9468afad362092aba52077fe5) | cjluo-nv |
| 2026-12-08 | [Run custom backends' export converters under FSDP2 and expert paralle…](https://github.com/NVIDIA/Model-Optimizer/commit/2b33d15b9c0fb8a8a954c389c6305084917fc46c) | sychen52 |
| 2026-12-07 | [Validate streaming spec-dec runs end to end; serve the target alone i…](https://github.com/NVIDIA/Model-Optimizer/commit/c168be8d5ac09957ceecab9967b0565c8c440b24) | Zhehao-Hu |
| 2026-12-07 | [[OMNIML-6461] [7/7] Run hf_ptq's AutoQuantize recipes under torchrun …](https://github.com/NVIDIA/Model-Optimizer/commit/d32cffaf6c44b971d4b3a082b12209012e9013f5) | shengliangxu |
| 2026-12-07 | [[OMNIML-6461] [6/7] Run the KV-cache AutoQuantize search on expert-pa…](https://github.com/NVIDIA/Model-Optimizer/commit/7b234914071a76a9c3c81603f67e2f8bbddefb36) | shengliangxu |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
