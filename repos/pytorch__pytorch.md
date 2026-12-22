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
| 🍴 **Forks** | 30.4k |
| 🐞 **Open issues + PRs** | [19.6k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1758.1 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 4d ago</sub>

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
| 2026-12-22 | [[Testcase Refactoring] 1. Add instantiate_device_type_tests to genera…](https://github.com/pytorch/pytorch/commit/fd9446a5b80c012863668b0483f9807d93730be8) | wyb2939 |
| 2026-12-22 | [[OpenReg] Add minimal implementation for inductor integration in open…](https://github.com/pytorch/pytorch/commit/9892f07dca357a454d25a30fc3f5a0817906372d) | parsshar-RH |
| 2026-12-22 | [[Inductor] Fix remaining free-symbol tracking gaps for Sort, Scan, bu…](https://github.com/pytorch/pytorch/commit/425411918c6d88ef33bce1d6f49b10530714f442) | kshitij12345 |
| 2026-12-22 | [[Testcase Refactoring] Migrate test_fsdp_uneven.py to instantiate_dev…](https://github.com/pytorch/pytorch/commit/ecfe3b2df6512e03e064b7e95ea1696dab2ceb1e) | shichuanliujie9527 |
| 2026-12-22 | [[Testcase Refactoring] 1. Add instantiate_device_type_tests to genera…](https://github.com/pytorch/pytorch/commit/d2903b8fed4be58a9797412e980cab1fd16859d6) | wyb2939 |
| 2026-12-22 | [[inductor][cpu] Wrap neg and abs of the integer minimum like eager (#…](https://github.com/pytorch/pytorch/commit/8ec4aa6ac05fba4c780482788e016842e8da6925) | alepot55 |
| 2026-12-22 | [[fx] Make Node.is_impure cheaper (#210705)](https://github.com/pytorch/pytorch/commit/a75b850758bc3a3481a1353efb3a156b2194caa4) | bobrenjc93 |
| 2026-12-22 | [[aot_autograd] Read the donated_buffer config last in the backward (#…](https://github.com/pytorch/pytorch/commit/22d06c958816248b762048b11a1e694dece55abc) | bobrenjc93 |
| 2026-12-22 | [[dynamo] Don't generate code for a throwaway GraphModule (#210680)](https://github.com/pytorch/pytorch/commit/fcdb1f951c45fb96ee470461e1bcf7713313c4f3) | bobrenjc93 |
| 2026-12-22 | [[aot_autograd] Reuse the first backward extraction when its inputs st…](https://github.com/pytorch/pytorch/commit/a99b8ea04a22f29c4f7c7aae989a8f5623e4c21c) | bobrenjc93 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
