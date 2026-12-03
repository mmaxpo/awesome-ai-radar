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
| ⭐ **Stars** | 5.7k |
| 🍴 **Forks** | 848 |
| 🐞 **Open issues + PRs** | [635](https://github.com/NVIDIA/Model-Optimizer/issues) |
| 💻 **Languages** | Python 98% · Shell 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | — |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2024-04-23 |
| 📦 **Latest release** | [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — 2026-11-06 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 233.0 MB |
| 🌐 **Website** | https://nvidia.github.io/Model-Optimizer/ |

## 📦 Recent releases

### [0.49.0rc1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc1) _(pre-release)_
<sub>2026-12-01 · yesterday</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc1/nvidia_modelopt-0.49.0rc1-py3-none-any.whl"
> ```

### [0.49.0rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.49.0rc0) _(pre-release)_
<sub>2026-11-16 · 16d ago</sub>

> Install this pre-release version using:
> ```bash
> pip install "nvidia-modelopt[all] @ https://github.com/NVIDIA/Model-Optimizer/releases/download/0.49.0rc0/nvidia_modelopt-0.49.0rc0-py3-none-any.whl"
> ```

### [0.47.1](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1) — ModelOpt 0.47.1 Release
<sub>2026-11-06 · 26d ago</sub>

> **Bug Fixes**
> - Fix NVFP4 fake quantization (e.g. ``NVFP4_DEFAULT_CFG``) with Triton 3.9, as in the PyTorch 26.11 container, on GPUs with compute capability 8.9 or newer: it failed with ``NotImplementedError: Block pointers have been removed in favor of the tensor descriptor API``.

### [0.47.1rc0](https://github.com/NVIDIA/Model-Optimizer/releases/tag/0.47.1rc0) _(pre-release)_
<sub>2026-11-05 · 27d ago</sub>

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
| 2026-12-03 | [Fix grouped per-channel amax and sparse SwiGLU masks at another TP si…](https://github.com/NVIDIA/Model-Optimizer/commit/d5722cd651ae259eba5eb3822cb842b3cf4364ac) | kevalmorabia97 |
| 2026-12-02 | [Stop recompiling Triton attention for every skip-softmax threshold (#…](https://github.com/NVIDIA/Model-Optimizer/commit/11e29689950e73027bfce1123b956cf0bfbda722) | kaix-nv |
| 2026-12-02 | [[OMNIML-6461] [4/7] Bind a distributed AutoQuantize search's checkpoi…](https://github.com/NVIDIA/Model-Optimizer/commit/8552088a4d7e72b66c6040a5c3deff35c940d4a2) | shengliangxu |
| 2026-12-02 | [[1/4] AutoQuantize: count up_proj of non-gated fused experts in the c…](https://github.com/NVIDIA/Model-Optimizer/commit/72da1d2b827d46447bf348bf620b586e3cc9993d) | meenchen |
| 2026-12-02 | [Evaluating Models Efficiently During Optimization Experiments (#3270)](https://github.com/NVIDIA/Model-Optimizer/commit/d646b19fa7cbdba32fc78b1885a25002375d1711) | danielkorzekwa |
| 2026-12-02 | [Refuse AWQ / SmoothQuant pre_quant_scale in Megatron export, incl. we…](https://github.com/NVIDIA/Model-Optimizer/commit/15a578904c64b9885937c58b2463b9a508521806) | kevalmorabia97 |
| 2026-12-02 | [[NVBug 7128507] Plan an MTP checkpoint whole when the distribution is…](https://github.com/NVIDIA/Model-Optimizer/commit/189a0b9ef0bf72d0404c01bebbf33a8e762a9e06) | juhi10071998 |
| 2026-12-02 | [Let a custom quantization backend convert its quantizers for Hugging …](https://github.com/NVIDIA/Model-Optimizer/commit/f69ba34748fac6e1f40a992751f63accb3780448) | sychen52 |
| 2026-12-02 | [[NVBug 7130697] Keep source config field names in remote-code HF expo…](https://github.com/NVIDIA/Model-Optimizer/commit/7ceba3d50a2b0e8847253b7410053391b9b4f537) | juhi10071998 |
| 2026-12-01 | [[OMNIML-5967] [2/6] [1/2] Coordinate FSDP2 owner access and failure c…](https://github.com/NVIDIA/Model-Optimizer/commit/98a852cb5a941131f11f96a1cb0519b9d2f91033) | Separius |

[See all commits ↗](https://github.com/NVIDIA/Model-Optimizer/commits)

## ⬇️ Get it

```bash
git clone https://github.com/NVIDIA/Model-Optimizer.git
```
