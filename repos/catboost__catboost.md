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
| ⭐ **Stars** | 9.3k |
| 🍴 **Forks** | 1.4k |
| 🐞 **Open issues + PRs** | [787](https://github.com/catboost/catboost/issues) |
| 💻 **Languages** | C++ 78% · Python 11% · Cuda 3% · CMake 3% · Scala 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `machine-learning` `decision-trees` `gradient-boosting` `gbm` `gbdt` `python` `r` `kaggle` `gpu-computing` `catboost` `tutorial` `categorical-features` `gpu` `coreml` `data-science` `big-data` `cuda` `data-mining` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2017-07-18 |
| 📦 **Latest release** | [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — 2026-02-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1702.3 MB |
| 🌐 **Website** | https://catboost.ai |

## 📦 Recent releases

### [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — Node package release 1.27.0 
<sub>2026-02-21 · 10mo ago</sub>

> (uses `catboostmodel` native libraries from the main CatBoost release v1.2.10)
> * Fix prediction of type `Probability` on CPUs that do not have SSE4 instruction set (that includes all ARM CPUs).
>   Values with probability 0 have been erroneously computed as `nan`.
> * Fix a race condition in error messages in exceptions in multithreaded programs.
> * \[Performance\]\[Windows\] `__SSE__` compiler flag was not enabled for Windows builds with MSVC compiler. This affected code that relied on this flag including quantization during model inference. It is important to note that the compiler itself was configured for SSE support and could still apply automatic SSE optimizations.
> * \[Build\] Switch to Conan 2.x. #2582
> …

### [v1.2.10](https://github.com/catboost/catboost/releases/tag/v1.2.10) — 1.2.10
<sub>2026-02-19 · 10mo ago</sub>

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
| 2026-12-29 | [Update contrib/libs/flatbuffers to 24.12.23](https://github.com/catboost/catboost/commit/23da643cd2463f0ab2692cc591f7c56bb7a2edd7) | robot-piglet |
| 2026-12-29 | [Detect occupied IPv4 and IPv6 ports on macOS in Python PortManager](https://github.com/catboost/catboost/commit/6d3aa9eebb329a987ae4ed75df08a76a171045c7) | stupidhobbit |
| 2026-12-29 | [Register PyOS_getsig and PyOS_setsig in library/python/symbols](https://github.com/catboost/catboost/commit/4353c9b5f957cda6ac540ebd8254dff9d87d3e18) | shadchin |
| 2026-12-28 | [Intermediate changes](https://github.com/catboost/catboost/commit/47bc2706cbacad49fd5a4ad7e83a21bb017af6ea) | robot-piglet |
| 2026-12-28 | [Ждать завершения процесса по pidfd в yatest на Linux](https://github.com/catboost/catboost/commit/59a6016703e75a2864f81793f1f60185d9816857) | oleksii |
| 2026-12-28 | [Choose between dynamic and static linking using environment variables…](https://github.com/catboost/catboost/commit/d4cba59b815ca8f7083e0ffe3b25cda12315bf80) | andrey-khropov |
| 2026-12-28 | [Fix and generalize bindings generation and linking options for static…](https://github.com/catboost/catboost/commit/9686b2e1d6a5a35be87320d4394e30ee4302eec9) | andrey-khropov |
| 2026-12-28 | [Use Y_NO_UNIQUE_ADDRESS instead [[no_unique_address]] for Windows builds](https://github.com/catboost/catboost/commit/7077bc9bdbf4acd7ecd63e92445d1071edda261e) | yuri-pechatnov |
| 2026-12-28 | [YTFLOW: Allow empty deleters to share storage in ref-counted wrappers](https://github.com/catboost/catboost/commit/9310a6e1652ab58ef3b8e2010644d1ed7b6a7b3d) | yuri-pechatnov |
| 2026-12-28 | [Make CatBoost LDA projections deterministic for ranking and regression](https://github.com/catboost/catboost/commit/5ba3991ce6f08be1051f997a24990deff20c05b1) | tobo |

[See all commits ↗](https://github.com/catboost/catboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/catboost/catboost.git
```
