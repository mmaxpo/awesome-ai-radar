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
| 💻 **Languages** | Python 85% · HTML 15% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2027.0.3](https://github.com/pypa/pipenv/releases/tag/v2027.0.3) — 2027-01-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 241.8 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2027.0.3](https://github.com/pypa/pipenv/releases/tag/v2027.0.3) — Release v2027.0.3
<sub>2027-01-01 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Fixed an issue where bare directory dependencies were incorrectly resolved as non-local during `lock` and `sync` operations, ensuring they are properly treated as local dependencies.
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2027.0.2...v2027.0.3

### [v2027.0.2](https://github.com/pypa/pipenv/releases/tag/v2027.0.2) — Release v2027.0.2
<sub>2027-01-01 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Fixed lock file writes to correctly follow symlinks instead of replacing them.
> - Fixed staged lock files from conflicting with their backups when they resolve to the same destination.
> - Restored the `Pipfile` to its original state when `pipenv install -r` fails partway through.
> - Fixed digest verification to check `sha384` and `sha512` hashes in archive URLs, in addition to `sha256`.
> …

### [v2027.0.1](https://github.com/pypa/pipenv/releases/tag/v2027.0.1) — Release v2027.0.1
<sub>2027-01-01 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Fixed `pipenv check` to accept Python version specifiers ending in `"+"`.
> - Fixed `pipenv check` to read the required Python version from `pyproject.toml`.
> - Fixed VCS URL handling to preserve `/@` in repository paths.
> - Fixed VCS URL parsing to read the git ref from the URL path rather than the query string.
> …

### [v2027.0.0](https://github.com/pypa/pipenv/releases/tag/v2027.0.0) — Release v2027.0.0
<sub>2026-12-31 · today</sub>

> **🤖 AI-Generated Changelog**
> **What's New**
> **New Commands & Features**
> - **`pipenv new`** – Scaffold a new project from authoring templates (library with setuptools/hatchling, or application).
> - **`pipenv version`** – Manage the project version from the command line.
> - **`pipenv init --package`** – Initialise a project with a named package.
> …

### [v2026.20.3](https://github.com/pypa/pipenv/releases/tag/v2026.20.3) — Release v2026.20.3
<sub>2026-12-30 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Fixed handling of archive order and exact names for sdist hard links; hard links without a corresponding file member are now rejected.
> - Fixed importing of named editable VCS requirements.
> - Fixed writing of dotted package keys (e.g. `package.extras`) as a single inline table in the Pipfile.
> ---
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [Merge pull request #7239 from GivenFLY/fix/pyproject-install-index](https://github.com/pypa/pipenv/commit/fd610bd5424ad37e6b985209a11bee59dbec0481) | matteius |
| 2027-01-01 | [fix: let --index switch back to the default index](https://github.com/pypa/pipenv/commit/ce7b2ef9345f43fa34f29b9e7f4a0c86e7daea3c) | GivenFLY |
| 2027-01-01 | [fix: refuse --index for optional dependencies in upgrade](https://github.com/pypa/pipenv/commit/6aa23d9976ad14d24a4f19260db87479030ff669) | GivenFLY |
| 2027-01-01 | [Merge pull request #7240 from GivenFLY/fix/extras-lock-markers](https://github.com/pypa/pipenv/commit/cec8330d8ea290c911a2a5c4ba6900ea3645a703) | matteius |
| 2027-01-01 | [fix: find the markers of a candidate without a name](https://github.com/pypa/pipenv/commit/287606c2601cf4b3bc1444057be17d6104798c0e) | GivenFLY |
| 2027-01-01 | [fix: lock one marker for a package and its extras](https://github.com/pypa/pipenv/commit/adf2d1fac68586ec119bec2493b3b740ba33e26d) | GivenFLY |
| 2027-01-01 | [fix: keep --index when installing into pyproject.toml](https://github.com/pypa/pipenv/commit/1e719fe887307f261197e8e35bf7029572e46b42) | GivenFLY |
| 2027-01-01 | [Release v2027.0.3](https://github.com/pypa/pipenv/commit/7347be32abf1cd873af4d85ee821f899861534e6) | matteius |
| 2027-01-01 | [Bumped version to 2027.0.3.](https://github.com/pypa/pipenv/commit/40e0dfa67f4ffe4b4c1953cb9296b2f96a5c9597) | matteius |
| 2027-01-01 | [fix: keep bare directory dependencies local during lock and sync](https://github.com/pypa/pipenv/commit/7659e0d82769217c1fb4980a49b75368655bca01) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
