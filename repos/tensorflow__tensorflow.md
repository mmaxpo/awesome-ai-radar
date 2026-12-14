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
| ⭐ **Stars** | 201.3k |
| 🍴 **Forks** | 77.2k |
| 🐞 **Open issues + PRs** | [3.6k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1439.3 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 14d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 27d ago</sub>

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
| 2026-12-14 | [Add BlockLevelEmitterBackend::EstimateConfigs for deviceless config e…](https://github.com/tensorflow/tensorflow/commit/5b1b53260220b95125392a318f2fb3aaf0d0dc85) | nputikhin |
| 2026-12-14 | [Use Worker::Parallelize in CopyThunk and SortThunk.](https://github.com/tensorflow/tensorflow/commit/42793152324bf95c6e5a7ddc611452b65379d6c7) | tgale96 |
| 2026-12-14 | [[XLA] Skip folding tiled bitcasts that change shape or bitwidth](https://github.com/tensorflow/tensorflow/commit/7c5adbca290c2962f9f0585a759945816776bcd2) | SamGinzburg |
| 2026-12-14 | [Delete unused legalization op config library and test](https://github.com/tensorflow/tensorflow/commit/eae31811fc77f21e854db338fc567b9086114546) | tensorflower-gardener |
| 2026-12-14 | [Remove the unused ABSL_DEPRECATE_AND_INLINE() type aliases tensorflow…](https://github.com/tensorflow/tensorflow/commit/4855380fd7c730dd8c92ea8059f417bcf4612183) | tensorflower-gardener |
| 2026-12-14 | [Fix ParallelInterleave deadlock after restoring symbolic checkpoints.](https://github.com/tensorflow/tensorflow/commit/9849b41938aa127f68a1ebb587d5c4de34c7462c) | paulmcmullin |
| 2026-12-14 | [Migrate Mosaic TPU MLIR dialect to default operation registration.](https://github.com/tensorflow/tensorflow/commit/b7418d773f9b9e1c48d2534ee947da7e1e197b6b) | yueshengys |
| 2026-12-14 | [Switch PjRtExecutable to tsl::ReferenceCounted and PjRtExecutableRef …](https://github.com/tensorflow/tensorflow/commit/6a3c2dbb7dbb80c67498eb187f7e18084b4b5e2b) | pschuh |
| 2026-12-14 | [Fix APInt signedness assertion in ConvertAllOp.](https://github.com/tensorflow/tensorflow/commit/000151b81e243b07c63db759437423860ac0c456) | tensorflower-gardener |
| 2026-12-14 | [[XLA:SPMD] Add baseline tests for resharding shard local broadcasts](https://github.com/tensorflow/tensorflow/commit/48dfcc8860afde1cc6b0cb3e43d12f8052033f46) | SamGinzburg |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
