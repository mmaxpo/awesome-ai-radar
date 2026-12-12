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
| 🍴 **Forks** | 30.6k |
| 🐞 **Open issues + PRs** | [19.5k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1745.7 MB |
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
| 2026-12-12 | [[DTensor] Keep the traced shape out of the __tensor_flatten__ ctx (#2…](https://github.com/pytorch/pytorch/commit/2beedd0fcbbf23b4060e419aa0d05d15d56dd105) | bobrenjc93 |
| 2026-12-12 | [[inductor] Serialize V.interpreter for subprocess compile (#204477)](https://github.com/pytorch/pytorch/commit/6cb25bd5f0448967c00719a0aefad76c084d952c) | shino16 |
| 2026-12-12 | [[auto_functionalize] Fix auto_functionalized_v2 crash when a mutable …](https://github.com/pytorch/pytorch/commit/90465c1a1ab63822479b2ea5d7a1ed5ee5152d3c) | Eureka0w0v0 |
| 2026-12-12 | [Validate xs leaf shapes in associative_scan (#208723)](https://github.com/pytorch/pytorch/commit/6a267176baa5a8f4dbaf2062018387c0e6b5aa5f) | init-cc |
| 2026-12-12 | [add PYTORCH_VERSION_SUFFIX to append local build version suffix (#165…](https://github.com/pytorch/pytorch/commit/2722eeeaa3488c76d14a8de2ff85662b44b728c6) | ppham-nv |
| 2026-12-12 | [[muon] Add multi-tensor (foreach) Muon (#206816)](https://github.com/pytorch/pytorch/commit/19394371eea21c2fa0ca0dfae91f72fc628e9ac4) | ValerianRey |
| 2026-12-12 | [[audio hash update] update the pinned audio hash (#209295)](https://github.com/pytorch/pytorch/commit/bbde0a478add66a378eaf504ba43dcb42ff07524) | pytorchupdatebot |
| 2026-12-12 | [[DTensor] Fix loss_parallel backward for 4D inputs and weighted ignor…](https://github.com/pytorch/pytorch/commit/bb56cff30c352b8de9ad826375c5d0b8e2852169) | FireflySentinel |
| 2026-12-12 | [[torchtitan hash update] update the pinned torchtitan hash (#209296)](https://github.com/pytorch/pytorch/commit/dbf09dbd515735cc83c25e6310aa973b504ba9c7) | pytorchupdatebot |
| 2026-12-12 | [[autograd] Prevent FP16 overflow in logsumexp_jvp by accumulating red…](https://github.com/pytorch/pytorch/commit/b605a25bc691839d5b0c2202bca8899514a54a95) | Driller-Killer |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
