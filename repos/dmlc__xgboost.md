# dmlc/xgboost

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/dmlc/xgboost)

> Scalable, Portable and Distributed Gradient Boosting (GBDT, GBRT or GBM) Library,  for Python, R, Java, Scala, C and more. Runs on single machine, Hadoop, Spark, Dask, Flink and DataFlow

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | Gradient boosting that wins tabular-data competitions |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 29.1k |
| 🍴 **Forks** | 9.0k |
| 🐞 **Open issues + PRs** | [462](https://github.com/dmlc/xgboost/issues) |
| 💻 **Languages** | C++ 46% · Python 21% · Cuda 17% · R 7% · Scala 5% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `gbdt` `gbrt` `gbm` `distributed-systems` `xgboost` `machine-learning` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2014-02-06 |
| 📦 **Latest release** | [v3.3.1](https://github.com/dmlc/xgboost/releases/tag/v3.3.1) — 2026-09-15 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 38.5 MB |
| 🌐 **Website** | https://xgboost.readthedocs.io/ |

## 📦 Recent releases

### [v3.3.1](https://github.com/dmlc/xgboost/releases/tag/v3.3.1) — 3.3.1 Patch Release
<sub>2026-09-15 · 2mo ago</sub>

> This release is identical to 3.3.0 release, except that it now support Python 3.11.

### [v3.4.2](https://github.com/dmlc/xgboost/releases/tag/v3.4.2) — 3.4.2 Patch Release
<sub>2026-09-15 · 2mo ago</sub>

> This release is identical to 3.4.1 release, except that it now supports Python 3.11.

### [v3.4.1](https://github.com/dmlc/xgboost/releases/tag/v3.4.1) — 3.4.1 Patch Release
<sub>2026-08-15 · 3mo ago</sub>

> **What's Changed**
> * [jvm] Fix batch predict for SparseVector features (#12347)
> *  Fix model slicing with category container. (#12462)
> **Full Changelog**: https://github.com/dmlc/xgboost/compare/v3.4.0...v3.4.1
> **Additional artifacts**
> You can verify the downloaded packages by running the following command on your Unix shell:
> …

### [v3.4.0](https://github.com/dmlc/xgboost/releases/tag/v3.4.0) — Release 3.4.0 stable
<sub>2026-08-04 · 4mo ago</sub>

> **Release notes**
> https://xgboost.readthedocs.io/en/latest/changes/v3.4.0.html
> **Additional artifacts**
> You can verify the downloaded packages by running the following command on your Unix shell:
> ``` sh
> echo "<hash> <artifact>" | shasum -a 256 --check
> …

### [v3.3.0](https://github.com/dmlc/xgboost/releases/tag/v3.3.0) — Release 3.3.0 stable
<sub>2026-06-17 · 5mo ago</sub>

> **Release notes**
> https://xgboost.readthedocs.io/en/latest/changes/v3.3.0.html
> **Additional artifacts:**
> You can verify the downloaded packages by running the following command on your Unix shell:
> ``` sh
> echo "<hash> <artifact>" | shasum -a 256 --check
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Small optimizations for the thread pool (#12928)](https://github.com/dmlc/xgboost/commit/7717dfef9eb4a5e663a75c9d5d34058fb04d4269) | trivialfis |
| 2026-12-05 | [Implement CUDA split evaluation for scalar and vector leaves (#12933)](https://github.com/dmlc/xgboost/commit/99f7e9c93c56dbb62614912e561afcf8166be489) | trivialfis |
| 2026-12-05 | [[python] Add type hints to the kaggle-higgs and rmm_plugin demos (#12…](https://github.com/dmlc/xgboost/commit/3ffbb7045511c4ab5b9d9856be7adc5dcac30c86) | alienxviking |
| 2026-12-04 | [Fix stale interaction constraints in exact training (#12883)](https://github.com/dmlc/xgboost/commit/70625c8c69f0342685847e30b0138208409f2ecc) | vera-rubin |
| 2026-12-04 | [[R] Fix CMake unused flag warning. (#12936)](https://github.com/dmlc/xgboost/commit/b6b8dd9882f39205792044155b1307666f0c9ee1) | trivialfis |
| 2026-12-04 | [[R] Raise an error in xgb.cv when there are fewer rows than folds (#1…](https://github.com/dmlc/xgboost/commit/46b757d4513329894e37f9995b5a1d06f152878a) | Nityahapani |
| 2026-12-04 | [[R] Fix verbose early stopping best iteration output (#12646)](https://github.com/dmlc/xgboost/commit/a57535937f6c4eb3368a47e85a7be6d1297f52c2) | Mohit-25-tech |
| 2026-12-04 | [[GPU] Step the histogram entries in full and partial tiles. (#12818)](https://github.com/dmlc/xgboost/commit/562bbfd6b9811878c7b4e4e0d8f88cfce0381f1d) | RAMitchell |
| 2026-12-04 | [[python] Add type hints to the AFT survival and multiclass demos (#12…](https://github.com/dmlc/xgboost/commit/e2e7659502a940d1e450ff79f58440fd938eff32) | leninworld |
| 2026-12-04 | [Align the CUDA evaluator storage to the vector leaf implementation. (…](https://github.com/dmlc/xgboost/commit/ab3bdc78ac80924bd7eb0fd1fbf86587a36709eb) | trivialfis |

[See all commits ↗](https://github.com/dmlc/xgboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/dmlc/xgboost.git
```
