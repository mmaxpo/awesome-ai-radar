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
| 🐞 **Open issues + PRs** | [772](https://github.com/catboost/catboost/issues) |
| 💻 **Languages** | C++ 78% · Python 11% · Cuda 3% · CMake 3% · Scala 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `machine-learning` `decision-trees` `gradient-boosting` `gbm` `gbdt` `python` `r` `kaggle` `gpu-computing` `catboost` `tutorial` `categorical-features` `gpu` `coreml` `data-science` `big-data` `cuda` `data-mining` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2017-07-18 |
| 📦 **Latest release** | [node-package-v1.27.0](https://github.com/catboost/catboost/releases/tag/node-package-v1.27.0) — 2026-02-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 1700.6 MB |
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
<sub>2026-02-18 · 9mo ago</sub>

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
<sub>2024-12-07 · 1y ago</sub>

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
| 2026-12-05 | [Bump cross-spawn from 7.0.3 to 7.1.2 in /catboost/python-package/catb…](https://github.com/catboost/catboost/commit/815074ebcf8941fc2a0220f4b1ff376ea885963b) | dependabot[bot] [49699333+dependabot |
| 2026-12-04 | [Bump ws from 8.21.0 to 8.23.1 in /catboost/python-package/catboost/wi…](https://github.com/catboost/catboost/commit/d1008d776005af04970d45f5af87e07086adf731) | dependabot[bot] [49699333+dependabot |
| 2026-12-04 | [Fix use-after-free](https://github.com/catboost/catboost/commit/d0450f70e0825c347396e0049fab6100c7ea9d4a) | vmordovin |
| 2026-12-04 | [Document the non-null argument of IYsonConsumer::OnRaw](https://github.com/catboost/catboost/commit/51abd3d155dd62fe7832fd707520eeba484db958) | babenko |
| 2026-12-04 | [[ya] Исправить ошибки flake8 в build/scripts](https://github.com/catboost/catboost/commit/4936973fa3b7c8e40b1a84c4df2f64e30da4e459) | da-eliseev |
| 2026-12-04 | [Add opt-in HNSW graph row prefetch](https://github.com/catboost/catboost/commit/6c07326051e35d5d531275f7402a9a20ce2b9998) | henax |
| 2026-12-04 | [Bump terser from 5.19.2 to 5.51.4 in /catboost/python-package/catboos…](https://github.com/catboost/catboost/commit/688442942706f491a9183c208e05d13e5721ccd2) | dependabot[bot] [49699333+dependabot |
| 2026-12-03 | [Включить KOTLINC_COLD_C1=yes по умолчанию (с -Xss8m и поддержкой в Ja…](https://github.com/catboost/catboost/commit/b4ff1670e9d7b6f9deb691a335d0893644543812) | Dim434 |
| 2026-12-03 | [Remove legacy Cython build configuration](https://github.com/catboost/catboost/commit/562b2c41a7c0940c9412c2c95ca010f9d6d76b5a) | dimdim1177 |
| 2026-12-02 | [Update contrib/libs/brotli to 1.2.1](https://github.com/catboost/catboost/commit/83a1079b5ffc540e879e9e0c91f4419c4443f129) | robot-piglet |

[See all commits ↗](https://github.com/catboost/catboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/catboost/catboost.git
```
