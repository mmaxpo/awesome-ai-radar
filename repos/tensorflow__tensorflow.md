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
| ⭐ **Stars** | 201.4k |
| 🍴 **Forks** | 77.3k |
| 🐞 **Open issues + PRs** | [3.5k](https://github.com/tensorflow/tensorflow/issues) |
| 💻 **Languages** | C++ 56% · Python 25% · MLIR 7% · Starlark 4% · HTML 4% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `tensorflow` `machine-learning` `python` `deep-learning` `deep-neural-networks` `neural-network` `ml` `distributed` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2015-11-07 |
| 📦 **Latest release** | [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1426.3 MB |
| 🌐 **Website** | https://tensorflow.org |

## 📦 Recent releases

### [v2.22.0](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0) — TensorFlow 2.22.0
<sub>2026-11-30 · 7d ago</sub>

> **Release 2.22.0**
> **TensorFlow**
> **Breaking Changes**
> * The TensorBoard dependency is no longer included by default. If you use `tf.summary.*` APIs or `tf.keras.callbacks.TensorBoard`, please install the `tensorboard` package separately (`pip install tensorboard`). Otherwise, TensorFlow will raise an `ImportError`.
> * In `tensorflow/c/experimental/filesystem/filesystem_interface.h`, removed `TF_TransactionToken` and associated APIs.
> **Major Features and Improvements**
> …

### [v2.22.0-rc1](https://github.com/tensorflow/tensorflow/releases/tag/v2.22.0-rc1) — TensorFlow 2.22.0-rc1 _(pre-release)_
<sub>2026-11-17 · 21d ago</sub>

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
| 2026-12-08 | [[XLA:GPU] Enable slice_padding.hlo with same-shape multi-output fusion](https://github.com/tensorflow/tensorflow/commit/ffec82ecfa5e16afb0a9e9de4c7e637fe53f778e) | dextero |
| 2026-12-08 | [[XLA] Visit call blocks contiguously in CallOutliner.](https://github.com/tensorflow/tensorflow/commit/0385159b8f62bfd3feeb36c393987a2203876063) | zvikinoza |
| 2026-12-08 | [[XLA:GPU] Register CuTeDSL FFI v3 handlers when exported by the runtime.](https://github.com/tensorflow/tensorflow/commit/88ae03e9635f29009c28e8a348b2333ea16c46aa) | chsigg |
| 2026-12-08 | [Add constant folding support for kShuffle::kRotate](https://github.com/tensorflow/tensorflow/commit/e42fd1c4d45d6b4985358c8ba2221dc3a42f60ac) | Kingston Mandisodza |
| 2026-12-08 | [Add down_cast<T>() methods to PjRtExecutable.](https://github.com/tensorflow/tensorflow/commit/c070bc23b9f73b514a714463b268c351c994e28a) | pschuh |
| 2026-12-08 | [Add shuffle expander pass for kShuffle.](https://github.com/tensorflow/tensorflow/commit/a86837ad7199ba73acbf9441ab2851ca9326e806) | Kingston Mandisodza |
| 2026-12-08 | [[XLA:GPU] Explicitly set same-shape multi-output fusion flag in unit …](https://github.com/tensorflow/tensorflow/commit/2d062dae2080f2e240676efd0b6f2f3f9818cf5d) | dextero |
| 2026-12-08 | [Propagate OpMetadata in hlo_sharding_util::FormatShape and ReverseFor…](https://github.com/tensorflow/tensorflow/commit/a7d5bf89306e20f058e5cd2c2cc222f8c0540533) | EusebioDM |
| 2026-12-08 | [[XLA:TPU] Clamp modular congruence for unbounded stepped slice indices](https://github.com/tensorflow/tensorflow/commit/b08e100ed90c36812eb933004050f6e22f38a468) | SamGinzburg |
| 2026-12-08 | [[XLA:GPU][NFC] Rename TilingSpace::GetValidTilings to GetCandidateTil…](https://github.com/tensorflow/tensorflow/commit/214eca65370b857eb68b40ffefa15451687980d2) | metaflow |

[See all commits ↗](https://github.com/tensorflow/tensorflow/commits)

## ⬇️ Get it

```bash
git clone https://github.com/tensorflow/tensorflow.git
```
