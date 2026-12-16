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
| 🐞 **Open issues + PRs** | [14](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 82% · HTML 17% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.14.1](https://github.com/pypa/pipenv/releases/tag/v2026.14.1) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.9 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.14.1](https://github.com/pypa/pipenv/releases/tag/v2026.14.1) — Release v2026.14.1
<sub>2026-12-16 · today</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Fixed validation of `pylock.toml` files against PEP 751 specification
> - Fixed pure-python marker narrowing in the resolver when packages have mixed parent markers
> - Fixed Simple API metadata parsing to be more robust and keyed by SHA256 digest
> - Fixed missing type annotations for pylock packages to satisfy mypy
> …

### [v2026.14.0](https://github.com/pypa/pipenv/releases/tag/v2026.14.0) — Release v2026.14.0
<sub>2026-12-16 · today</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Keep skipped direct references in the lock file, preserving resolution context for direct URL dependencies
> - Resolve direct references during dependency resolution and fix marker parity for more accurate environment targeting
> - Support OR branches in marker parsing, enabling correct handling of complex environment markers
> - Add `AGENTS.md` documentation to guide coding agents working in the repository
> …

### [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1) — Release v2026.13.1
<sub>2026-12-14 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve disjoint platform pins when combining requirement categories, preventing platform-specific dependency constraints from being incorrectly merged or dropped
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.13.0...v2026.13.1

### [v2026.13.0](https://github.com/pypa/pipenv/releases/tag/v2026.13.0) — Release v2026.13.0
<sub>2026-12-14 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Show bracketed section names in output for better visibility of Pipfile categories
> - Publish pytest and resolver coverage reports as CI artifacts
> **Changed**
> - Vendor updated pip (26.3.1), packaging, pipdeptree, and tomlkit
> …

### [v2026.12.6](https://github.com/pypa/pipenv/releases/tag/v2026.12.6) — Release v2026.12.6
<sub>2026-12-08 · 8d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Exit with a non-zero status code when `pipenv run` fails to execute a `[scripts]` entry, ensuring scripts and CI pipelines correctly detect execution failures
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.5...v2026.12.6

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [Release v2026.14.1](https://github.com/pypa/pipenv/commit/2bb8cc2231615ca2540ad9c5f178ba9ce245465e) | matteius |
| 2026-12-16 | [Bumped version to 2026.14.1.](https://github.com/pypa/pipenv/commit/893a34d23878f68cc70155acd260d54227cdc73c) | matteius |
| 2026-12-16 | [Merge pull request #6914 from luxiaoyu070/fix/6905-pylock-validate](https://github.com/pypa/pipenv/commit/694a9d52df0f3d768f35a53062f11c9b66bd20e5) | matteius |
| 2026-12-16 | [Merge pull request #6913 from hasitpbhatt/fix/6906-pylock-environment…](https://github.com/pypa/pipenv/commit/d43ebda91f88018bb8ca7cfbd73674d4d43b7bd5) | matteius |
| 2026-12-16 | [fix(pylock): key Simple API metadata by SHA256 digest](https://github.com/pypa/pipenv/commit/26405a30a13defb2df56548ff5831547bc0678c9) | hasitpbhatt |
| 2026-12-16 | [fix: annotate pylock packages for mypy](https://github.com/pypa/pipenv/commit/be1b9cd5bd079b98e2e8b7cce343206513c91222) | luxiaoyu070 |
| 2026-12-16 | [Merge pull request #6916 from matteius/docs/modernize-pr-template](https://github.com/pypa/pipenv/commit/2519bdc9f7fc42d0c0525cbecfa323dae52523e0) | matteius |
| 2026-12-16 | [docs: tell PR authors to run pre-commit before pushing](https://github.com/pypa/pipenv/commit/31d8df485827f6ae2d953dd3ce80e8e8180babe5) | matteius |
| 2026-12-16 | [docs: name the news fragment after the PR number](https://github.com/pypa/pipenv/commit/fb6e5c43fcbc56735295c34d1f58ade1dfe33514) | matteius |
| 2026-12-16 | [docs: modernize the pull request template](https://github.com/pypa/pipenv/commit/30f5d911032fe4c397afa36d0f159129fdd9c2f9) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
