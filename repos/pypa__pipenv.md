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
| 🐞 **Open issues + PRs** | [8](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 82% · HTML 17% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.14.4](https://github.com/pypa/pipenv/releases/tag/v2026.14.4) — 2026-12-22 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 237.5 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.14.4](https://github.com/pypa/pipenv/releases/tag/v2026.14.4) — Release v2026.14.4
<sub>2026-12-22 · today</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in virtualenv paths, exception messages, and error output to prevent rendering artifacts
> - Print install output, script output, pylock paths, and errors without Rich markup parsing
> - Prefer CPython over PyPy when interpreter versions tie during environment resolution
> - Run `EDITOR` directly without a shell, and correctly handle editor values that include arguments
> …

### [v2026.14.3](https://github.com/pypa/pipenv/releases/tag/v2026.14.3) — Release v2026.14.3
<sub>2026-12-21 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in PEP 508 parse failure output to prevent formatting errors during `check` and `scan` commands
> - Print PEP 508 parse failure messages without markup or emoji processing for cleaner error output
> - Reject pylock files that are missing a `packages` array during `clean` operations
> - Read the correct lock file before inspecting installed packages during `clean` and `sync --clean`
> …

### [v2026.14.2](https://github.com/pypa/pipenv/releases/tag/v2026.14.2) — Release v2026.14.2
<sub>2026-12-18 · 3d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Support for `pylock.toml` as the only lock file format via new `lock_format` option
> - `pylock.toml` is now read during `check`, `scan`, and `audit` commands when it is the only lock file present
> - Build `pylock.toml` from the pure-python resolver's files
> **Fixed**
> …

### [v2026.14.1](https://github.com/pypa/pipenv/releases/tag/v2026.14.1) — Release v2026.14.1
<sub>2026-12-16 · 6d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Fixed validation of `pylock.toml` files against PEP 751 specification
> - Fixed pure-python marker narrowing in the resolver when packages have mixed parent markers
> - Fixed Simple API metadata parsing to be more robust and keyed by SHA256 digest
> - Fixed missing type annotations for pylock packages to satisfy mypy
> …

### [v2026.14.0](https://github.com/pypa/pipenv/releases/tag/v2026.14.0) — Release v2026.14.0
<sub>2026-12-16 · 6d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Keep skipped direct references in the lock file, preserving resolution context for direct URL dependencies
> - Resolve direct references during dependency resolution and fix marker parity for more accurate environment targeting
> - Support OR branches in marker parsing, enabling correct handling of complex environment markers
> - Add `AGENTS.md` documentation to guide coding agents working in the repository
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [Merge pull request #6954 from matteius/fix/setuptools-runtime](https://github.com/pypa/pipenv/commit/eb311e4b9bfc56d4c66f5ee3a42304e9b32b580b) | matteius |
| 2026-12-22 | [chore: link the setuptools news fragment to PR #6954](https://github.com/pypa/pipenv/commit/9d43ab4c382fd300bae6ee4120f082a5161c8f09) | matteius |
| 2026-12-22 | [fix: keep setuptools as a build-only dependency](https://github.com/pypa/pipenv/commit/7d6213b6386ad67527d60fabb6f3b84897e3c0a1) | matteius |
| 2026-12-22 | [Release v2026.14.4](https://github.com/pypa/pipenv/commit/20d6bddc60e8b8468bbc00d29b5855699967ae53) | matteius |
| 2026-12-22 | [Bumped version to 2026.14.4.](https://github.com/pypa/pipenv/commit/e5e3e6a32f179306ff9b0b5126d91d342e0ba835) | matteius |
| 2026-12-22 | [Merge pull request #6952 from jimmyallinai/fix/requirements-compound-…](https://github.com/pypa/pipenv/commit/082a11a87d8e83b2d7a7c7d6ce99259be226fbfc) | matteius |
| 2026-12-22 | [Merge pull request #6953 from Alpenj/fix-lockfile-backup-replace](https://github.com/pypa/pipenv/commit/e7c4446063a422f3b1d3501f2f8a716dad851203) | matteius |
| 2026-12-22 | [fix: keep disjoint platform pins in compound requirements markers](https://github.com/pypa/pipenv/commit/69fc29a68d7c8dfde8c183c43ceb5022ca1a06e3) | jimmyallinai |
| 2026-12-22 | [Merge pull request #6891 from Songram-Biswas/fix/download-file-close-…](https://github.com/pypa/pipenv/commit/ff19cf26c59ad85597f4efc287497b971dbdd00c) | matteius |
| 2026-12-22 | [Merge pull request #6945 from sohan-bhat/fix/open-editor-arguments](https://github.com/pypa/pipenv/commit/d029d1ce057643ebf85813bdbf4007085df6ecf0) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
