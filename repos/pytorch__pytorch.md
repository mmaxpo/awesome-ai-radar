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
| 🍴 **Forks** | 30.7k |
| 🐞 **Open issues + PRs** | [19.3k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1733.3 MB |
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
| 2026-12-09 | [[Inductor] Make mm template `ALLOW_TF32` gate hint-aware for dynamic …](https://github.com/pytorch/pytorch/commit/0bda5a1ed7af66b5a48ab9563b8f219af9d70622) | jananisriram |
| 2026-12-09 | [[Inductor][ROCm] Flush L2 + Infinity Cache with a read in InductorBen…](https://github.com/pytorch/pytorch/commit/f8daaf67e16933b036947d676be603cae6206ae4) | jananisriram |
| 2026-12-09 | [[ROCm] Skip Linux-only TestAmdSmiImport tests on non-Linux platforms …](https://github.com/pytorch/pytorch/commit/7d1f53c3f3684c0719fe64debff0728f6c1a1987) | mstankov-amd |
| 2026-12-09 | [[DDP] Release NCCL's initial bucket references before rebuilding (#20…](https://github.com/pytorch/pytorch/commit/61affbeca87ea3c84eb05a825bf432b96e036c2b) | galv |
| 2026-12-09 | [[Inductor] Add autotune candidates for huge-grid persistent reduction…](https://github.com/pytorch/pytorch/commit/62f102d4aed7e98fd258bdf67557606977cb857e) | jananisriram |
| 2026-12-09 | [[Inductor] Tune deep, simple inner reductions on Blackwell (#198461)](https://github.com/pytorch/pytorch/commit/25400b2b64ba249f28ca068e5822216188698548) | jananisriram |
| 2026-12-09 | [[Inductor] Tune complex inner reductions with R <= 2048 on Blackwell …](https://github.com/pytorch/pytorch/commit/6988caa0eb51c01136a47bc5820e9a0b9e14d7e0) | jananisriram |
| 2026-12-09 | [[Dynamo] Skip bytecode assembly when remapping resume offsets (#208605)](https://github.com/pytorch/pytorch/commit/4e35e977c0c4b5f8a9b6550fbeb2d80da67172bb) | ramanishsingh |
| 2026-12-09 | [[dynamo] Keep dict-view set slots on keys and items (#208314)](https://github.com/pytorch/pytorch/commit/0df1b168e9701d5b9e52d6e3fb3daf0e945da1a2) | yashb98 |
| 2026-12-09 | [[dynamo] Reuse the cached hash in set.pop() (#208305)](https://github.com/pytorch/pytorch/commit/45ac6d97ef6f213d22d8e36030bce6210a02bc6b) | yashb98 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
