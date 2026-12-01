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
| 🐞 **Open issues + PRs** | [18.8k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 27% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1718.1 MB |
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
| 2026-12-01 | [[Inductor] Autotune TMA against pointer loads for pointwise and reduc…](https://github.com/pytorch/pytorch/commit/a9cdad7af1abc201611a1018228e4d5d22a8f5db) | oonyshch |
| 2026-12-01 | [[meta] Give _var_reduction_meta a default for correction to match sch…](https://github.com/pytorch/pytorch/commit/06a0f160b5efea8736a5b0ee352e9f77c6fe8897) | z00178260 |
| 2026-12-01 | [Add PrivateUse1 hook to customize DLPack device metadata (#206675)](https://github.com/pytorch/pytorch/commit/e71a91017065f3045311d17ec41c73b7e585bb31) | matthewdcong |
| 2026-12-01 | [[Inductor] Forward enabled artifact loggers to the subprocess compile…](https://github.com/pytorch/pytorch/commit/d57da02226bbcd604828a2ece5ad271a276b4db6) | pablo-garay |
| 2026-12-01 | [[dynamo] Skip unused messages for constant-True checks (#205571)](https://github.com/pytorch/pytorch/commit/0592d49bcadfca61d7b4c49f41c71cf07941a820) | williamwen42 |
| 2026-12-01 | [[dynamo] Narrow NGB suppression in test helpers (#205385)](https://github.com/pytorch/pytorch/commit/477c8dd455c6b83f74aecf1fe03ae294c4fbfa95) | williamwen42 |
| 2026-12-01 | [[ROCm] Extend Navi4 grad_value tolerance to the mem-eff SDPA attn_mas…](https://github.com/pytorch/pytorch/commit/98114475c0d9d005644cb9876a73029e2094c215) | jeffdaily |
| 2026-12-01 | [Added recompile hints for checking nan dict keys (#206535)](https://github.com/pytorch/pytorch/commit/b6006e08854919235888c3a98ddcf8d20ac794a2) | trichmo |
| 2026-12-01 | [[inductor] Resolve installed asset paths via get_file_path (#204789)](https://github.com/pytorch/pytorch/commit/2f95c9e334fc659a6ef668cd6555e1d823d43d62) | zklaus |
| 2026-12-01 | [[dynamo] Split PrecompileSession.snapshot_artifact's op bookkeeping i…](https://github.com/pytorch/pytorch/commit/f0b0c6c223eee8a419450af16c07a9a67dbdc31c) | bobrenjc93 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
