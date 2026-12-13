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
| ⭐ **Stars** | 106.0k |
| 🍴 **Forks** | 30.6k |
| 🐞 **Open issues + PRs** | [19.5k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1739.4 MB |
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
<sub>2026-07-08 · 5mo ago</sub>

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
| 2026-12-13 | [[inductor] dual_index_dtype_kernels: allocate what only the int64 ver…](https://github.com/pytorch/pytorch/commit/8f7b4eabdf8df8d8f5751646ac91b595bda3e669) | laithsakka |
| 2026-12-13 | [[dynamo] Check every except tuple entry before matching (#208166)](https://github.com/pytorch/pytorch/commit/8a2756f38d66a29c4cf57ad6d2e0512b4ca052c4) | guilhermeleobas |
| 2026-12-13 | [[dynamo] Match CPython's errors for bad calls to hasattr, staticmetho…](https://github.com/pytorch/pytorch/commit/70c4ec4fbd068ea142f06fea3892e870f6e2ca5e) | guilhermeleobas |
| 2026-12-13 | [[dynamo] Match CPython's argument binding error messages (#208117)](https://github.com/pytorch/pytorch/commit/320f7180c5bcec8e205b8b47c0d33c4154698540) | guilhermeleobas |
| 2026-12-13 | [Revert "[aotautograd] Save the caller's tensor for inputs the backwar…](https://github.com/pytorch/pytorch/commit/70d21ec9d7f6084b58d2e297340998f5dd91a7f5) | pytorchmergebot |
| 2026-12-13 | [Revert "[aotautograd] Move merge_view_inputs's synthetic-base checks …](https://github.com/pytorch/pytorch/commit/50f3ca3b3fe9850bf8badb80e93de888bb5455c0) | pytorchmergebot |
| 2026-12-13 | [Revert "[aotautograd] Keep effect tokens in synthetic-base metadata (…](https://github.com/pytorch/pytorch/commit/5e5d050ffa63ead94b4a155c15e9476f918b08be) | pytorchmergebot |
| 2026-12-13 | [Revert "[inductor] Rewrite GEMMs on a copied strided activation into …](https://github.com/pytorch/pytorch/commit/7e3f1a702a6070ecc09f59463cdd85c02011e663) | pytorchmergebot |
| 2026-12-13 | [[RecordFunction] Don't uncount a thread twice at thread exit (#207237)](https://github.com/pytorch/pytorch/commit/b172ecc7bf24fb6ca0c3a48675cfe5bbaa2b92e2) | aorenste |
| 2026-12-13 | [[torchtitan hash update] update the pinned torchtitan hash (#209369)](https://github.com/pytorch/pytorch/commit/813cc14c6e2637a0d074b065dbb2db4fbf0ba6f8) | pytorchupdatebot |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
