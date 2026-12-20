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
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1440.7 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 19d ago</sub>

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
<sub>2026-09-24 · 2mo ago</sub>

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

### [v2.21.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.21.0-rc1) — TensorFlow 2.21.0-rc1 _(pre-release)_
<sub>2026-03-02 · 9mo ago</sub>

> **Release 2.21.0**
> **TensorFlow**
> **Breaking Changes**
> * Support for Python 3.9 has been removed starting with TF 2.21.
> **Major Features and Improvements**
> * `tf.lite`
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [compat: Update forward compatibility horizon to 2026-12-20](https://github.com/tensorflow/tensorflow/commit/a511bf1df53d987cd31efc0b284f4a677d65bef3) | tensorflower-gardener |
| 2026-12-20 | [Update GraphDef version to 2812.](https://github.com/tensorflow/tensorflow/commit/4b032fb92a50a4074dc1da0eede16367c219c6e5) | tensorflower-gardener |
| 2026-12-20 | [Confirm donation after destination setup in CopyFromCpuToMemorySpace.](https://github.com/tensorflow/tensorflow/commit/51399d11e28bf8c24922078f7c0ad44628b58ebf) | junwhanahn |
| 2026-12-20 | [[XLA] Look up computations by index_in_module_ in RemoveEmbeddedCompu…](https://github.com/tensorflow/tensorflow/commit/78d93c75fabc0fd4aa2274629c8ec34890704693) | tensorflower-gardener |
| 2026-12-20 | [[XLA] Skip redundant hash-map reserve calls in HloCostAnalysis](https://github.com/tensorflow/tensorflow/commit/74487de11fbe01d1ef45d6823a5611a6fe6c8317) | tensorflower-gardener |
| 2026-12-20 | [[XLA:Runtime] Compute ExecutionGraph transitive reduction with bitsets.](https://github.com/tensorflow/tensorflow/commit/1df04d8a5f8ebda5df98da0aaeed7b1092155980) | tensorflower-gardener |
| 2026-12-20 | [[XLA:Runtime] Build ExecutionGraph edges in one pass over operations.](https://github.com/tensorflow/tensorflow/commit/a9f6305e954b62c03a4e5da544b24f24cb0266fe) | tensorflower-gardener |
| 2026-12-20 | [[PJRT] Add `chunk_alignment_bytes` to `TransposePlan` for DMA-aligned…](https://github.com/tensorflow/tensorflow/commit/2f5d7ec5a5a8d2f4880b5360622023937235aac4) | hawkinsp |
| 2026-12-20 | [[XLA:Runtime] Store only slices in BufferUse::ReadWriteSet.](https://github.com/tensorflow/tensorflow/commit/fb46c917cb6fe10ad0e31e8b55efa6a74eaac1f7) | tensorflower-gardener |
| 2026-12-19 | [[PJRT] Support dynamic shape metadata and tail padding alignment in c…](https://github.com/tensorflow/tensorflow/commit/512dae50eb0575629f9706f1dd82ff137b7a90ea) | hawkinsp |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
