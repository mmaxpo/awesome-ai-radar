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
| ⭐ **Stars** | 51.1k |
| 🍴 **Forks** | 21.0k |
| 🐞 **Open issues + PRs** | [1.8k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 424.2 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 1mo ago</sub>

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
<sub>2026-10-22 · 2mo ago</sub>

> We are pleased to announce the release of pandas 3.1.0.
> This release includes some new features, bug fixes, and performance improvements. We recommend that all users upgrade to this version.
> Highlights include:
> - [New `DataFrame.select()` and updated `DataFrame.filter()` method](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html#new-method-dataframe-select)
> - [Faster `pd.read_csv()`, with parallel reads of large files](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html#whatsnew-310-enhancements-read-csv)
> See the [detailed release notes](https://pandas.pydata.org/docs/whatsnew/v3.1.0.html) for a list of all the changes.
> …

### [v3.1.0rc0](https://github.com/pandas-dev/pandas/releases/tag/v3.1.0rc0) — pandas 3.1.0rc0 _(pre-release)_
<sub>2026-09-30 · 3mo ago</sub>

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
| 2026-12-31 | [BUG/PERF: DataFrame.unstack and Series.unstack with multiple levels i…](https://github.com/pandas-dev/pandas/commit/b83d7d153b6dc6c7c101120cefc161b47d34b49a) | rhshadrach |
| 2026-12-31 | [DEPR: positional option arguments in GroupBy, Resampler and window me…](https://github.com/pandas-dev/pandas/commit/3b3c30b82c6d673b8d57f6d741f6a51a0df70d5b) | jbrockmendel |
| 2026-12-31 | [BUG: read_html including rows of nested tables in the outer table (#7…](https://github.com/pandas-dev/pandas/commit/3937f1ba05a5b5bacd707472d0c978d6ee8adaec) | arnabdas1999 |
| 2026-12-31 | [BUG: DataFrame.__setitem__ with a dictionary view as the key (#73208)](https://github.com/pandas-dev/pandas/commit/018af2c2b3c95d30e04bc9a4fadb032508456028) | Vasudev-Sharma-13 |
| 2026-12-31 | [BUG: json_normalize raising TypeError for a null partway along record…](https://github.com/pandas-dev/pandas/commit/4332bd53bc86efac179799091b166b5ce53014cd) | kpdagrt22 |
| 2026-12-31 | [BUG: read_csv with converters reads serially again (GH#72466) (#72974)](https://github.com/pandas-dev/pandas/commit/d0b3d069802409ecd804195b619a51dec9c7a725) | jbrockmendel |
| 2026-12-31 | [BUG: date_range and timedelta_range with periods returning inexact va…](https://github.com/pandas-dev/pandas/commit/902585ab72967cc519b110d1d0c76c78669c3674) | jbrockmendel |
| 2026-12-31 | [BUG: qcut placing values on a quantile in the wrong bin (GH#16585) (#…](https://github.com/pandas-dev/pandas/commit/cd97228d8f7b49ad7ad9471e320524b607e08c36) | jbrockmendel |
| 2026-12-31 | [CI: fix Pyodide build with python-calamine 0.12 and numpy 2.6 (#73373)](https://github.com/pandas-dev/pandas/commit/2413d0e09a3ab39d79d4a712906d2c4dbab392e8) | jbrockmendel |
| 2026-12-31 | [BUG: Fix Stata weekly export at year boundaries (#73143)](https://github.com/pandas-dev/pandas/commit/6a62687c20d5b8421cf86fed6cde04e84a9209a1) | requirebuzz |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
