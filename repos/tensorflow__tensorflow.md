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
| ⭐ **Stars** | 200.6k |
| 🍴 **Forks** | 76.9k |
| 🐞 **Open issues + PRs** | [3.8k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — 2026-12-22 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1454.3 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.1) — TensorFlow 2.22.1
<sub>2026-12-22 · 11d ago</sub>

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
| 2027-01-02 | [Update GraphDef version to 2825.](https://github.com/tensorflow/tensorflow/commit/6eaaf6b4d866ff0e2df92f1bdaba05f747fbe72a) | tensorflower-gardener |
| 2027-01-02 | [compat: Update forward compatibility horizon to 2027-01-02](https://github.com/tensorflow/tensorflow/commit/584857fbeba3887d1f2f8f4bcc1cbec3de80b7cc) | tensorflower-gardener |
| 2027-01-02 | [[XLA:GPU] Stop caching multi-output Triton estimates in PriorityFusion](https://github.com/tensorflow/tensorflow/commit/18cdf32e97828ce460e2bc3b024b011a83d52b6b) | metaflow |
| 2027-01-02 | [Release the extra raw buffer ref before notifying external write wait…](https://github.com/tensorflow/tensorflow/commit/240cfdff2975bf0883bece4c395bf81542782a43) | xiaoxlu |
| 2027-01-02 | [[PJRT] Expose SwapChunkStorage min and max chunk size constants.](https://github.com/tensorflow/tensorflow/commit/74e362cbf23d3bc56aec32a004315e2d239f856e) | tensorflower-gardener |
| 2027-01-01 | [[XLA:GPU] Use GetAllocationSlice in EmitTopKCustomCall.](https://github.com/tensorflow/tensorflow/commit/1be6c903e8e5d59355c205b3631ba504268921da) | mydatascience |
| 2027-01-01 | [Fix donated-destination handling in CommonPjRtBufferImpl::UpdateSlice.](https://github.com/tensorflow/tensorflow/commit/19d08f7ecf98f98f1b7118590f680027034d6f2e) | junwhanahn |
| 2027-01-01 | [Update GraphDef version to 2824.](https://github.com/tensorflow/tensorflow/commit/3271f0a33f2ad3d2f7d9afc8ace871f8e5552490) | tensorflower-gardener |
| 2027-01-01 | [compat: Update forward compatibility horizon to 2027-01-01](https://github.com/tensorflow/tensorflow/commit/67cb9c2bfb5d216158e4711f2e5a6744487c3ef9) | tensorflower-gardener |
| 2027-01-01 | [[IFRT] Add ShardingSpec::Slice and Sharding::Slice.](https://github.com/tensorflow/tensorflow/commit/97cc026d0fa9f3449a515df0fd4d3d857c847259) | junwhanahn |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
