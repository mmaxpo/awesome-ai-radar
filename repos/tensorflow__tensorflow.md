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
| ⭐ **Stars** | 201.9k |
| 🍴 **Forks** | 77.3k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1426.2 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · yesterday</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 14d ago</sub>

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
| 2026-12-01 | [[XLA:SPMD] Key window_reshard_cache on visiting frontend_attributes](https://github.com/tensorflow/tensorflow/commit/0403003efd9be2fdbffeab3667529939a94484bf) | SamGinzburg |
| 2026-12-01 | [[XLA:GPU] Use max-across-phases RAFT scratch sizing in TopkSpecializer](https://github.com/tensorflow/tensorflow/commit/5dbc8f81e69e61b7c16b5654943a54ecd8dcbb06) | apivovarov |
| 2026-12-01 | [[XLA][HloLiveRange] Start early bound async output live ranges at bin…](https://github.com/tensorflow/tensorflow/commit/17015efb73b81c5c28ca00653686ac917e5c9743) | deqiangc |
| 2026-12-01 | [Avoid staging and CUDA host callbacks for raw transfers on pinned_hos…](https://github.com/tensorflow/tensorflow/commit/e8220e40e5bf46268f56214eb6c8e1796bb27cd0) | junwhanahn |
| 2026-12-01 | [[PJRT] Don't crash in CopyToRemoteDevice when the descriptor fails.](https://github.com/tensorflow/tensorflow/commit/7ef7ea8d103afe8321983c1d0233054f77b11169) | tensorflower-gardener |
| 2026-12-01 | [[PJRT] Simplify loop group tracking and cache-blocking in `transpose_…](https://github.com/tensorflow/tensorflow/commit/00424c0b371b4e593772f70f9160176e164f6b37) | hawkinsp |
| 2026-12-01 | [Emphasize small, single-intent, human-readable changes in XLA AGENTS.md.](https://github.com/tensorflow/tensorflow/commit/ba47578289c5e2f80da2ad96689a6afb4f696422) | mkuperst |
| 2026-12-01 | [[TFLite YNNPACK] Lower MoE experts with ragged_dot and blockwise quan…](https://github.com/tensorflow/tensorflow/commit/d61ba30bbe9b830ef0103e939053a65737aa2e05) | Aelphy |
| 2026-12-01 | [Fix compatibility issues for pybind11 v3 type hints.](https://github.com/tensorflow/tensorflow/commit/abed3160e852ee927f3b522bca22a7fd7425bc45) | tensorflower-gardener |
| 2026-12-01 | [[XLA:GPU] Use the full block size in `LoopFusion` leafs of a `ThreadB…](https://github.com/tensorflow/tensorflow/commit/b821ca4c6d973037e6a4e56334129724b2853378) | thomasjoerg |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
