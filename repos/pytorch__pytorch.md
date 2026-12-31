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
| ⭐ **Stars** | 106.6k |
| 🍴 **Forks** | 30.4k |
| 🐞 **Open issues + PRs** | [20.0k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1769.2 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 13d ago</sub>

> **PyTorch 2.16.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

### [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — PyTorch 2.15.0 Release
<sub>2026-10-28 · 2mo ago</sub>

> **PyTorch 2.15.0 Release Notes**
> - [Highlights](#highlights)
> - [Backwards Incompatible Changes](#backwards-incompatible-changes)
> - [Deprecations](#deprecations)
> - [New Features](#new-features)
> - [Improvements](#improvements)
> …

### [v2.14.1](https://github.com/pytorch/pytorch/releases/tag/v2.14.1) — PyTorch 2.14.1 Release
<sub>2026-09-30 · 3mo ago</sub>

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
| 2026-12-31 | [[dynamo] Do not swallow IndexError in FOR_ITER (#208587)](https://github.com/pytorch/pytorch/commit/66a76783ca5be9c5df14a91137970f358654f6c0) | Driller-Killer |
| 2026-12-31 | [Fix overflow in the linear upsample decomposition (#211181)](https://github.com/pytorch/pytorch/commit/82d5e3e8d733929178f5629bdaf77b5dac58fbb6) | souvikDevloper |
| 2026-12-31 | [[Testcase Refactoring] Decouple test_c10d_logger from the FSDP global…](https://github.com/pytorch/pytorch/commit/de3e46e29e41891bcd0747d11647e7ff7cf1be7c) | twthighd |
| 2026-12-31 | [[Testcase Refactoring] Label test_fsdp_clip_grad_norm and decouple fr…](https://github.com/pytorch/pytorch/commit/59b8cf6556e39033ed135c0e5455bfcabd2eb5ad) | twthighd |
| 2026-12-31 | [[fake tensor] Move the constant propagation steps out of FakeTensorMo…](https://github.com/pytorch/pytorch/commit/01b25c0f007f0a88ced5fafa3068fb81babe5085) | bobrenjc93 |
| 2026-12-31 | [[fake tensor] Split FakeTensor.__new__ into named steps (#212019)](https://github.com/pytorch/pytorch/commit/a6cc5ce42b4c3f2e7ae19b4892e88efda8f47a2f) | bobrenjc93 |
| 2026-12-31 | [[fake tensor] Split FakeTensorConverter.from_real_tensor into named s…](https://github.com/pytorch/pytorch/commit/a694fa05070f684c8038fd1180e151ccbd0a779f) | bobrenjc93 |
| 2026-12-31 | [Update Metamates merge rule (#211885)](https://github.com/pytorch/pytorch/commit/18e9f6d7b93a7a7d949119cefd6a3e5d48a77fab) | pytorchupdatebot |
| 2026-12-31 | [[inductor] Include current accelerator device in cache key when graph…](https://github.com/pytorch/pytorch/commit/306d33d4217465b4badc3903e4388b9d3dde0248) | hsthanb4 |
| 2026-12-31 | [[fx] Defer traceback linecache lookups until after frame filtering (#…](https://github.com/pytorch/pytorch/commit/adda74a8f5eb996228dd3f31510ef7da07aa69ee) | amruth-rivos |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
