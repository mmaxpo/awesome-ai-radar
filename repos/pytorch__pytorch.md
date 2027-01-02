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
| 🍴 **Forks** | 30.5k |
| 🐞 **Open issues + PRs** | [20.1k](https://github.com/pytorch/pytorch/issues) |
| 💻 **Languages** | Python 67% · C++ 26% · Cuda 3% · C 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `neural-network` `autograd` `gpu` `numpy` `deep-learning` `tensor` `python` `machine-learning` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2016-08-13 |
| 📦 **Latest release** | [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 1769.1 MB |
| 🌐 **Website** | https://pytorch.org |

## 📦 Recent releases

### [v2.16.0](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) — PyTorch 2.16.0 Release
<sub>2026-12-17 · 15d ago</sub>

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
<sub>2026-09-02 · 4mo ago</sub>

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
| 2027-01-02 | [[MPS][Inductor] Freeze FlexAttention input layouts before reading str…](https://github.com/pytorch/pytorch/commit/2d1f4c11f869cbc6e25fd47cdb22af9aea6b750a) | Isalia20 |
| 2027-01-02 | [[AOTAutograd][HOP] Fix silent gradient drop when reusing effectful in…](https://github.com/pytorch/pytorch/commit/1d4c39c437fa358c891ed5a0ff0a7d49055e8974) | zhaoyizhang-ai |
| 2027-01-02 | [[aot_autograd] Split the forward walk of wrap_all_sync_nodes_with_con…](https://github.com/pytorch/pytorch/commit/4fe337e463aa8378bfa507f8b06c940ddcde1569) | bobrenjc93 |
| 2027-01-02 | [[aot_autograd] Split the getitem insertion and user rewiring out of _…](https://github.com/pytorch/pytorch/commit/b067a2087c952190a0750a56fb422884c8dae149) | bobrenjc93 |
| 2027-01-02 | [[aot_autograd] Split the reverse liveness walk of _collect_sync_forwa…](https://github.com/pytorch/pytorch/commit/daef5efdf34ec24295167d112cea151187c4880f) | bobrenjc93 |
| 2027-01-02 | [[dynamo] Split the torch function dispatch and the graph call out of …](https://github.com/pytorch/pytorch/commit/d8be7d6b0e9d510e2f4f9141816c1dc01d219f2f) | bobrenjc93 |
| 2027-01-02 | [[dynamo] Move the cold branches of TensorVariable.tp_getattro_impl to…](https://github.com/pytorch/pytorch/commit/a225e0348f7202497416e82734efec922d011e34) | bobrenjc93 |
| 2027-01-02 | [[dynamo] Split the subclass attribute and the source evaluation out o…](https://github.com/pytorch/pytorch/commit/599ea1e1209522df637d26943a0cbdc7b61b9bac) | bobrenjc93 |
| 2027-01-02 | [[inductor] Support Triton CompiledKernel._init_lock/_launcher and Hoo…](https://github.com/pytorch/pytorch/commit/10fa2f955e114d6949a0ad1e48a6175888512192) | mydatascience |
| 2027-01-02 | [[dynamo] Move the AOT backward graph copy of compiled autograd's prox…](https://github.com/pytorch/pytorch/commit/d3db64afaa9a3c69f14007e696d42f0c50f6b397) | bobrenjc93 |

[See all commits ↗](https://github.com/pytorch/pytorch/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pytorch/pytorch.git
```
