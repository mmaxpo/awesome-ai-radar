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
| ⭐ **Stars** | 29.3k |
| 🍴 **Forks** | 9.1k |
| 🐞 **Open issues + PRs** | [514](https://github.com/dmlc/xgboost/issues) |
| 💻 **Languages** | C++ 46% · Python 21% · Cuda 16% · R 7% · Scala 5% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `gbdt` `gbrt` `gbm` `distributed-systems` `xgboost` `machine-learning` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2014-02-06 |
| 📦 **Latest release** | [v3.5.0](https://github.com/dmlc/xgboost/releases/tag/v3.5.0) — 2026-12-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 38.9 MB |
| 🌐 **Website** | https://xgboost.readthedocs.io/ |

## 📦 Recent releases

### [v3.5.0](https://github.com/dmlc/xgboost/releases/tag/v3.5.0) — Release 3.5.0 stable
<sub>2026-12-21 · 12d ago</sub>

> **Release notes**
> https://xgboost.readthedocs.io/en/latest/changes/v3.5.0.html
> **Additional artifacts**
> You can verify the downloaded packages by running the following command on your Unix shell:
> ``` sh
> echo "<hash>  <artifact>" | shasum -a 256 --check
> …

### [v3.3.1](https://github.com/dmlc/xgboost/releases/tag/v3.3.1) — 3.3.1 Patch Release
<sub>2026-09-15 · 3mo ago</sub>

> This release is identical to 3.3.0 release, except that it now support Python 3.11.

### [v3.4.2](https://github.com/dmlc/xgboost/releases/tag/v3.4.2) — 3.4.2 Patch Release
<sub>2026-09-15 · 3mo ago</sub>

> This release is identical to 3.4.1 release, except that it now supports Python 3.11.

### [v3.4.1](https://github.com/dmlc/xgboost/releases/tag/v3.4.1) — 3.4.1 Patch Release
<sub>2026-08-15 · 4mo ago</sub>

> **What's Changed**
> * [jvm] Fix batch predict for SparseVector features (#12347)
> *  Fix model slicing with category container. (#12462)
> **Full Changelog**: https://github.com/dmlc/xgboost/compare/v3.4.0...v3.4.1
> **Additional artifacts**
> You can verify the downloaded packages by running the following command on your Unix shell:
> …

### [v3.4.0](https://github.com/dmlc/xgboost/releases/tag/v3.4.0) — Release 3.4.0 stable
<sub>2026-08-04 · 5mo ago</sub>

> **Release notes**
> https://xgboost.readthedocs.io/en/latest/changes/v3.4.0.html
> **Additional artifacts**
> You can verify the downloaded packages by running the following command on your Unix shell:
> ``` sh
> echo "<hash> <artifact>" | shasum -a 256 --check
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-02 | [[CI] Ensure that xgb-ci.gpu is using EC2 worker's local Docker cache …](https://github.com/dmlc/xgboost/commit/02733efdbc0d09600af332dcbeeb801783796086) | chyunsu3 |
| 2027-01-02 | [Fix mypy errors (#13083)](https://github.com/dmlc/xgboost/commit/e07836120cf41091be670576e5ca3ff4a90471fe) | chyunsu3 |
| 2027-01-02 | [[CI] Restore the baked GPU image archive before RunsOn jobs](https://github.com/dmlc/xgboost/commit/a889ae30a385b6df75c69b5f731ba353547c7dcb) | chyunsu3 |
| 2027-01-02 | [[cat] Don't apply `missing` to the categorical columns of a dataframe…](https://github.com/dmlc/xgboost/commit/b8850c4e25c52cb932ceb3eb53768f9d71cf976e) | xinxuxin |
| 2027-01-02 | [[python] Convert NumPy scalars in list and tuple parameters (#12951)](https://github.com/dmlc/xgboost/commit/2059145677636525ad9bc95571067c4186a44a64) | mekala27-45 |
| 2027-01-01 | [[R] Fix CRAN UBSAN checks. (#13020)](https://github.com/dmlc/xgboost/commit/ff58dbab955a4f45baf6c811e910c6dde0adc9d5) | trivialfis |
| 2026-12-31 | [[R] force .Call() calls to use symbols (not names) (#13059)](https://github.com/dmlc/xgboost/commit/ed28b96be95bf072391dfb6baa40c24928d9736f) | jameslamb |
| 2026-12-28 | [Preserve full-width array addresses in the C API demos on Win64 (#13045)](https://github.com/dmlc/xgboost/commit/ecb1891b321e26f9db2c9f50144bbda7d76fa24b) | 1akashkalita |
| 2026-12-27 | [[python] Run every callback when one of them stops the training (#13042)](https://github.com/dmlc/xgboost/commit/50a104ab96d2e88eece16dbe1fa0687c04ccdf6e) | hassaanch23 |
| 2026-12-23 | [Basic support for ppc64le. (#13019)](https://github.com/dmlc/xgboost/commit/e691f346ecb9f94b60c79525dc9a5b6ded269e1c) | trivialfis |

[See all commits ↗](https://github.com/dmlc/xgboost/commits)

## ⬇️ Get it

```bash
git clone https://github.com/dmlc/xgboost.git
```
