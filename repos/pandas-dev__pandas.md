# pandas-dev/pandas

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/pandas-dev/pandas)

> Flexible and powerful data analysis / manipulation library for Python, providing labeled data structures similar to R data.frame objects, statistical functions, and much more

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🐍 Python & backend tooling |
| **Project** | — |
| **Why it's worth a look** | The standard Python data-analysis library (cheat sheet in doc/cheatsheet) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 50.8k |
| 🍴 **Forks** | 20.9k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 422.4 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 16d ago</sub>

> We are pleased to announce the release of pandas 3.1.2.
> This is a patch release in the 3.1.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.1.x series upgrade to this version.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.1.2.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.1.*
> Or from conda-forge
> …

### [v3.1.1](https://github.com/pandas-dev/pandas/releases/tag/v3.1.1) — pandas 3.1.1
<sub>2026-11-04 · 1mo ago</sub>

> We are pleased to announce the release of pandas 3.1.1.
> This is a patch release in the 3.1.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.1.x series upgrade to this version.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.1.1.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.1.*
> Or from conda-forge
> …

### [v3.1.0](https://github.com/pandas-dev/pandas/releases/tag/v3.1.0) — pandas 3.1.0
<sub>2026-10-22 · 1mo ago</sub>

> We are pleased to announce the release of pandas 3.1.0.
> This release includes some new features, bug fixes, and performance improvements. We recommend that all users upgrade to this version.
> Highlights include:
> - [New `DataFrame.select()` and updated `DataFrame.filter()` method](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html#new-method-dataframe-select)
> - [Faster `pd.read_csv()`, with parallel reads of large files](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html#whatsnew-310-enhancements-read-csv)
> See the [detailed release notes](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html) for a list of all the changes.
> …

### [v3.1.0rc0](https://github.com/pandas-dev/pandas/releases/tag/v3.1.0rc0) — pandas 3.1.0rc0 _(pre-release)_
<sub>2026-09-30 · 2mo ago</sub>

> We are pleased to announce a release candidate for pandas 3.1.0.
> See the [whatsnew](https://pandas.pydata.org/docs/dev/whatsnew/v3.1.0.html) for a list of all the changes.
> The release can be installed from PyPI:
>     python -m pip install --upgrade --pre pandas==3.1.0rc0
> Or from conda-forge
>     conda install -c conda-forge/label/pandas_rc pandas==3.1.0rc0
> …

### [v3.0.6](https://github.com/pandas-dev/pandas/releases/tag/v3.0.6) — pandas 3.0.6
<sub>2026-09-17 · 3mo ago</sub>

> We are pleased to announce the release of pandas 3.0.6.
> This is a patch release in the 3.0.x series and includes some regression fixes and bug fixes. We recommend that all users of the 3.0.x series upgrade to this version. This is also the first release to support Python 3.15.
> See the [full whatsnew](https://pandas.pydata.org/docs/whatsnew/v3.0.6.html) for a list of all the changes.
> Pandas 3.0 supports Python 3.11 and higher.
> The release can be installed from PyPI:
>     python -m pip install --upgrade pandas==3.0.*
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [PERF: vectorize WeekOfMonth and LastWeekOfMonth on arrays (#72911)](https://github.com/pandas-dev/pandas/commit/3260ed1b428fddc1cd56490726bd50dfab7d2c6e) | fangchenli |
| 2026-12-17 | [BUG: DataFrame.unstack(sort=False) mislabels columns when the level h…](https://github.com/pandas-dev/pandas/commit/d83b825eb8320af0bc7a7ba65df299a89f34ff87) | Faxulous |
| 2026-12-16 | [BUG: keep missing values in _replace_with_mask for PyArrow dictionari…](https://github.com/pandas-dev/pandas/commit/4803e008312a1761567bef26f40a5d771aee2af2) | fangchenli |
| 2026-12-16 | [BUG: apply convert_css to header and index cells in Styler.to_latex l…](https://github.com/pandas-dev/pandas/commit/d234eb9b0b0d9bdfaaebaccd71b33c9a3425826d) | Abhi-2526 |
| 2026-12-16 | [BUG: sub-microsecond offset in business day offsets (#72896)](https://github.com/pandas-dev/pandas/commit/b28c4d88fc1f9eab908558450674cb16611c7c6e) | fangchenli |
| 2026-12-16 | [BUG: cut drops the min/max value when the bin edge adjustment rounds …](https://github.com/pandas-dev/pandas/commit/7f5cc3bc53af07ffd9407d0202690a9018a4f7c2) | arunsahabytes |
| 2026-12-16 | [DOC: Slim the README (#73109)](https://github.com/pandas-dev/pandas/commit/e90795ff0e9a648ffd1eb23385cea9749b0ea19d) | afeld |
| 2026-12-16 | [DOC: fix single-page builds of notebooks (#73072)](https://github.com/pandas-dev/pandas/commit/7ca68bcd24c8acbf32eefb7dde6892a0ac185bb8) | afeld |
| 2026-12-16 | [DOC: Make tutorials/guides plain language (#72931)](https://github.com/pandas-dev/pandas/commit/666069e5fcbbb8b0fffd55c60757e0d325957d1a) | afeld |
| 2026-12-16 | [BUG: remove stray *args/**kwargs from Rolling.max (#73024)](https://github.com/pandas-dev/pandas/commit/17395376f96242d27b8bd84c40702dbb13557d44) | jbrockmendel |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
