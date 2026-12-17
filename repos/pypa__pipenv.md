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
| 🐞 **Open issues + PRs** | [12](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 82% · HTML 17% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.14.1](https://github.com/pypa/pipenv/releases/tag/v2026.14.1) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.9 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.14.1](https://github.com/pypa/pipenv/releases/tag/v2026.14.1) — Release v2026.14.1
<sub>2026-12-16 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Fixed validation of `pylock.toml` files against PEP 751 specification
> - Fixed pure-python marker narrowing in the resolver when packages have mixed parent markers
> - Fixed Simple API metadata parsing to be more robust and keyed by SHA256 digest
> - Fixed missing type annotations for pylock packages to satisfy mypy
> …

### [v2026.14.0](https://github.com/pypa/pipenv/releases/tag/v2026.14.0) — Release v2026.14.0
<sub>2026-12-16 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Keep skipped direct references in the lock file, preserving resolution context for direct URL dependencies
> - Resolve direct references during dependency resolution and fix marker parity for more accurate environment targeting
> - Support OR branches in marker parsing, enabling correct handling of complex environment markers
> - Add `AGENTS.md` documentation to guide coding agents working in the repository
> …

### [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1) — Release v2026.13.1
<sub>2026-12-14 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve disjoint platform pins when combining requirement categories, preventing platform-specific dependency constraints from being incorrectly merged or dropped
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.13.0...v2026.13.1

### [v2026.13.0](https://github.com/pypa/pipenv/releases/tag/v2026.13.0) — Release v2026.13.0
<sub>2026-12-14 · 3d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Show bracketed section names in output for better visibility of Pipfile categories
> - Publish pytest and resolver coverage reports as CI artifacts
> **Changed**
> - Vendor updated pip (26.3.1), packaging, pipdeptree, and tomlkit
> …

### [v2026.12.6](https://github.com/pypa/pipenv/releases/tag/v2026.12.6) — Release v2026.12.6
<sub>2026-12-08 · 9d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Exit with a non-zero status code when `pipenv run` fails to execute a `[scripts]` entry, ensuring scripts and CI pipelines correctly detect execution failures
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.5...v2026.12.6

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-17 | [Merge pull request #6918 from AnshulDesai/fix/markers-or-group-preced…](https://github.com/pypa/pipenv/commit/28396a4756a1222a0ba7a4e13dde57d179dec755) | matteius |
| 2026-12-17 | [refactor(markers): remove unused merge_markers and normalize_marker_str](https://github.com/pypa/pipenv/commit/94637a51eebb5e78be41fd5664b74386495c5b28) | AnshulDesai |
| 2026-12-17 | [Merge pull request #6920 from Rhys-Lindmark/fix/requires-python-micro…](https://github.com/pypa/pipenv/commit/71a48953978122e72e2a0d3ed168f1a1e7dd81c7) | matteius |
| 2026-12-17 | [Merge pull request #6917 from mlscpqyz/fix/pylock-unpinned-marker-pac…](https://github.com/pypa/pipenv/commit/99a0d24d84043d291f09b9635243a04cd9a56752) | matteius |
| 2026-12-17 | [fix: keep micro-version Requires-Python bounds exact in markers](https://github.com/pypa/pipenv/commit/b89ed6ed8392a075d3aa1454e459ecab95f7b49e) | Rhys-Lindmark |
| 2026-12-16 | [fix: omit unpinned marker-excluded packages from pylock.toml](https://github.com/pypa/pipenv/commit/de3761bd1cc5d32d9960604f4e28dbe4013dc7ec) | mlscpqyz |
| 2026-12-16 | [Release v2026.14.1](https://github.com/pypa/pipenv/commit/2bb8cc2231615ca2540ad9c5f178ba9ce245465e) | matteius |
| 2026-12-16 | [Bumped version to 2026.14.1.](https://github.com/pypa/pipenv/commit/893a34d23878f68cc70155acd260d54227cdc73c) | matteius |
| 2026-12-16 | [Merge pull request #6914 from luxiaoyu070/fix/6905-pylock-validate](https://github.com/pypa/pipenv/commit/694a9d52df0f3d768f35a53062f11c9b66bd20e5) | matteius |
| 2026-12-16 | [Merge pull request #6913 from hasitpbhatt/fix/6906-pylock-environment…](https://github.com/pypa/pipenv/commit/d43ebda91f88018bb8ca7cfbd73674d4d43b7bd5) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
