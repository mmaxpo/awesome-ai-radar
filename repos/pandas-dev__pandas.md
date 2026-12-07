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
| 🍴 **Forks** | 20.8k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 419.5 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 6d ago</sub>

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
<sub>2026-09-17 · 2mo ago</sub>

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
| 2026-12-07 | [API: Require data in Index constructor signatures (#72869)](https://github.com/pandas-dev/pandas/commit/d5894cd04eaca59acb7cf7b9ac9319821833a6f6) | tobi0412 |
| 2026-12-07 | [DEPR: join keyword in DataFrame.update (GH#21855) (#71784)](https://github.com/pandas-dev/pandas/commit/599a6472b61d496aebef189d30c379045d7ad484) | jbrockmendel |
| 2026-12-07 | [BUG: Series flex comparisons treat None/NA as missing like operators …](https://github.com/pandas-dev/pandas/commit/7a1e0e97d1a54b491ff6d1ac1a3d5436e8312b83) | jbrockmendel |
| 2026-12-07 | [DEPR: from_dict(orient="index") with a list-like value after a scalar…](https://github.com/pandas-dev/pandas/commit/d59aad90f6fbf282b9f3f9e8fba5b2c7c18998c4) | jbrockmendel |
| 2026-12-07 | [TST Fix ODS time fixture values (#72658)](https://github.com/pandas-dev/pandas/commit/e9de1db3825a1a44b4208b7436390b48f3c3d22d) | akshat-tumkur |
| 2026-12-07 | [BUG: keep the last value for repeated positions in Arrow setitem (GH#…](https://github.com/pandas-dev/pandas/commit/ff1d6f5751d3e14b4dd0eb811909150859839fd9) | jbrockmendel |
| 2026-12-07 | [BUG: to_datetime with unit skipped format inference for strings (GH#6…](https://github.com/pandas-dev/pandas/commit/d0277fb74f5bc3d7a28bc92300f8669922300ef8) | jbrockmendel |
| 2026-12-07 | [DOC: clarify what DataFrame.agg and Series.agg pass to func (GH#49528…](https://github.com/pandas-dev/pandas/commit/efaef0c7eea103f07f5b7d746cb2ec6b82570344) | jbrockmendel |
| 2026-12-07 | [BUG: label all ticks on short intraday and string-index line plots (G…](https://github.com/pandas-dev/pandas/commit/7ad9f25f5b07ae2ea39b5ba3b2549742eeedc46c) | jbrockmendel |
| 2026-12-07 | [BUG: reject invalid orient in read_json (#72876)](https://github.com/pandas-dev/pandas/commit/a88c2714372db74580fd1d4b282279894c6fd861) | Pyeong-an |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
