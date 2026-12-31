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
| 🍴 **Forks** | 76.8k |
| 🐞 **Open issues + PRs** | [3.7k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1453.1 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · 9d ago</sub>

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
<sub>2026-03-06 · 9mo ago</sub>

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
| 2026-12-31 | [[XLA:GPU] Remove unused GetSourceTargetPairs(mlir::DictionaryAttr) he…](https://github.com/tensorflow/tensorflow/commit/485e061d44a4b584f57410bb2a074149f965f91a) | pifon2a |
| 2026-12-31 | [Keep small transposed narrow-load upcasts in SMEM for MMAv3 and MMAv5.](https://github.com/tensorflow/tensorflow/commit/35a440bb51ac8e14869c76f95e622cb2679a28c2) | mydatascience |
| 2026-12-31 | [compat: Update forward compatibility horizon to 2026-12-31](https://github.com/tensorflow/tensorflow/commit/98e5d7a5c83755b657c91c81dc54540beb6a9e12) | tensorflower-gardener |
| 2026-12-31 | [Update GraphDef version to 2823.](https://github.com/tensorflow/tensorflow/commit/1fa91f6ab69312a31521f1906b1da9ec20db4b83) | tensorflower-gardener |
| 2026-12-31 | [[XLA] Subsume permutes with a subset of the pairs in CollectivePermut…](https://github.com/tensorflow/tensorflow/commit/7f4dd96f7af9d56bb789570b9ff0aab7cbd85f02) | wsmoses |
| 2026-12-31 | [[XLA:SPMD] Localize non-splat constants and constant broadcasts.](https://github.com/tensorflow/tensorflow/commit/19642e8320d735f652606b655cf72a873d5277b3) | wsmoses |
| 2026-12-31 | [[XLA] Match permute windows through concatenates in CollectivePermute…](https://github.com/tensorflow/tensorflow/commit/78a9c97b9cf263d3fbc225f248e7bfdc5636f05b) | wsmoses |
| 2026-12-31 | [Integrate LLVM at llvm/llvm-project@98b2966e5ed3](https://github.com/tensorflow/tensorflow/commit/770a1c3ffbb695fdad5734aa27fc565d2bc9ad00) | tensorflower-gardener |
| 2026-12-31 | [[XLA] Do not CSE cross-partition with cross-replica collective-permutes.](https://github.com/tensorflow/tensorflow/commit/faf3bd0cc0daafd7ed7dc2bd687466bd0e44df69) | wsmoses |
| 2026-12-31 | [Replace the target tuple slot for shared AllocateBuffer in HostOffloader](https://github.com/tensorflow/tensorflow/commit/980413330705dcef1b363edbec59f1d42008c502) | Kevin Wang |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
