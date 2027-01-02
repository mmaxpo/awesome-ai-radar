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
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2010-08-24 |
| 📦 **Latest release** | [v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 424.6 MB |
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
| 2027-01-01 | [BUG: Fix min and max for all-NA IntervalArray (#72954)](https://github.com/pandas-dev/pandas/commit/6bdb6ce33f38145a9141e272b76a86c9fb917c83) | kaushik-6712 |
| 2027-01-01 | [BUG: DataFrame.to_xml raising TypeError for a text buffer (#72516)](https://github.com/pandas-dev/pandas/commit/368c04c21cc0fc6ce4f2e68ea7f49519d02a525b) | twelfthlabor |
| 2027-01-01 | [BUG: Respect rcParams colors in DataFrame.boxplot and plot.box (GH#57…](https://github.com/pandas-dev/pandas/commit/4a2227a09d492ebaded2fdefd9508c38a1041558) | yshyuk |
| 2027-01-01 | [DOC remove unavailable old documentation versions (#73428)](https://github.com/pandas-dev/pandas/commit/9536a569bde39d6060a5054c7b13a8593656a899) | nikexiaobai |
| 2027-01-01 | [BUG: read_csv pyarrow engine mishandling newlines in values (GH#59009…](https://github.com/pandas-dev/pandas/commit/7c309a014af3ca0faf1834b5bdb963020517d269) | jbrockmendel |
| 2027-01-01 | [BUG: DataFrame constructor not copying tz-aware and period Series (#7…](https://github.com/pandas-dev/pandas/commit/395d188c5d67a3f063a4356da6fdb42fe1847da7) | jbrockmendel |
| 2027-01-01 | [PERF: size the ismember hashtable for its load factor (#73417)](https://github.com/pandas-dev/pandas/commit/a6f3bbc4865f131c9959088734df9a36f1ac6a28) | fangchenli |
| 2027-01-01 | [PERF: date_range with anchored offsets from multiples of the offset (…](https://github.com/pandas-dev/pandas/commit/3fca1349a2562f4bf69feb4dafc5368922a6e7c2) | fangchenli |
| 2026-12-31 | [BUG/PERF: DataFrame.unstack and Series.unstack with multiple levels i…](https://github.com/pandas-dev/pandas/commit/b83d7d153b6dc6c7c101120cefc161b47d34b49a) | rhshadrach |
| 2026-12-31 | [DEPR: positional option arguments in GroupBy, Resampler and window me…](https://github.com/pandas-dev/pandas/commit/3b3c30b82c6d673b8d57f6d741f6a51a0df70d5b) | jbrockmendel |

[See all commits ↗](https://github.com/pandas-dev/pandas/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pandas-dev/pandas.git
```
