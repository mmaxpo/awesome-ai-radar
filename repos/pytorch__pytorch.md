# pytorch/pytorch

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/pytorch/pytorch)

> Tensors and Dynamic neural networks in Python with strong GPU acceleration

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | The leading deep-learning framework |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 105.9k |
| 🍴 **Forks** | 30.7k |
| 🐞 **Open issues + PRs** | [19.0k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 27% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1709.1 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — PyTorch 2.15.0 Release
<sub>2026-10-28 · 1mo ago</sub>

> **PyTorch 2.15.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

### [v2.14.1](https://github.com/pytorch/pytorch/releases/tag/v2.14.1) — PyTorch 2.14.1 Release
<sub>2026-09-30 · 2mo ago</sub>

> This release is meant to fix the following regressions and silent correctness issues:
> **Silent correctness fixes**
> - Fix incorrect `torch.linalg.lstsq` solutions on MPS for complex batched underdetermined systems ([#196113](https://github.com/pytorch/pytorch/issues/196113)), fixed by [#196128](https://github.com/pytorch/pytorch/pull/196128)
> - Fix non-orthogonal `U` and inaccurate small singular values from `torch.linalg.svd` on MPS for rank-deficient and ill-conditioned inputs ([#196112](https://github.com/pytorch/pytorch/issues/196112)), fixed by [#196139](https://github.com/pytorch/pytorch/pull/196139) and [#199063](https://github.com/pytorch/pytorch/pull/199063)
> - Update the CUDA 13.2 Linux binaries to CUDA 13.2.2 ([#196351](https://github.com/pytorch/pytorch/pull/196351)). This NVIDIA update resolves two critical issues that could produce incorrect results ([CUDA 13.2.2 release notes](https://docs.nvidia.com/cuda/archive/13.2.2/cuda-toolkit-release-notes/index.html#overview)):
>   - cuBLAS: `cublasLtMatmul()` could ignore tensor-wide scaling for NVFP4 matrix multiplications (introduced in CUDA 13.2 Update 1)
> …

### [v2.14.0](https://github.com/pytorch/pytorch/releases/tag/v2.14.0) — PyTorch 2.14.0 Release
<sub>2026-09-02 · 3mo ago</sub>

> **PyTorch 2.14.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

### [v2.13.0](https://github.com/pytorch/pytorch/releases/tag/v2.13.0) — PyTorch 2.13.0 Release
<sub>2026-07-08 · 4mo ago</sub>

> **PyTorch 2.13.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

### [v2.12.1](https://github.com/pytorch/pytorch/releases/tag/v2.12.1) — PyTorch 2.12.1 Release, bug fix release
<sub>2026-06-18 · 5mo ago</sub>

> This release is meant to fix the following regressions and silent correctness issues:
> **Regression fixes**
> - Fix nondeterministic outputs in test_batch_invariance with FLASH_ATTN on NVIDIA B200 GPUs ([#181248](https://github.com/pytorch/pytorch/issues/181248)), fixed by updating Triton to 3.7.1 ([#186814](https://github.com/pytorch/pytorch/pull/186814))
> - Fix illegal memory access in the Triton convolution2d_bwd_weight kernel on B100/B200 (sm100) GPUs ([#187081](https://github.com/pytorch/pytorch/issues/187081)), fixed by updating Triton to 3.7.1 ([#186814](https://github.com/pytorch/pytorch/pull/186814))
> - Fix fill_ on byte-dtype views with misaligned storage offset ([#186821](https://github.com/pytorch/pytorch/pull/186821))
> **Releng / Build**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [[TEST] Use zero tolerances for MXFP8 Inductor Opinfo tests (#206346)](https://github.com/pytorch/pytorch/commit/2bb6b797f5849961dea529491340c6ae6921fd4e) | eqy |
| 2026-12-03 | [[dynamic shapes] fix crash in python_mod (#206272)](https://github.com/pytorch/pytorch/commit/babbbe1b2181b022f8c20577df4a5b7cb1147141) | khushi-411 |
| 2026-12-03 | [Add PadMM AutoHeuristic for GB300 (#207333)](https://github.com/pytorch/pytorch/commit/c81e4c212032f2d013441809fe5b8252a4e71704) | AmesingFlank |
| 2026-12-03 | [[Inductor][PDL] Do not let a possibly empty kernel clear the PDL runn…](https://github.com/pytorch/pytorch/commit/32c8ae2641a7272d4518d83d3fba1a4719e486a8) | shino16 |
| 2026-12-03 | [[XPU] Make the test memory-leak check work on any accelerator, not ju…](https://github.com/pytorch/pytorch/commit/d4555e30a68dce5944712ee13d5e01ca0095d389) | xuhancn |
| 2026-12-03 | [[inductor] Allow a minimum-size block in coalescing tiling analysis (…](https://github.com/pytorch/pytorch/commit/5fa1beab30eb94df68a1298d3563d6b30439abb2) | danpog |
| 2026-12-03 | [[XPU] Enable test_max_reads_limits_fusion on XPU (#206873)](https://github.com/pytorch/pytorch/commit/01accc878adc89a899f39fe5aff8b93f8681239b) | ZhaoqiongZ |
| 2026-12-03 | [[Feature Refactoring] Reject unbalanced autocast dtype/enabled; cover…](https://github.com/pytorch/pytorch/commit/b4ab2a22ce708ef8a769109016f5786a1dcfec72) | SHIHAIFENG15 |
| 2026-12-03 | [[ci] Add distributed-rdma workflow: single-node multi-NIC transport t…](https://github.com/pytorch/pytorch/commit/5db8822230cf2fd1576ddff7e2abbced166fd20c) | d4l3k |
| 2026-12-03 | [[transport] Drop enable_prog_thread from NIXL notification test (#207…](https://github.com/pytorch/pytorch/commit/d92c4f697bb0d0069678a35f89b49d76a35d7fd8) | d4l3k |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
