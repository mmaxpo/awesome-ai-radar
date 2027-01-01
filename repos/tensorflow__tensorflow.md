# tensorflow/tensorflow

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/tensorflow/tensorflow)

> An Open Source Machine Learning Framework for Everyone

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🖥 Models, local inference & gateways |
| **Project** | — |
| **Why it's worth a look** | Google's end-to-end machine-learning framework |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 200.5k |
| 🍴 **Forks** | 76.9k |
| 🐞 **Open issues + PRs** | [3.7k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1454.2 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · 10d ago</sub>

> **Release 2.22.1**
> **TensorFlow**
> **Bug Fixes and Other Changes**
> * **XLA GPU Compiler (`AlgebraicSimplifierVisitor::HandleReduceWindow`):** Preserves element-type conversions and scalar constants during `cumsum` `ReduceWindow` simplification, fixing an XLA GPU `CHECK` failure when compiling models such as KerasHub's `DiffusionGemmaBlockDiffusionLM` ([#131345](https://github.com/tensorflow/tensorflow/issues/131345), [#131447](https://github.com/tensorflow/tensorflow/pull/131447)).

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 1mo ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 1mo ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an ImportError.
> In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc0) — TensorFlow 2.22.0-rc0 _(pre-release)_
<sub>2026-09-24 · 3mo ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an ImportError.
> In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.21.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.21.0) — TensorFlow 2.21.0
<sub>2026-03-06 · 10mo ago</sub>

> **Release 2.21.0**
> **TensorFlow**
> **Breaking Changes**
> * Support for Python 3.9 has been removed starting with TF 2.21.
> * The TensorBoard (TB) dependency has been removed starting with TF 2.21.
> **Major Features and Improvements**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [[XLA:GPU] Use GetAllocationSlice in EmitTopKCustomCall.](https://github.com/tensorflow/tensorflow/commit/1be6c903e8e5d59355c205b3631ba504268921da) | mydatascience |
| 2027-01-01 | [Fix donated-destination handling in CommonPjRtBufferImpl::UpdateSlice.](https://github.com/tensorflow/tensorflow/commit/19d08f7ecf98f98f1b7118590f680027034d6f2e) | junwhanahn |
| 2027-01-01 | [Update GraphDef version to 2824.](https://github.com/tensorflow/tensorflow/commit/3271f0a33f2ad3d2f7d9afc8ace871f8e5552490) | tensorflower-gardener |
| 2027-01-01 | [compat: Update forward compatibility horizon to 2027-01-01](https://github.com/tensorflow/tensorflow/commit/67cb9c2bfb5d216158e4711f2e5a6744487c3ef9) | tensorflower-gardener |
| 2027-01-01 | [[IFRT] Add ShardingSpec::Slice and Sharding::Slice.](https://github.com/tensorflow/tensorflow/commit/97cc026d0fa9f3449a515df0fd4d3d857c847259) | junwhanahn |
| 2026-12-31 | [[XLA] Roll back tiled im2col evaluation of F32/BF16 convolutions](https://github.com/tensorflow/tensorflow/commit/20d2fc728482232a0586370ae31a2f8a2ea36725) | SlaterLatiao |
| 2026-12-31 | [Prune ready definition events in DonateToExternalWrite.](https://github.com/tensorflow/tensorflow/commit/2aa03b2749c3afcbc43de5ff7b68eac9183b1fc5) | junwhanahn |
| 2026-12-31 | [[XLA:SPMD] Sink scalar loop constants before SPMD partitioning.](https://github.com/tensorflow/tensorflow/commit/6d4238517404f53f8a1ddda67c39c7ee24b2a3c9) | tensorflower-gardener |
| 2026-12-31 | [[XLA:SPMD] Reuse multi-use elementwise sources in narrow halo localiz…](https://github.com/tensorflow/tensorflow/commit/e9305577523ab2d4c10075fc77bef099ab6b2dfa) | tensorflower-gardener |
| 2026-12-31 | [[XLA] Respect control dependencies in HloCSE::CombineConstants.](https://github.com/tensorflow/tensorflow/commit/cdb705c108a60b879a889f9c202972f00bef3357) | mydatascience |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
