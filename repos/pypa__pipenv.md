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
| 🐞 **Open issues + PRs** | [19](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 83% · HTML 17% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-27 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.18.0](https://github.com/pypa/pipenv/releases/tag/v2026.18.0) — 2026-12-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 239.1 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.18.0](https://github.com/pypa/pipenv/releases/tag/v2026.18.0) — Release v2026.18.0
<sub>2026-12-27 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - **Virtual environment management**
>   - Recreate a virtualenv in the same location and keep the destination path consistent across retries
>   - Abort virtualenv replacement if partial removal leaves it in a broken state; keep retrying when mounted on a volume
>   - Keep the existing virtualenv when `--python` names the Python already in use
> …

### [v2026.17.4](https://github.com/pypa/pipenv/releases/tag/v2026.17.4) — Release v2026.17.4
<sub>2026-12-26 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Performance**
> - Improved startup time by deferring loading of `urllib3`, `ssl`, and `http.client` modules until they are needed
> **Fixed**
> - Expanded variables in `WORKON_HOME` environment setting again
> - Excluded paths with query parameters from PyPI mirror URL matching
> …

### [v2026.17.3](https://github.com/pypa/pipenv/releases/tag/v2026.17.3) — Release v2026.17.3
<sub>2026-12-25 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Reject overlapping dev pins before writing pylock to prevent invalid lock file generation
> - Restore installable development lock for releases to ensure correct dependency resolution
> - Reject overlapping development dependency pins before writing the lockfile, preventing invalid lock states
> - Restore installable development lock for release workflows
> …

### [v2026.17.1](https://github.com/pypa/pipenv/releases/tag/v2026.17.1) — Release v2026.17.1
<sub>2026-12-25 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Reuse cached Simple API responses during `pylock` generation to avoid redundant network requests when the warm cache contains valid data
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.17.0...v2026.17.1

### [v2026.17.0](https://github.com/pypa/pipenv/releases/tag/v2026.17.0) — Release v2026.17.0
<sub>2026-12-25 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Launch interactive Bash shell directly in compatibility mode for improved shell integration
> - Support native shell mode for a more seamless shell experience
> **Changed**
> - Defer CLI imports for version and help commands, improving startup performance
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-27 | [Merge pull request #7063 from pypa/fix/docutils-alerts](https://github.com/pypa/pipenv/commit/8996cc6f1122e92fd70e4a9d5d4d3a08c13307b2) | matteius |
| 2026-12-27 | [fix: use patched Docutils without breaking development installs](https://github.com/pypa/pipenv/commit/323cc4f74d4b233a99ca659de85b8082a6a19263) | matteius |
| 2026-12-27 | [Merge pull request #7062 from pypa/fix/windows-ci-optional](https://github.com/pypa/pipenv/commit/c9619069f8a002345f8b90b00810a254622b0964) | matteius |
| 2026-12-27 | [Merge pull request #7059 from ItsLimitlezz/relative-python-path](https://github.com/pypa/pipenv/commit/b37947c42b2158f6ce5611bb0bed0ebc58f06461) | matteius |
| 2026-12-27 | [test: respect Windows path normalization in the Python link test](https://github.com/pypa/pipenv/commit/2c5edf48cc7c15330c99f3fafb3026ac811dec44) | matteius |
| 2026-12-27 | [fix: make Windows Defender setup optional in CI](https://github.com/pypa/pipenv/commit/211a21a72b097470dc5d8e948525720c1d8995c8) | matteius |
| 2026-12-27 | [fix: generate release notes without downloading Bun](https://github.com/pypa/pipenv/commit/a67d1105dc0c95ba6e257517f3ca642a61dded9e) | matteius |
| 2026-12-27 | [Merge pull request #7060 from pypa/fix/ci-vcs-retry-venv-race](https://github.com/pypa/pipenv/commit/453870b25be80458019f3d8a029ff66f38f68aab) | matteius |
| 2026-12-27 | [Merge pull request #7061 from pypa/fix/release-notes-fallback](https://github.com/pypa/pipenv/commit/b71c51cfca920145de8b80ed1d1e730452979bd1) | matteius |
| 2026-12-27 | [fix: fall back to GitHub release notes when Claude is unavailable](https://github.com/pypa/pipenv/commit/d268d3653584bbfe47298b0b8ba12f3b1693e01f) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
