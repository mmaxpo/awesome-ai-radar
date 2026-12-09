# lmcinnes/umap

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/lmcinnes/umap)

> Uniform Manifold Approximation and Projection

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📈 Classic ML, data science & vision |
| **Project** | — |
| **Why it's worth a look** | UMAP: fast dimensionality reduction and visualization |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 8.3k |
| 🍴 **Forks** | 904 |
| 🐞 **Open issues + PRs** | [534](https://github.com/lmcinnes/umap/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `umap` `dimensionality-reduction` `visualization` `machine-learning` `topological-data-analysis` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2017-07-02 |
| 📦 **Latest release** | [release-0.6.0](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0) — 2026-11-10 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 108.5 MB |
| 🌐 **Website** | https://umap-learn.readthedocs.io |

## 📦 Recent releases

### [release-0.6.0](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0)
<sub>2026-11-10 · 29d ago</sub>

> **What's Changed**
> * Embed combined models without densMAP instead of failing with KeyError by @raashish1601 in https://github.com/lmcinnes/umap/pull/1304
> * Read neighbours straight from the CSR arrays in breadth_first_search() by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1326
> * Initialise new points in update() from the same neighbours as the graph by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1325
> * Allow plot.show() to display interactive plots with search by @Don-Yin in https://github.com/lmcinnes/umap/pull/1321
> * 0.6.0 release version by @lmcinnes in https://github.com/lmcinnes/umap/pull/1333
> …

### [release-0.6.0rc1](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0rc1) _(pre-release)_
<sub>2026-11-03 · 1mo ago</sub>

> **What's Changed**
> * Preserve input dtype in transform and fit_transform output by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1253
> * Add py.typed marker for type checkers by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1252
> * Fix _select_font_color ValueError on hex backgrounds by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1251
> * Remove fastmath=True from layouts.py optimization functions by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1255
> * Update pipelines to use uv and turn off macOS builds by @gclendenning in https://github.com/lmcinnes/umap/pull/1258
> …

### [release-0.5.12](https://github.com/lmcinnes/umap/releases/tag/release-0.5.12)
<sub>2026-04-08 · 8mo ago</sub>

> **What's Changed**
> * Remove nomic atlas reference from plotting.rst by @cakiki in https://github.com/lmcinnes/umap/pull/1238
> * [MINOR] Update README.rst by @cakiki in https://github.com/lmcinnes/umap/pull/1241
> * Remove more atlas references / fix doc build warnings by @cakiki in https://github.com/lmcinnes/umap/pull/1243
> * Fix for #1180 and #1200 - NaN loss on Parametric UMAP retraining. by @jacobgolding in https://github.com/lmcinnes/umap/pull/1244
> * Edit distance fixes + fast short ascii method (Myers) by @jh83775 in https://github.com/lmcinnes/umap/pull/1247
> …

### [release-0.5.11](https://github.com/lmcinnes/umap/releases/tag/release-0.5.11)
<sub>2026-01-12 · 11mo ago</sub>

> **What's Changed**
> * Deterministic sort for fast_knn_indices by @bohemian-miser in https://github.com/lmcinnes/umap/pull/1236
> **New Contributors**
> * @bohemian-miser made their first contribution in https://github.com/lmcinnes/umap/pull/1236
> **Full Changelog**: https://github.com/lmcinnes/umap/compare/release-0.5.10.post2...release-0.5.11

### [release-0.5.10.post2](https://github.com/lmcinnes/umap/releases/tag/release-0.5.10.post2)
<sub>2025-12-11 · 12mo ago</sub>

> **Full Changelog**: https://github.com/lmcinnes/umap/compare/release-0.5.10.post1...release-0.5.10.post2

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [Merge pull request #1382 from lmcinnes/adaptive-negative-range](https://github.com/lmcinnes/umap/commit/a2c6b80ed665a9fd5c8b32530a7816d76e3952f6) | lmcinnes |
| 2026-12-08 | [Merge pull request #1315 from ybai08/fix-count-distance-log-factorial](https://github.com/lmcinnes/umap/commit/bd6dd166241cd7f52aa652c4812206fee565b443) | lmcinnes |
| 2026-12-07 | [Size the hard-negative window from the data ("auto" negative_selectio…](https://github.com/lmcinnes/umap/commit/5d7d7a35e94603c4f97ad63adfb77d3e7cf40ae9) | lmcinnes |
| 2026-12-07 | [Merge pull request #1381 from Eruditi/fix/init-row-count-validation](https://github.com/lmcinnes/umap/commit/cfa87e8d3c0c7b60cef9928aee69d6bcdff6260a) | lmcinnes |
| 2026-12-07 | [Reject user-supplied init with mismatched row count](https://github.com/lmcinnes/umap/commit/c1b2d238ead119b4a84b4f45f48880afc3608ca0) | Eruditi |
| 2026-12-02 | [Merge pull request #1313 from MohammadHijjawi97/fix-update-densmap-gr…](https://github.com/lmcinnes/umap/commit/6d2f6bdc5106001c41a31c8e1e847fb27dc65a13) | lmcinnes |
| 2026-11-30 | [Merge pull request #1305 from raashish1601/fix/transform-feature-count](https://github.com/lmcinnes/umap/commit/a287f87aca346e4a1e16c4106351f38c62d1c8fc) | lmcinnes |
| 2026-11-30 | [Merge branch 'master' into fix-update-densmap-graph-dists](https://github.com/lmcinnes/umap/commit/edcb1da9b44adcccae63f1bc82db57ee0a4fdfc2) | MohammadHijjawi97 |
| 2026-11-30 | [Merge branch 'master' into fix/transform-feature-count](https://github.com/lmcinnes/umap/commit/96c76b41f6f939f553c5e654170a40d173077db0) | lmcinnes |
| 2026-11-30 | [Merge pull request #1320 from AryanRG/fix/unique-single-sample-rows](https://github.com/lmcinnes/umap/commit/4a3652b2aa55ff5069571971a5e605556b0b13f6) | lmcinnes |

[See all commits ↗](https://github.com/lmcinnes/umap/commits)

## ⬇️ Get it

```bash
git clone https://github.com/lmcinnes/umap.git
```
