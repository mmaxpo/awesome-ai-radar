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
| 🐞 **Open issues + PRs** | [19.4k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.15.0](https://github.com/pytorch/pytorch/releases/tag/v2.15.0) — 2026-10-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1737.2 MB |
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
| 2026-12-10 | [[ROCm][Inductor] Import rocm-origami on first use so mode="max-autotu…](https://github.com/pytorch/pytorch/commit/b451c83da6e1b58822ef301012057f6e69f2e912) | umechand-amd |
| 2026-12-10 | [[DTensor] Fix uneven sharding checks for view ops across mesh axes (#…](https://github.com/pytorch/pytorch/commit/226d2fd1080c5f7de2b490f2d833976058cfb9b5) | IvanKobzarev |
| 2026-12-10 | [[dynamo] Move functional_export.py's DynamoGraphTransformer into _dyn…](https://github.com/pytorch/pytorch/commit/b84bf71cbc66283da35ac799ad826ac16e94c31c) | bobrenjc93 |
| 2026-12-10 | [[dynamo] Move compiled_autograd.py's NaNChecker into _compiled_autogr…](https://github.com/pytorch/pytorch/commit/d6fa7c46417b1fd0a2916d1bd60dfac54cbfdb9f) | bobrenjc93 |
| 2026-12-10 | [[dynamo] Move convert_frame.py's has_tensor_in_frame into _has_tensor…](https://github.com/pytorch/pytorch/commit/3e891eb79321daaa45d09fa7e517612b89b77cf9) | bobrenjc93 |
| 2026-12-10 | [[dynamo] Move output_graph.py's PT2-compliant op check into _pt2_comp…](https://github.com/pytorch/pytorch/commit/126864fcfd9999733801a863b4b1da0066160887) | bobrenjc93 |
| 2026-12-10 | [[dynamo] Move symbolic_convert.py's tensor computation trace into _te…](https://github.com/pytorch/pytorch/commit/45bf91188ac8c2fa47d52fcaf5baee434c0a55ae) | bobrenjc93 |
| 2026-12-10 | [[inductor] Add AOTInductor test for a user Triton kernel with data-de…](https://github.com/pytorch/pytorch/commit/f76456fb53806843315c62f518fe89ea4ec99a80) | desertfire |
| 2026-12-10 | [[ROCm] Compile AOTI multi-arch kernels at -O3 (#208468)](https://github.com/pytorch/pytorch/commit/ba2a05703138deb33e2e571de6b07c616c8db71e) | menglcai-amd |
| 2026-12-10 | [[CI] Remove the CUDA 12.6 build from CI (#209055)](https://github.com/pytorch/pytorch/commit/c703d3495b74602efbecb48bbebe7782df8016fd) | atalman |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
