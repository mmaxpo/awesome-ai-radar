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
| 🍴 **Forks** | 903 |
| 🐞 **Open issues + PRs** | [533](https://github.com/lmcinnes/umap/issues) |
| 💻 **Languages** | Python 100% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `umap` `dimensionality-reduction` `visualization` `machine-learning` `topological-data-analysis` |
| 🕒 **Last activity** | 2026-11-30 (yesterday) |
| 📅 **Created** | 2017-07-02 |
| 📦 **Latest release** | [release-0.6.0](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0) — 2026-11-10 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 108.2 MB |
| 🌐 **Website** | https://umap-learn.readthedocs.io |

## 📦 Recent releases

### [release-0.6.0](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0)
<sub>2026-11-10 · 21d ago</sub>

> **What's Changed**
> * Embed combined models without densMAP instead of failing with KeyError by @raashish1601 in https://github.com/lmcinnes/umap/pull/1304
> * Read neighbours straight from the CSR arrays in breadth_first_search() by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1326
> * Initialise new points in update() from the same neighbours as the graph by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1325
> * Allow plot.show() to display interactive plots with search by @Don-Yin in https://github.com/lmcinnes/umap/pull/1321
> * 0.6.0 release version by @lmcinnes in https://github.com/lmcinnes/umap/pull/1333
> …

### [release-0.6.0rc1](https://github.com/lmcinnes/umap/releases/tag/release-0.6.0rc1) _(pre-release)_
<sub>2026-11-03 · 28d ago</sub>

> **What's Changed**
> * Preserve input dtype in transform and fit_transform output by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1253
> * Add py.typed marker for type checkers by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1252
> * Fix _select_font_color ValueError on hex backgrounds by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1251
> * Remove fastmath=True from layouts.py optimization functions by @sebastianbreguel in https://github.com/lmcinnes/umap/pull/1255
> * Update pipelines to use uv and turn off macOS builds by @gclendenning in https://github.com/lmcinnes/umap/pull/1258
> …

### [release-0.5.12](https://github.com/lmcinnes/umap/releases/tag/release-0.5.12)
<sub>2026-04-08 · 7mo ago</sub>

> **What's Changed**
> * Remove nomic atlas reference from plotting.rst by @cakiki in https://github.com/lmcinnes/umap/pull/1238
> * [MINOR] Update README.rst by @cakiki in https://github.com/lmcinnes/umap/pull/1241
> * Remove more atlas references / fix doc build warnings by @cakiki in https://github.com/lmcinnes/umap/pull/1243
> * Fix for #1180 and #1200 - NaN loss on Parametric UMAP retraining. by @jacobgolding in https://github.com/lmcinnes/umap/pull/1244
> * Edit distance fixes + fast short ascii method (Myers) by @jh83775 in https://github.com/lmcinnes/umap/pull/1247
> …

### [release-0.5.11](https://github.com/lmcinnes/umap/releases/tag/release-0.5.11)
<sub>2026-01-12 · 10mo ago</sub>

> **What's Changed**
> * Deterministic sort for fast_knn_indices by @bohemian-miser in https://github.com/lmcinnes/umap/pull/1236
> **New Contributors**
> * @bohemian-miser made their first contribution in https://github.com/lmcinnes/umap/pull/1236
> **Full Changelog**: https://github.com/lmcinnes/umap/compare/release-0.5.10.post2...release-0.5.11

### [release-0.5.10.post2](https://github.com/lmcinnes/umap/releases/tag/release-0.5.10.post2)
<sub>2025-12-11 · 11mo ago</sub>

> **Full Changelog**: https://github.com/lmcinnes/umap/compare/release-0.5.10.post1...release-0.5.10.post2

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-30 | [Merge pull request #1305 from raashish1601/fix/transform-feature-count](https://github.com/lmcinnes/umap/commit/a287f87aca346e4a1e16c4106351f38c62d1c8fc) | lmcinnes |
| 2026-11-30 | [Merge branch 'master' into fix/transform-feature-count](https://github.com/lmcinnes/umap/commit/96c76b41f6f939f553c5e654170a40d173077db0) | lmcinnes |
| 2026-11-30 | [Merge pull request #1320 from AryanRG/fix/unique-single-sample-rows](https://github.com/lmcinnes/umap/commit/4a3652b2aa55ff5069571971a5e605556b0b13f6) | lmcinnes |
| 2026-11-30 | [Merge pull request #1357 from sebastianbreguel/fix/sparse-precomputed…](https://github.com/lmcinnes/umap/commit/08f4419a23f57a7e9872b5f2ebf0c80a629fa1da) | lmcinnes |
| 2026-11-30 | [Merge pull request #1373 from RavSinghChandan/y-object-labels](https://github.com/lmcinnes/umap/commit/89d1d71e355699b386c51be6952848ef56ad405f) | lmcinnes |
| 2026-11-30 | [Merge pull request #1376 from AHMETHAKANBEZIR1/fix/transform-disconne…](https://github.com/lmcinnes/umap/commit/99563fb22cbf15eae3a98d720f14ccc476117bfc) | lmcinnes |
| 2026-11-30 | [Merge pull request #1375 from AHMETHAKANBEZIR1/fix/update-disconnecti…](https://github.com/lmcinnes/umap/commit/fc4f16a4a68b9c4b95752dbf4ac6d82085d4e5cb) | lmcinnes |
| 2026-11-30 | [Merge pull request #1374 from AHMETHAKANBEZIR1/fix/zero-transform-epochs](https://github.com/lmcinnes/umap/commit/dc375792f3ec6c6e73aae7ae26e053a8106b1e8f) | lmcinnes |
| 2026-11-30 | [Exclude disconnected distances from UMAP transform bandwidth](https://github.com/lmcinnes/umap/commit/5bf8180c4a65f9fefe38b8eb6cf7bae10008bd8e) | AHMETHAKANBEZIR1 |
| 2026-11-30 | [Respect UMAP disconnection distance when updating the neighbor graph](https://github.com/lmcinnes/umap/commit/2b13b35704556f3c13977f3a355142c4921acc85) | AHMETHAKANBEZIR1 |

[See all commits ↗](https://github.com/lmcinnes/umap/commits)

## ⬇️ Get it

```bash
git clone https://github.com/lmcinnes/umap.git
```
