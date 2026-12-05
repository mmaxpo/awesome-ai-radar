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
| 🐞 **Open issues + PRs** | [19.2k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 27% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1716.2 MB |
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
| 2026-12-05 | [[XPU] Make ZET_ENABLE_METRICS=1 not necessary for scope profiler (#20…](https://github.com/pytorch/pytorch/commit/7bc2572fad236d9322ac9d786143558d1f6a2271) | kdrozd-dev |
| 2026-12-05 | [[CUDA] Keep pinned host allocation rounding within the cache limit (#…](https://github.com/pytorch/pytorch/commit/4ed92da2b06e56c792f27e5b31f389beffe0b7e1) | jackLei0901 |
| 2026-12-05 | [[DTensor] Let DebugMode stringify redistribute plans that do not foll…](https://github.com/pytorch/pytorch/commit/33f6e9626ec8f2a94e1772cf542edd0ff1e8cc2f) | pianpwk |
| 2026-12-05 | [[DTensor] Reject Partial("avg") from DecompShardingStrategy when the …](https://github.com/pytorch/pytorch/commit/80c1a8cddd819599fbdaf794416df5f7c13444c2) | pianpwk |
| 2026-12-05 | [[DTensor] Only pass Partial through avg_pool / interpolating upsample…](https://github.com/pytorch/pytorch/commit/574407bf13d4c6dc3e92b3fb9a6910e824d5e0a8) | pianpwk |
| 2026-12-05 | [[DTensor] Stop forwarding Partial(sum) through fill_ and Partial thro…](https://github.com/pytorch/pytorch/commit/8ee89ae753d188223be295827736dc6e90398619) | pianpwk |
| 2026-12-05 | [[MPS][Inductor] Fix race corrupting BatchNorm running stats (#208128)](https://github.com/pytorch/pytorch/commit/1db96e0f11f25b6d2fc1ca86c3d9a017c622f52d) | Isalia20 |
| 2026-12-05 | [[inductor] Fix mix-order outer reductions that read the outer side (#…](https://github.com/pytorch/pytorch/commit/686f3bdf7f722c612ba6410571ceb8532d36e8fa) | warrendeng |
| 2026-12-05 | [[Dynamo] Use nominal types in is_function (#207120)](https://github.com/pytorch/pytorch/commit/78161748b2857fb9e51baadc4a509e9486dfcb8d) | Driller-Killer |
| 2026-12-05 | [[DTensor] Keep use_strided_shard_as_shard_order=False through __tenso…](https://github.com/pytorch/pytorch/commit/232e0ab64fb172ac30687d9bc6f2c1b655fa54f0) | pianpwk |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
