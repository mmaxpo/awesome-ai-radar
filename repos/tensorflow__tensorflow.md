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
| ⭐ **Stars** | 200.2k |
| 🍴 **Forks** | 77.2k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1435.0 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 15d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 28d ago</sub>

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
| 2026-12-16 | [[XLA] Fall back to replicated FFT when shuffle matrix overflows.](https://github.com/tensorflow/tensorflow/commit/204c8ef4476d641d67860a6e7a003bfbf25a848f) | mkuperst |
| 2026-12-16 | [Map unmapped scan, batch ragged_dot, and TopK dims to need_replication.](https://github.com/tensorflow/tensorflow/commit/ce158dfeaf41c3e5e8c6d7b2d9d1b8a07ba2facc) | bixia1 |
| 2026-12-16 | [Read slim model weights with positional reads instead of an unbuffere…](https://github.com/tensorflow/tensorflow/commit/830f3f5b24ba5253941fba316bc2de485d135081) | majiddadashi |
| 2026-12-16 | [[XLA] Fix DotGeneralScaleSubdimensionsOverflow with DCHECKs enabled](https://github.com/tensorflow/tensorflow/commit/82877857e4feef0a0b19f7c5d7059094c9d5e638) | tensorflower-gardener |
| 2026-12-16 | [[XLA:GPU] Hoist per-channel dot scales into widening converts.](https://github.com/tensorflow/tensorflow/commit/2ffd6325f5f33d0e9c00c6f46cb7bb455133f22d) | iumitakgun |
| 2026-12-16 | [[XLA:GPU] Destroy autotuner candidates under the shared GPU lock.](https://github.com/tensorflow/tensorflow/commit/b2a2e150ee45dd964a0ddcb1a537327acc575bd6) | tensorflower-gardener |
| 2026-12-15 | [Migrate XLA away from GPU forwarding headers in service/gpu and backe…](https://github.com/tensorflow/tensorflow/commit/a6ccc0308fd4c9dceff293631b7699f168d9c752) | pifon2a |
| 2026-12-15 | [[xla:gpu] Poll non-blocking NCCL window register](https://github.com/tensorflow/tensorflow/commit/9d55f1a54f43820fe74a31892237f00207829a8c) | SujeethJinesh |
| 2026-12-15 | [Fix float-to-int64/uint64 overflow in tf.dtypes.saturate_cast.](https://github.com/tensorflow/tensorflow/commit/486954ced51d66292ab8db9fd78e47d6dad24be5) | paulmcmullin |
| 2026-12-15 | [Stamp QUANTIZE from INT8/UINT8 to INT16 as version 6.](https://github.com/tensorflow/tensorflow/commit/a2e959f31f9a509290f890a5cbfc68ede9a9d5e1) | junjiang-lab |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
