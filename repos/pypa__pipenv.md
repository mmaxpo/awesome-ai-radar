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
| 🐞 **Open issues + PRs** | [13](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 82% · HTML 17% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-20 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.14.2](https://github.com/pypa/pipenv/releases/tag/v2026.14.2) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 237.2 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.14.2](https://github.com/pypa/pipenv/releases/tag/v2026.14.2) — Release v2026.14.2
<sub>2026-12-18 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Support for `pylock.toml` as the only lock file format via new `lock_format` option
> - `pylock.toml` is now read during `check`, `scan`, and `audit` commands when it is the only lock file present
> - Build `pylock.toml` from the pure-python resolver's files
> **Fixed**
> …

### [v2026.14.1](https://github.com/pypa/pipenv/releases/tag/v2026.14.1) — Release v2026.14.1
<sub>2026-12-16 · 4d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Fixed validation of `pylock.toml` files against PEP 751 specification
> - Fixed pure-python marker narrowing in the resolver when packages have mixed parent markers
> - Fixed Simple API metadata parsing to be more robust and keyed by SHA256 digest
> - Fixed missing type annotations for pylock packages to satisfy mypy
> …

### [v2026.14.0](https://github.com/pypa/pipenv/releases/tag/v2026.14.0) — Release v2026.14.0
<sub>2026-12-16 · 4d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Keep skipped direct references in the lock file, preserving resolution context for direct URL dependencies
> - Resolve direct references during dependency resolution and fix marker parity for more accurate environment targeting
> - Support OR branches in marker parsing, enabling correct handling of complex environment markers
> - Add `AGENTS.md` documentation to guide coding agents working in the repository
> …

### [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1) — Release v2026.13.1
<sub>2026-12-14 · 5d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve disjoint platform pins when combining requirement categories, preventing platform-specific dependency constraints from being incorrectly merged or dropped
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.13.0...v2026.13.1

### [v2026.13.0](https://github.com/pypa/pipenv/releases/tag/v2026.13.0) — Release v2026.13.0
<sub>2026-12-14 · 6d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Show bracketed section names in output for better visibility of Pipfile categories
> - Publish pytest and resolver coverage reports as CI artifacts
> **Changed**
> - Vendor updated pip (26.3.1), packaging, pipdeptree, and tomlkit
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-20 | [Merge pull request #6932 from Eruditi/fix/clean-pylock-without-packages](https://github.com/pypa/pipenv/commit/e69ef5bdbbd4f2712ec4ad3126db845992865440) | matteius |
| 2026-12-20 | [fix(clean): reject a pylock that has no packages array](https://github.com/pypa/pipenv/commit/ceb74767e43e6b25725ebd77d97533a184320faf) | Eruditi |
| 2026-12-20 | [Merge pull request #6928 from qwe75983/fix/clean-install-lock](https://github.com/pypa/pipenv/commit/ba389f93fd57fd5d1827e0bd82ee75cbae83a8c5) | matteius |
| 2026-12-19 | [fix: read the chosen lock before inspecting installed packages](https://github.com/pypa/pipenv/commit/389870f02b7428bd10dc84ebcbd52a83c12b4f11) | qwe75983 |
| 2026-12-19 | [fix: use the installation lock for clean and sync --clean](https://github.com/pypa/pipenv/commit/97fe52f2d930cf98ed42d59b9a29cf12f31960bf) | qwe75983 |
| 2026-12-18 | [Merge pull request #6915 from luxiaoyu070/fix/6904-pylock-errors](https://github.com/pypa/pipenv/commit/93fb366a44fabac996a2dd39343177f91c46ef94) | matteius |
| 2026-12-18 | [Check failure propagation for both lock formats and local resolver lo…](https://github.com/pypa/pipenv/commit/b15ba52e1d918c589eeb7d7c7e0ff268bcd28b02) | luxiaoyu070 |
| 2026-12-18 | [fix: merge main and read local Simple index pages for pylock](https://github.com/pypa/pipenv/commit/af5472543718e561c5f1c13245d158be96a38240) | luxiaoyu070 |
| 2026-12-18 | [Release v2026.14.2](https://github.com/pypa/pipenv/commit/47f585314c3406dee9691c08a8342acbb42c27c5) | matteius |
| 2026-12-18 | [Bumped version to 2026.14.2.](https://github.com/pypa/pipenv/commit/9ed6c7ea9f0e50efdb1de62c34db7d4ed0f99fe9) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
