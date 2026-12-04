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
| ⭐ **Stars** | 201.7k |
| 🍴 **Forks** | 77.3k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1426.0 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 3d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 17d ago</sub>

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
| 2026-12-04 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/e07e2e71aa3347b19e78244c7ecaeb299933489a) | tensorflower-gardener |
| 2026-12-04 | [Support optional SwapMemorySpace in XLA:CPU PjRt client and topology](https://github.com/tensorflow/tensorflow/commit/e39654c9e695760da0dd3ff3f2c2d36612759e53) | junwhanahn |
| 2026-12-04 | [[PJRT] Treat shared small inner dimensions as wider elements during t…](https://github.com/tensorflow/tensorflow/commit/a07733468749bd5122c6708abcdaca4d0cc2a88f) | hawkinsp |
| 2026-12-04 | [Use asymmetric dynamic quantization for legacy YNNPACK FullyConnected.](https://github.com/tensorflow/tensorflow/commit/429c018213d30145cf43a201564ce07635fa5b77) | dsharletg |
| 2026-12-04 | [[XLA:GPU] Enable RAFT U64 radix TopK by default and deprecate flag.](https://github.com/tensorflow/tensorflow/commit/e002faba58c2e9f5570612882f936371b43cbd81) | apivovarov |
| 2026-12-04 | [[XLA:SPMD] Strip disjoint region attributes from resharding collectives](https://github.com/tensorflow/tensorflow/commit/13e09f2678f2137bd5f952b7eca63551c361c409) | SamGinzburg |
| 2026-12-04 | [Add a c-api for PjRtExecutableLoadState. This allows it to be returne…](https://github.com/tensorflow/tensorflow/commit/50438ff1a5efa7a741d14d9351ad5916a47c3e8b) | pschuh |
| 2026-12-04 | [`PriorityFusionQueue::ComputePriorities` evaluates candidate fusions …](https://github.com/tensorflow/tensorflow/commit/5d41bcac466f8339e3e46123f59ba56a456d7b9e) | tensorflower-gardener |
| 2026-12-04 | [Validate FlexBuffer attribute payloads in YNNPACK delegate.](https://github.com/tensorflow/tensorflow/commit/5643943d4f4df8c652806e42370fdbd2be3b5dfc) | vksnk |
| 2026-12-04 | [[XLA:GPU] Add per-phase tile schedules over a block range.](https://github.com/tensorflow/tensorflow/commit/256e6a63c2645c96dc9f7a33a15ae306d42996ea) | sohaibiftikhar |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
