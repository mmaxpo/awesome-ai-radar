# catboost/catboost

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/catboost/catboost)

> A fast, scalable, high performance Gradient Boosting on Decision Trees library, used for ranking, classification, regression and other machine learning tasks for Python, R, Java, C++. Supports computation on CPU and GPU.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | Gradient boosting that handles categorical features well |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 9.2k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [768](https://github.com/catboost/catboost/issues) |
| 💻 **Languages** | C++ 78% · Python 11% · Cuda 3% · CMake 3% · Scala 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `machine-learning` `decision-trees` `gradient-boosting` `gbm` `gbdt` `python` `r` `kaggle` `gpu-computing` `catboost` `tutorial` `categorical-features` `gpu` `coreml` `data-science` `big-data` `cuda` `data-mining` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2017-07-18 |
| 📦 **Latest release** | [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — 2026-02-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1701.0 MB |
| 🌐 **Website** | https://catboost.ai |

## 📦 Recent releases

### [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — Node package release 1.27.0 
<sub>2026-02-21 · 9mo ago</sub>

> (uses `catboostmodel` native libraries from the main CatBoost release v1.2.10)
> * Fix prediction of type `Probability` on CPUs that do not have SSE4 instruction set (that includes all ARM CPUs).
>   Values with probability 0 have been erroneously computed as `nan`.
> * Fix a race condition in error messages in exceptions in multithreaded programs.
> * \[Performance\]\[Windows\] `__SSE__` compiler flag was not enabled for Windows builds with MSVC compiler. This affected code that relied on this flag including quantization during model inference. It is important to note that the compiler itself was configured for SSE support and could still apply automatic SSE optimizations.
> * \[Build\] Switch to Conan 2.x. #2582
> …

### [v1.2.10](https://github.com/catboost/catboost/releases/tag/v1.2.10) — 1.2.10
<sub>2026-02-19 · 9mo ago</sub>

> **New features**
> * \[JVM applier\] Add `predictTransposed` method #2927. Thanks to @levs2001.
> * \[Spark\]: Support Spark 4.0.x and 4.1.x #2946. Thanks to @jdries.

### [v1.2.9](https://github.com/catboost/catboost/releases/tag/v1.2.9) — 1.2.9
<sub>2026-02-18 · 10mo ago</sub>

> > :warning: **There are no JVM artifacts for this release due to issues with publishing.**: They are available in the next release 1.2.10.
> **Major changes**
> * \[Python-package\] Add [`polars`](https://docs.pola.rs/api/python/stable/reference/index.html) input data support. #2524.
>   `Polars` data structures are supported for features, labels and auxiliary data like `weight`, `timestamp` etc.
> **New features**
> * \[R-package\] Make 'predict' an S3 method #1657. Thanks to @david-cortes.
> …

### [v1.2.8](https://github.com/catboost/catboost/releases/tag/v1.2.8) — 1.2.8
<sub>2025-04-13 · 1y ago</sub>

> **Python package**
> * Support Python 3.13 #2748. Thanks to @jeremy010203.
> * Support NumPy 2.x. #2671
> * Drop support for obsolete Python 3.7.
> * Use the proper name of the implementation class as a string id when storing values calculated for custom metrics on GPU. #1792
> * Propagate exceptions from custom metrics code on GPU. #1792
> …

### [node-package-v1.26.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.26.0) — Node package release 1.26.0
<sub>2024-12-07 · 2y ago</sub>

> (uses `catboostmodel` native libraries from the main CatBoost release v1.2.7)
> * Fix MultiClassification models support. #1903
> * Fix predict on GPU. #1901, #1923.
> * Make specifying categorical features parameter optional.
> * Support text and embedding features. #2523
> * Add support for 'MultiProbability' prediction type
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [Write about numba and numba-cuda packages for tests.](https://github.com/catboost/catboost/commit/bce5af5d55c0e4fd8db7d888608952363772bc2d) | andrey-khropov |
| 2026-12-15 | [add TStdStringStream: up to 20% profit; optimize zero-copy input-stre…](https://github.com/catboost/catboost/commit/2bb70a7114cf30908cb3fbb1772ef4bcff73bd27) | ilnurkh |
| 2026-12-15 | [Fix MultiQuantile dimension calculation in the CatBoost Python helper](https://github.com/catboost/catboost/commit/6a6eea92b084eefb1b81aafc93ff6f3a5f144923) | Evgueni-Petrov-aka-espetrov |
| 2026-12-14 | [Temporarily remove MultiQuantile support on GPU from docs until the n…](https://github.com/catboost/catboost/commit/5a0f5496958ea36714c6b1b933482eb92c3b3df0) | andrey-khropov |
| 2026-12-14 | [Support MultiQuantile loss on GPU](https://github.com/catboost/catboost/commit/ff5876b05d484ed5aa87d2edca6780f183aa98bc) | giraffe |
| 2026-12-14 | [better proxying args in TFunctionRef](https://github.com/catboost/catboost/commit/d4648303df424884a1d7a6140532917abaa29dfe) | ilnurkh |
| 2026-12-14 | [Add exported-model code tests to CI](https://github.com/catboost/catboost/commit/3527167822a51e42decdf4f5700190a06c51596c) | kiwoongyoon |
| 2026-12-13 | [Use 'setup-rig' action instead of 'setup-r' because the latter is bro…](https://github.com/catboost/catboost/commit/171429798092c531f198e167774aa2ba6b971974) | andrey-khropov |
| 2026-12-13 | [Fix: load JSON files using utf-8 encoding.](https://github.com/catboost/catboost/commit/61dd41b644706a4a01e98b1378688d942b29b3ac) | andrey-khropov |
| 2026-12-12 | [Clarify the rule about macros naming.](https://github.com/catboost/catboost/commit/8d1e5399db5e124b850a8d7b7050490637fd2a03) | andrey-khropov |

[See all commits ↗](https://github.com/catboost/catboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/catboost/catboost.git
```
