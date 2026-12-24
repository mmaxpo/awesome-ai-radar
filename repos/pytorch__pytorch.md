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
| ⭐ **Stars** | 106.3k |
| 🍴 **Forks** | 30.3k |
| 🐞 **Open issues + PRs** | [19.6k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1765.1 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 6d ago</sub>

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
| 2026-12-24 | [Fix out-of-range shift counts on MPS (#202784)](https://github.com/pytorch/pytorch/commit/b31190c6649f7fc4eae319ce660618b44cdeb6b6) | aaishwarymishra |
| 2026-12-24 | [[inductor] realize cpu flex attention captures before lowering score/…](https://github.com/pytorch/pytorch/commit/71957e488ba4a630d700a4ce97d91f13da178de0) | khushi-411 |
| 2026-12-24 | [[dispatcher] Skip forward gradient lookups when no forward AD level i…](https://github.com/pytorch/pytorch/commit/852a893581aed6bc0f7f0b1e4851781260608652) | aorenste |
| 2026-12-24 | [[dispatcher] Skip copying the default saved tensor hook stack in Thre…](https://github.com/pytorch/pytorch/commit/84860e512ce541545e9ffd13d571a6f4c8c34672) | aorenste |
| 2026-12-24 | [[dispatcher] Copy autocast dtypes in bulk in ThreadLocalState (#210697)](https://github.com/pytorch/pytorch/commit/89e495d06ddf63722978a860b67cb167b4e52017) | aorenste |
| 2026-12-24 | [[Testcase Refactoring] Decouple test_cpu_repro.py from CUDA-specific …](https://github.com/pytorch/pytorch/commit/9361c9a2557d638bff598c23c0268984af38cca4) | pengyeqing |
| 2026-12-23 | [Fix DDPOptimizer donated-buffer corruption from mixed eager/lazy back…](https://github.com/pytorch/pytorch/commit/0418afa80d06ba2a9fe67f405a833bb584701958) | HOOLoLo |
| 2026-12-23 | [[MPS] Fix inverted and truncated Event.elapsed_time() intervals (#210…](https://github.com/pytorch/pytorch/commit/16bfae68f42f2b2b0599e64ae79126319f5f5b82) | aditvenk |
| 2026-12-23 | [[CPU][CUDA] Compute reduced precision loss backward norms in opmath (…](https://github.com/pytorch/pytorch/commit/6fa7c8ed05bb79014e3b4687d83e3d1be17bf375) | malfet |
| 2026-12-23 | [[Testcase Refactoring] Classify test/test_ops.py for the test-case li…](https://github.com/pytorch/pytorch/commit/77ec6d4ca11352dfda412d652da33c1d6a63be50) | can-gaa-hou |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
