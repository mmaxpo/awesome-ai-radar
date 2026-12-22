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
| ⭐ **Stars** | 50.9k |
| 🍴 **Forks** | 20.9k |
| 🐞 **Open issues + PRs** | [1.7k](https://github.com/pandas-dev/pandas/issues) |
| 💻 **Languages** | Python 91% · Cython 6% · C 1% |
| 📜 **License** | BSD-3-Clause |
| 🏷 **Topics** | `data-analysis` `pandas` `flexible` `alignment` `python` `data-science` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 423.3 MB |
| 🌐 **Website** | https://pandas.pydata.org |

## 📦 Recent releases

### [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — pandas 3.1.2
<sub>2026-11-30 · 21d ago</sub>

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
| 2026-12-22 | [DEPR: ExtensionArray subclasses without __array__ (GH#45093) (#71690)](https://github.com/pandas-dev/pandas/commit/da086f86dcfdb009cec315c263e8d5eeb8ac7155) | jbrockmendel |
| 2026-12-22 | [BUG: preserve IntEnum in DataFrame constructor when dtype=object (#70…](https://github.com/pandas-dev/pandas/commit/41ce818b760a90b0348859d58c7dadddc2c3f139) | tanveer-arch |
| 2026-12-21 | [BUG: setitem of NaT/all-NaN float values into str column raised (#72634)](https://github.com/pandas-dev/pandas/commit/c07159293a63274d474bded296ee8108f1da645c) | jbrockmendel |
| 2026-12-21 | [BUG: iloc setitem with a range or array-like key wrote only the diago…](https://github.com/pandas-dev/pandas/commit/597b53d3eda74082d199c84a3897eb3374490b1f) | jbrockmendel |
| 2026-12-21 | [DOC: fix broken links in blog posts (GH#70086) (#73167)](https://github.com/pandas-dev/pandas/commit/d52ffb7acacde65204643e55e7c4f04ad5750dee) | paulakrasik |
| 2026-12-21 | [BUG: Index.drop and MultiIndex.drop accept invalid errors values (#73…](https://github.com/pandas-dev/pandas/commit/a7179321aa2fa601ae812185feafcbfc8892cf4f) | rashedrana |
| 2026-12-21 | [CI: Update pixi.lock (#73154)](https://github.com/pandas-dev/pandas/commit/70ed595dd9504227646badbd36650849ef5b6a7b) | github-actions[bot] |
| 2026-12-21 | [ENH: Add SECURITY.md (#70746)](https://github.com/pandas-dev/pandas/commit/f717564372b0666c1f14dcf501f5271580941a49) | rhshadrach |
| 2026-12-21 | [BLD: Prefer 'python' over 'python3' in find_program for meson 1.13 (#…](https://github.com/pandas-dev/pandas/commit/9710083adcb9b9e684fc615ab1832cb2854a990f) | mroeschke |
| 2026-12-21 | [DEPR: Tick division by a numeric array returning timedelta64 (GH#4046…](https://github.com/pandas-dev/pandas/commit/d95fd92f3ffcbf4b9a3f1d1bdbc896b739bc8961) | jbrockmendel |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
