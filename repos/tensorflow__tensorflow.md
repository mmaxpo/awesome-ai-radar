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
| ⭐ **Stars** | 200.4k |
| 🍴 **Forks** | 76.8k |
| 🐞 **Open issues + PRs** | [3.7k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1452.2 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · 8d ago</sub>

> **Release 2.22.1**
> **TensorFlow**
> **Bug Fixes and Other Changes**
> * **XLA GPU Compiler (`AlgebraicSimplifierVisitor::HandleReduceWindow`):** Preserves element-type conversions and scalar constants during `cumsum` `ReduceWindow` simplification, fixing an XLA GPU `CHECK` failure when compiling models such as KerasHub's `DiffusionGemmaBlockDiffusionLM` ([#131345](https://github.com/tensorflow/tensorflow/issues/131345), [#131447](https://github.com/tensorflow/tensorflow/pull/131447)).

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 29d ago</sub>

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
| 2026-12-30 | [[XLA:GPU] Run triton_test_correctness with and without poisoned out-o…](https://github.com/tensorflow/tensorflow/commit/4c48b5a1540303c7d37aff2bb529b78ea5b1b4ad) | metaflow |
| 2026-12-30 | [Use Normal region simplification in GluonSimplifyControlFlow.](https://github.com/tensorflow/tensorflow/commit/c8b57c3fc575a43099495d8e29a4f4eb26cd0201) | mydatascience |
| 2026-12-30 | [[XLA] Make SetterForRepeatedEnum atomic and remove all duplicates](https://github.com/tensorflow/tensorflow/commit/cc11db55937d18ff3bfbdf5e157c4855197186de) | metaflow |
| 2026-12-30 | [[XLA][XTile] Replace "lane" with "batch element" / "element" in xtile…](https://github.com/tensorflow/tensorflow/commit/30a98c928771b2ab7a4f2d92e56784a72564db5f) | pifon2a |
| 2026-12-30 | [[XLA:Tiling] Keep symbolic expressions unchanged on int64 overflow](https://github.com/tensorflow/tensorflow/commit/ad70af23cb1808768384ecbd9a18c5aef0599ad3) | metaflow |
| 2026-12-30 | [Heap-allocate thread_local mt19937_64 in tfcompile RngSeedThunk](https://github.com/tensorflow/tensorflow/commit/f1895af0257786bdb83c6649ef3587a03e61ac4c) | tensorflower-gardener |
| 2026-12-30 | [[XLA] Use SymbolicExprContext in emitter indexing and coalescing anal…](https://github.com/tensorflow/tensorflow/commit/8df416c869d2a0a38b5a8d227f8293ea9eaa5846) | pifon2a |
| 2026-12-30 | [[XLA] Fix a cycle from a stale reachability map in CollectivePermuteCSE.](https://github.com/tensorflow/tensorflow/commit/37345d90882c8cf7172f69839ac24f5e431717a0) | wsmoses |
| 2026-12-30 | [[XLA:SPMD] Localize narrow updates read from transposed sources.](https://github.com/tensorflow/tensorflow/commit/0719ead95f78ff14d2ff299e06364e3aafaaa760) | tensorflower-gardener |
| 2026-12-30 | [Update GraphDef version to 2822.](https://github.com/tensorflow/tensorflow/commit/5c52f4cb1bcdacdd2f1dca69a933ff81bd327ace) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
