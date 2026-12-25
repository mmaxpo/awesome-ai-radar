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
| 🐞 **Open issues + PRs** | [3](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 83% · HTML 17% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.17.3](https://github.com/pypa/pipenv/releases/tag/v2026.17.3) — 2026-12-25 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 238.5 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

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
<sub>2026-12-25 · today</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Reuse cached Simple API responses during `pylock` generation to avoid redundant network requests when the warm cache contains valid data
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.17.0...v2026.17.1

### [v2026.17.0](https://github.com/pypa/pipenv/releases/tag/v2026.17.0) — Release v2026.17.0
<sub>2026-12-25 · today</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Launch interactive Bash shell directly in compatibility mode for improved shell integration
> - Support native shell mode for a more seamless shell experience
> **Changed**
> - Defer CLI imports for version and help commands, improving startup performance
> …

### [v2026.16.0](https://github.com/pypa/pipenv/releases/tag/v2026.16.0) — Release v2026.16.0
<sub>2026-12-25 · today</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Install `pipdeptree` on demand for `graph` and `update` commands, removing it as a vendored dependency
> **Changed**
> - Vendored pipdeptree's Python graph core into Pipenv directly, simplifying the dependency graph worker and package model
> - Refactored `update` command to build reverse dependencies from installed metadata
> …

### [v2026.15.0](https://github.com/pypa/pipenv/releases/tag/v2026.15.0) — Release v2026.15.0
<sub>2026-12-24 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Audit locked dependency groups and persist verified dependency fixes to the lock file
> - Support project-aware audit that targets the active interpreter and rolls back paired lock writes on failure
> **Fixed**
> - Reject malformed pylock fields (non-string values, empty arrays, invalid nested paths) during both validation and direct conversion
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-25 | [Release v2026.17.3](https://github.com/pypa/pipenv/commit/3b6c0d2f0ee33db4a0ceaed176b4d277b7f68117) | matteius |
| 2026-12-25 | [Bumped version to 2026.17.3.](https://github.com/pypa/pipenv/commit/e35045bfe27b0611698076484c822d463693c64d) | matteius |
| 2026-12-25 | [fix: reject overlapping dev pins before writing pylock](https://github.com/pypa/pipenv/commit/bf2d5d8a893f8009692b93c04d2000dd1c322c67) | matteius |
| 2026-12-25 | [test: isolate cache warning assertions from CLI logging](https://github.com/pypa/pipenv/commit/1e16a47b698dd6f2303525c5233e35941c709f7b) | matteius |
| 2026-12-25 | [fix: restore an installable development lock for releases](https://github.com/pypa/pipenv/commit/0046f3504f6a9ca654bae84361411bec9d61975f) | matteius |
| 2026-12-25 | [Release v2026.17.2](https://github.com/pypa/pipenv/commit/9c1b763c7b0e894819cf82a100024c33d96f5493) | matteius |
| 2026-12-25 | [Bumped version to 2026.17.2.](https://github.com/pypa/pipenv/commit/2d8334ea2ffece73672428c657c2e77afdd9fff8) | matteius |
| 2026-12-25 | [upgrade lock](https://github.com/pypa/pipenv/commit/49eb48f4d6061c59360013479f09a66d90dc2e64) | matteius |
| 2026-12-25 | [Merge pull request #7021 from pypa/fix/simple-cache-transition](https://github.com/pypa/pipenv/commit/cb9cee2cf781c348355ba3001acaa9a7e02972bb) | matteius |
| 2026-12-25 | [fix: treat HTTP Vary mismatches as cache misses](https://github.com/pypa/pipenv/commit/f3db552c146994f7cb6899c9af9dfa8d855acd08) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
