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
| 🐞 **Open issues + PRs** | [5](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 82% · HTML 17% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-23 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.14.5](https://github.com/pypa/pipenv/releases/tag/v2026.14.5) — 2026-12-23 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 237.8 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.14.5](https://github.com/pypa/pipenv/releases/tag/v2026.14.5) — Release v2026.14.5
<sub>2026-12-23 · today</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escaped Rich markup in CLI path and package name output to prevent formatting errors when paths or names contain markup-like characters
> - Escaped Rich markup in `check`, `scan`, and `audit` command output to prevent rendering issues with special characters
> - Preserved packages whose environment marker joins an `extra` condition with `or`, preventing incorrect package exclusion
> - Preserved decisive marker clauses that appear alongside unsupported marker comparisons
> …

### [v2026.14.4](https://github.com/pypa/pipenv/releases/tag/v2026.14.4) — Release v2026.14.4
<sub>2026-12-22 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in virtualenv paths, exception messages, and error output to prevent rendering artifacts
> - Print install output, script output, pylock paths, and errors without Rich markup parsing
> - Prefer CPython over PyPy when interpreter versions tie during environment resolution
> - Run `EDITOR` directly without a shell, and correctly handle editor values that include arguments
> …

### [v2026.14.3](https://github.com/pypa/pipenv/releases/tag/v2026.14.3) — Release v2026.14.3
<sub>2026-12-21 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in PEP 508 parse failure output to prevent formatting errors during `check` and `scan` commands
> - Print PEP 508 parse failure messages without markup or emoji processing for cleaner error output
> - Reject pylock files that are missing a `packages` array during `clean` operations
> - Read the correct lock file before inspecting installed packages during `clean` and `sync --clean`
> …

### [v2026.14.2](https://github.com/pypa/pipenv/releases/tag/v2026.14.2) — Release v2026.14.2
<sub>2026-12-18 · 4d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Support for `pylock.toml` as the only lock file format via new `lock_format` option
> - `pylock.toml` is now read during `check`, `scan`, and `audit` commands when it is the only lock file present
> - Build `pylock.toml` from the pure-python resolver's files
> **Fixed**
> …

### [v2026.14.1](https://github.com/pypa/pipenv/releases/tag/v2026.14.1) — Release v2026.14.1
<sub>2026-12-16 · 7d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Fixed validation of `pylock.toml` files against PEP 751 specification
> - Fixed pure-python marker narrowing in the resolver when packages have mixed parent markers
> - Fixed Simple API metadata parsing to be more robust and keyed by SHA256 digest
> - Fixed missing type annotations for pylock packages to satisfy mypy
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-23 | [Release v2026.14.5](https://github.com/pypa/pipenv/commit/fb2a0360dd70c3e630d491076dc89ff1d9fbe864) | matteius |
| 2026-12-23 | [Bumped version to 2026.14.5.](https://github.com/pypa/pipenv/commit/0323477a43e01059c3945b5f326ca94b1a09ab53) | matteius |
| 2026-12-23 | [Merge pull request #6958 from jimmyallinai/fix/rich-markup-cli-paths](https://github.com/pypa/pipenv/commit/6d8f0d8826e35e4e98d54203ade7a12717e4508c) | matteius |
| 2026-12-23 | [Merge pull request #6956 from pcbeingused33/fix/routines-rich-markup](https://github.com/pypa/pipenv/commit/48c74b0c8a415a79678da082e528ff6904959f22) | matteius |
| 2026-12-23 | [fix(audit): escape JSON-sourced count in output; make Windows path as…](https://github.com/pypa/pipenv/commit/dad6ec8a825825702ec1ebe3b0b06c0a624b9619) | matteius |
| 2026-12-23 | [fix: escape remaining markup interpolation sites and make init marker…](https://github.com/pypa/pipenv/commit/bfc98756926a7d8d8ad0369d1e4bc406bed47ae7) | matteius |
| 2026-12-23 | [Merge pull request #6959 from draarivpatel-ui/fix-extra-or-marker](https://github.com/pypa/pipenv/commit/91ef143b4aa6b17628294549c763fc22a74ebce1) | matteius |
| 2026-12-23 | [Merge pull request #6955 from jimmyallinai/fix/disjoint-equality-markers](https://github.com/pypa/pipenv/commit/4a66db5865ef24a9b0f05dd83b0adf5384fb7dfc) | matteius |
| 2026-12-23 | [refactor: drop os_name fold-in now that translate_markers keeps it](https://github.com/pypa/pipenv/commit/5f145f8df9b56648b989b932f04ac3f633812d57) | matteius |
| 2026-12-23 | [Merge main (os_name shorthand fix) into disjoint-equality-markers](https://github.com/pypa/pipenv/commit/f5bc369781979129cb469f07a76b5891639cc280) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
