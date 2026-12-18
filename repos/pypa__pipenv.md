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
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.14.1](https://github.com/pypa/pipenv/releases/tag/v2026.14.1) — 2026-12-16 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 237.1 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.14.1](https://github.com/pypa/pipenv/releases/tag/v2026.14.1) — Release v2026.14.1
<sub>2026-12-16 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Fixed validation of `pylock.toml` files against PEP 751 specification
> - Fixed pure-python marker narrowing in the resolver when packages have mixed parent markers
> - Fixed Simple API metadata parsing to be more robust and keyed by SHA256 digest
> - Fixed missing type annotations for pylock packages to satisfy mypy
> …

### [v2026.14.0](https://github.com/pypa/pipenv/releases/tag/v2026.14.0) — Release v2026.14.0
<sub>2026-12-16 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Keep skipped direct references in the lock file, preserving resolution context for direct URL dependencies
> - Resolve direct references during dependency resolution and fix marker parity for more accurate environment targeting
> - Support OR branches in marker parsing, enabling correct handling of complex environment markers
> - Add `AGENTS.md` documentation to guide coding agents working in the repository
> …

### [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1) — Release v2026.13.1
<sub>2026-12-14 · 3d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve disjoint platform pins when combining requirement categories, preventing platform-specific dependency constraints from being incorrectly merged or dropped
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.13.0...v2026.13.1

### [v2026.13.0](https://github.com/pypa/pipenv/releases/tag/v2026.13.0) — Release v2026.13.0
<sub>2026-12-14 · 4d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Show bracketed section names in output for better visibility of Pipfile categories
> - Publish pytest and resolver coverage reports as CI artifacts
> **Changed**
> - Vendor updated pip (26.3.1), packaging, pipdeptree, and tomlkit
> …

### [v2026.12.6](https://github.com/pypa/pipenv/releases/tag/v2026.12.6) — Release v2026.12.6
<sub>2026-12-08 · 10d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Exit with a non-zero status code when `pipenv run` fails to execute a `[scripts]` entry, ensuring scripts and CI pipelines correctly detect execution failures
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.5...v2026.12.6

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [Release v2026.14.2](https://github.com/pypa/pipenv/commit/47f585314c3406dee9691c08a8342acbb42c27c5) | matteius |
| 2026-12-18 | [Bumped version to 2026.14.2.](https://github.com/pypa/pipenv/commit/9ed6c7ea9f0e50efdb1de62c34db7d4ed0f99fe9) | matteius |
| 2026-12-18 | [Merge pull request #6926 from wonderg/fix/install-rollback-6923](https://github.com/pypa/pipenv/commit/66c8fbe0c6ae56879fce0ee43a98b0fcbadb1b47) | matteius |
| 2026-12-18 | [Merge pull request #6921 from Lushiyao5/fix/local-file-authority](https://github.com/pypa/pipenv/commit/42bd7b1ab089d7ebf4d06039df2f96822f47ca8f) | matteius |
| 2026-12-18 | [Merge pull request #6925 from Rhys-Lindmark/feat/lock-format-pylock](https://github.com/pypa/pipenv/commit/7ee3f237d168484d3f02376a4d02ef0445a47a38) | matteius |
| 2026-12-17 | [fix: restore lockfiles when adding a package fails](https://github.com/pypa/pipenv/commit/351ad6377a25e939e1f6c3ca72205060b35512d1) | wonderg |
| 2026-12-17 | [feat: read pylock.toml in check, scan and audit when it is the only lock](https://github.com/pypa/pipenv/commit/6753c23267ae47a0001a2a5f6a5e0ef4de562821) | Rhys-Lindmark |
| 2026-12-17 | [feat: add lock_format to make pylock.toml the only lock file](https://github.com/pypa/pipenv/commit/c5c9f3cecea113f0b3edd501a7d8c2a8d554376a) | Rhys-Lindmark |
| 2026-12-17 | [Merge pull request #6922 from Rhys-Lindmark/feat/pylock-from-resolver…](https://github.com/pypa/pipenv/commit/f07c77ff8eb5c86d0d0c883d20b7667db4963fb6) | matteius |
| 2026-12-17 | [docs: note the resolver-files name, dedup order and index comparison](https://github.com/pypa/pipenv/commit/cc8a4dd5cd784379fde14b096aff744df68dc967) | Rhys-Lindmark |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
