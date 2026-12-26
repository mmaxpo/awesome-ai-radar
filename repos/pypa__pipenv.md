# pypa/pipenv

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/pypa/pipenv)

>  Python Development Workflow for Humans.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🐍 Python & backend tooling |
| **Project** | — |
| **Why it's worth a look** | Python dependency and virtualenv manager |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 25.0k |
| 🍴 **Forks** | 1.9k |
| 🐞 **Open issues + PRs** | [9](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 83% · HTML 17% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-26 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.17.4](https://github.com/pypa/pipenv/releases/tag/v2026.17.4) — 2026-12-26 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 238.5 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.17.4](https://github.com/pypa/pipenv/releases/tag/v2026.17.4) — Release v2026.17.4
<sub>2026-12-26 · today</sub>

> **🤖 AI-Generated Changelog**
> **Performance**
> - Improved startup time by deferring loading of `urllib3`, `ssl`, and `http.client` modules until they are needed
> **Fixed**
> - Expanded variables in `WORKON_HOME` environment setting again
> - Excluded paths with query parameters from PyPI mirror URL matching
> …

### [v2026.17.3](https://github.com/pypa/pipenv/releases/tag/v2026.17.3) — Release v2026.17.3
<sub>2026-12-25 · today</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Reject overlapping dev pins before writing pylock to prevent invalid lock file generation
> - Restore installable development lock for releases to ensure correct dependency resolution
> - Reject overlapping development dependency pins before writing the lockfile, preventing invalid lock states
> - Restore installable development lock for release workflows
> …

### [v2026.17.1](https://github.com/pypa/pipenv/releases/tag/v2026.17.1) — Release v2026.17.1
<sub>2026-12-25 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Reuse cached Simple API responses during `pylock` generation to avoid redundant network requests when the warm cache contains valid data
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.17.0...v2026.17.1

### [v2026.17.0](https://github.com/pypa/pipenv/releases/tag/v2026.17.0) — Release v2026.17.0
<sub>2026-12-25 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Launch interactive Bash shell directly in compatibility mode for improved shell integration
> - Support native shell mode for a more seamless shell experience
> **Changed**
> - Defer CLI imports for version and help commands, improving startup performance
> …

### [v2026.16.0](https://github.com/pypa/pipenv/releases/tag/v2026.16.0) — Release v2026.16.0
<sub>2026-12-25 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Install `pipdeptree` on demand for `graph` and `update` commands, removing it as a vendored dependency
> **Changed**
> - Vendored pipdeptree's Python graph core into Pipenv directly, simplifying the dependency graph worker and package model
> - Refactored `update` command to build reverse dependencies from installed metadata
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-26 | [Release v2026.17.4](https://github.com/pypa/pipenv/commit/4795ea00615bd10b1756ca26799097a681039793) | matteius |
| 2026-12-26 | [Bumped version to 2026.17.4.](https://github.com/pypa/pipenv/commit/93582b2e38d25ddb1134c18d9f297c38b22389e1) | matteius |
| 2026-12-26 | [Merge pull request #7034 from ItsLimitlezz/faster-start](https://github.com/pypa/pipenv/commit/e0646b988dd6015fc3214029bbc3b145de131d18) | matteius |
| 2026-12-26 | [Merge pull request #7033 from ItsLimitlezz/workon-home-variables](https://github.com/pypa/pipenv/commit/9cfe0e502d105a26b0064221a1921e19f0f7409c) | matteius |
| 2026-12-26 | [Merge pull request #7031 from pcbeingused33/fix/cli-rich-markup-paths](https://github.com/pypa/pipenv/commit/a2c6d42a5c55eda6502a229616c140c5b7b13b4a) | matteius |
| 2026-12-26 | [Merge pull request #7028 from Roshan-w/fix/git-ssh-shorthand](https://github.com/pypa/pipenv/commit/012fa98ec0d2ca2c277ce3fd8e56b248090eaac3) | matteius |
| 2026-12-26 | [Merge pull request #7032 from jimmyallinai/fix/url-scheme-case-verify…](https://github.com/pypa/pipenv/commit/f96f3190d353c73f9ddc74f596eaae148ac6df40) | matteius |
| 2026-12-26 | [perf: start commands without loading urllib3, ssl and http.client](https://github.com/pypa/pipenv/commit/2f769adfeb4bdbc2cb378c0fc7f4b79fd139ea25) | ItsLimitlezz |
| 2026-12-26 | [fix: expand variables in WORKON_HOME again](https://github.com/pypa/pipenv/commit/bd231e65e8c95cb408971d080ea62776355f4922) | ItsLimitlezz |
| 2026-12-26 | [Merge pull request #7030 from ItsLimitlezz/project-file-utf-8](https://github.com/pypa/pipenv/commit/b2b087221a8bb6b3c6e19f9d185baa63ca910912) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
