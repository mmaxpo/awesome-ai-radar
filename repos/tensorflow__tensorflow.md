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
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1438.9 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 18d ago</sub>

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
| 2026-12-19 | [compat: Update forward compatibility horizon to 2026-12-19](https://github.com/tensorflow/tensorflow/commit/07096a905eb52ab7f2d484265af6890e0c5ad2d6) | tensorflower-gardener |
| 2026-12-19 | [Update GraphDef version to 2811.](https://github.com/tensorflow/tensorflow/commit/a0bddbb8eb1e05e1c9d5608822d0bb6dff00d24b) | tensorflower-gardener |
| 2026-12-19 | [[XLA:GPU][NFC] Look up XTile kernel buffers through KernelBuffers.](https://github.com/tensorflow/tensorflow/commit/2ee45af8a923b9884fcfe7ea2b55a31451b4a98b) | sohaibiftikhar |
| 2026-12-19 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/ceb830d16e97244ad97cef654fa1bf37c61d14f5) | tensorflower-gardener |
| 2026-12-19 | [Automated Code Change](https://github.com/tensorflow/tensorflow/commit/8af089bdcc71a572ba64bd7db1e3f62d01e7a7d1) | tensorflower-gardener |
| 2026-12-19 | [[Mosaic TPU] Add `tpu.top_k` op.](https://github.com/tensorflow/tensorflow/commit/1e22c10bc7fc3522d964106eb09be5144230ad24) | yueshengys |
| 2026-12-19 | [Add an CommonPjRtClientArgs struct to simplify splitting out construc…](https://github.com/tensorflow/tensorflow/commit/611ff3300ac358bf5aaea1ae5bafdc764b98a494) | pschuh |
| 2026-12-19 | [[IFRT] Clarify `HostBufferSemantics` and `host_buffer_hold` lifetime …](https://github.com/tensorflow/tensorflow/commit/c742913b99a3f1be623b04e8a27957704e5d381d) | hyeontaek |
| 2026-12-19 | [Support cross-memory-kind IFRT CopyArraySlices and UpdateArraySlices.](https://github.com/tensorflow/tensorflow/commit/3db4eeaf18285ca08fcc157a89a89b011a4c0741) | junwhanahn |
| 2026-12-19 | [[SDY] Handle size-1 named meshes inside manual computations in ShardM…](https://github.com/tensorflow/tensorflow/commit/9753385e7cbd1fd5f2206cb1d9e134075c112c82) | Varcho |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
