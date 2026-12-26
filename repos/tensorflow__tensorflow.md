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
| ⭐ **Stars** | 200.3k |
| 🍴 **Forks** | 76.8k |
| 🐞 **Open issues + PRs** | [3.6k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1447.6 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · 4d ago</sub>

> **Release 2.22.1**
> **TensorFlow**
> **Bug Fixes and Other Changes**
> * **XLA GPU Compiler (`AlgebraicSimplifierVisitor::HandleReduceWindow`):** Preserves element-type conversions and scalar constants during `cumsum` `ReduceWindow` simplification, fixing an XLA GPU `CHECK` failure when compiling models such as KerasHub's `DiffusionGemmaBlockDiffusionLM` ([#131345](https://github.com/tensorflow/tensorflow/issues/131345), [#131447](https://github.com/tensorflow/tensorflow/pull/131447)).

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 25d ago</sub>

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
| 2026-12-26 | [compat: Update forward compatibility horizon to 2026-12-26](https://github.com/tensorflow/tensorflow/commit/24a24972b0decb0b7517b712b57c63ac408e0b27) | tensorflower-gardener |
| 2026-12-26 | [Update GraphDef version to 2818.](https://github.com/tensorflow/tensorflow/commit/4757b2193d9204486735ec1591c0ec269b5f4ad9) | tensorflower-gardener |
| 2026-12-26 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/5c9813c3e6c49b5db02e4f5f38bdef3a7921ede0) | tensorflower-gardener |
| 2026-12-26 | [Move call-graph flattening after ShardyXLA on CPU.](https://github.com/tensorflow/tensorflow/commit/4e59bea5db91a7053e64e466105e494255f346ab) | apivovarov |
| 2026-12-25 | [Add CPU AOT Haswell target pinning and FftThunk compatibility test.](https://github.com/tensorflow/tensorflow/commit/c3fc82f18a291ab7e8caf62c5507c10179002b4f) | mydatascience |
| 2026-12-25 | [[XLA:GPU] Pin lightweight independent fusions near consumers in LHS.](https://github.com/tensorflow/tensorflow/commit/cb243b02710f68e6a79e0f242b5fb3c71085978f) | mydatascience |
| 2026-12-25 | [compat: Update forward compatibility horizon to 2026-12-25](https://github.com/tensorflow/tensorflow/commit/53349842a6920f480b32c47d33a8e2a0e3a2fd93) | tensorflower-gardener |
| 2026-12-25 | [Update GraphDef version to 2817.](https://github.com/tensorflow/tensorflow/commit/08502d6ad411d0ea069c0c7f20b628902ddaced5) | tensorflower-gardener |
| 2026-12-25 | [Minor internal changes](https://github.com/tensorflow/tensorflow/commit/5c8f2345702b28d43f3455794415cacc0e710440) | tensorflower-gardener |
| 2026-12-24 | [Reverts 78b52d51822ef7f8549990c437616ba4e1d02f33](https://github.com/tensorflow/tensorflow/commit/a58d9cf7310d7543f0adc7e535d9afb3aac6d518) | tensorflower-gardener |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
