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
| ⭐ **Stars** | 106.2k |
| 🍴 **Forks** | 30.3k |
| 🐞 **Open issues + PRs** | [19.4k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1753.7 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 2d ago</sub>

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
| 2026-12-20 | [[Inductor][Determinism] Order XBLOCK before num_warps in persistent r…](https://github.com/pytorch/pytorch/commit/7aac8ba0d6392bd59e4f1e015a3a84f2aece7e40) | zhaoyizhang-ai |
| 2026-12-20 | [[inductor] make lowerings accept SymInts for magic methods (#209425)](https://github.com/pytorch/pytorch/commit/ebe6272a1b947b14158b75c6ad662c3be82813fd) | khushi-411 |
| 2026-12-20 | [Use a single FMA for addcmul with value=-1 and align CPU rounding (#2…](https://github.com/pytorch/pytorch/commit/e9a8da1f758e157bbbb32a5f474882819626a0c4) | ngimel |
| 2026-12-20 | [[aot_autograd] Remove the forward debug_assert on the number of mutat…](https://github.com/pytorch/pytorch/commit/fb2929be879bca008106d3e0e5dd46bc7b91f77c) | alepot55 |
| 2026-12-20 | [[torchtitan hash update] update the pinned torchtitan hash (#209990)](https://github.com/pytorch/pytorch/commit/a7dce8c40b7f152b98ad1bc5de677806eb551662) | pytorchupdatebot |
| 2026-12-20 | [[dynamo] Support bytearray.reverse() and copy() (#209666)](https://github.com/pytorch/pytorch/commit/48626706d05ee2583f04bafe7aa271ccceef27d0) | jayzuccarelli |
| 2026-12-20 | [[dynamo] Match CPython for tuple subscript errors and empty tuple con…](https://github.com/pytorch/pytorch/commit/f73b3bdca76bace9ef962a474cec4f2fca4dade9) | guilhermeleobas |
| 2026-12-20 | [[FakeTensor] Use the symbolic binary fast path for ordered comparison…](https://github.com/pytorch/pytorch/commit/859bf365afe2fe610a43baa39b41098fe7478d26) | dragonxia-ctrl |
| 2026-12-19 | [[reland][inductor][rocm] Share the static launcher's static-LDS check…](https://github.com/pytorch/pytorch/commit/1069c6a803ceca957febd4008595fb3cd44ce6c3) | haowu14 |
| 2026-12-19 | [[dynamo] Honor a __class__ property defined on a user class (#210277)](https://github.com/pytorch/pytorch/commit/2b22a8b9d241be906d9d4df28aef20df4ced1e67) | bobrenjc93 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
