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
| ⭐ **Stars** | 106.1k |
| 🍴 **Forks** | 30.3k |
| 🐞 **Open issues + PRs** | [19.4k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1748.7 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · today</sub>

> **PyTorch 2.16.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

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

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [[XPU] Add backward_dtypesIfXPU to _flash_attention_forward OpInfo (#2…](https://github.com/pytorch/pytorch/commit/a819409758bdd390d5556dd73486e4b4cf401040) | pponikox |
| 2026-12-18 | [Update Arm copyright years in LICENSE file (#206692)](https://github.com/pytorch/pytorch/commit/61bc2632ca20dd02c3f7e15bc74833a59776ec6a) | nSircombe |
| 2026-12-18 | [[BE] Ship NCCL EP license notices from nccl-extensions checkout (#209…](https://github.com/pytorch/pytorch/commit/fa8b1e5f600a75dcbef414c06b57630bbd9c3ca3) | malfet |
| 2026-12-18 | [[aot_export] Log fw_metadata to the trace instead of printing it in e…](https://github.com/pytorch/pytorch/commit/7df286138059532907fd06a1c76c8350107ec5ba) | deepujain |
| 2026-12-18 | [[XPU] Skip unsupported complex scatter_reduce cases on XPU in test_to…](https://github.com/pytorch/pytorch/commit/186ea5a71010f50a5d79b3d1b2f3c79c9dcb8d66) | pponikox |
| 2026-12-18 | [Fix `matmul(vector, matrix, out=)` resizing a correctly shaped `out` …](https://github.com/pytorch/pytorch/commit/98992b77032b8a7d2168a2da47595c48da80faa7) | bhargavchintam |
| 2026-12-18 | [[Windows] Detect numel overflow on MSVC without rejecting valid tenso…](https://github.com/pytorch/pytorch/commit/41a2876c6d86e5644f4b683e0d1b49be40d9b144) | xieofxie |
| 2026-12-18 | [Add a generic API torch.accelerator.ipc_collect (#206234)](https://github.com/pytorch/pytorch/commit/edb2853e67e495475385e25f9136ced52ea74f44) | guangyey |
| 2026-12-18 | [[Test Refactor] Generalize TestMultiprocessingCUDA in test_multiproce…](https://github.com/pytorch/pytorch/commit/e81a147e0c02cc13ba457ddb827608b84549c36b) | guangyey |
| 2026-12-18 | [Revert "[inductor] Release autotune subprocess memory once it goes id…](https://github.com/pytorch/pytorch/commit/f1d5663e8419b17efce995cb80c8b28953350042) | pytorchmergebot |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
