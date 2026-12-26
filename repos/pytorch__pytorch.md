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
| ⭐ **Stars** | 106.4k |
| 🍴 **Forks** | 30.4k |
| 🐞 **Open issues + PRs** | [19.7k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1762.6 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 8d ago</sub>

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
| 2026-12-26 | [[Testcase Refactoring] Add hw_classification labels to flight recorde…](https://github.com/pytorch/pytorch/commit/e96e6a9e618ed8432e4f1ac8290841d2270f6e28) | zjq-86 |
| 2026-12-26 | [[Testcase Refactoring] Split test_functional_differentials by hardwar…](https://github.com/pytorch/pytorch/commit/49ce6559a1a31e42acdd94e9320db4ef73dced76) | twthighd |
| 2026-12-26 | [[Testcase Refactoring][FSDP] Decouple ignored-module tests from accel…](https://github.com/pytorch/pytorch/commit/b97eaadf2d2a4851eb9e742bc3c60075c4fd6b11) | danieldale2026 |
| 2026-12-26 | [[Testcase Refactoring] Add hardware classification for test_compute_c…](https://github.com/pytorch/pytorch/commit/5d7c368c376af66161a0158de810b5dbd1a67d06) | kurt739910017 |
| 2026-12-26 | [[Testcase Refactoring][FSDP] Decouple optimizer state tests from acce…](https://github.com/pytorch/pytorch/commit/71b970bc905ec13a544318cee900b5d488f9fcfc) | danieldale2026 |
| 2026-12-26 | [[Testcase Refactoring] Switch test_functional_api to the shared with_…](https://github.com/pytorch/pytorch/commit/b528a3f63e2df8a18e5ef38418b0dc5873468bcc) | twthighd |
| 2026-12-26 | [[compile] add fake impl for cudnn_ctc_loss (#205670)](https://github.com/pytorch/pytorch/commit/c74fdfee9ad3063705ff80ea2736b6be2f304b24) | khushi-411 |
| 2026-12-26 | [[dynamo] Only look at submodules to find nested graphs (#211179)](https://github.com/pytorch/pytorch/commit/cdc2404c7f911c9c3b23eddf093e23501ec5f08f) | bobrenjc93 |
| 2026-12-26 | [[dynamo] Cache the encoded source locations of instructions (#211169)](https://github.com/pytorch/pytorch/commit/e66161b4756f32ad77c86d5ec984bae2141c5d0f) | bobrenjc93 |
| 2026-12-26 | [[aot_autograd] Don't import networkx before it's needed (#211168)](https://github.com/pytorch/pytorch/commit/13ad733645822ab20161fccf9f589d4e2851a994) | bobrenjc93 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
