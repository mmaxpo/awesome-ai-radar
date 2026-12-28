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
| 💻 **Languages** | Python 84% · HTML 16% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.19.0](https://github.com/pypa/pipenv/releases/tag/v2026.19.0) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 239.4 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.19.0](https://github.com/pypa/pipenv/releases/tag/v2026.19.0) — Release v2026.19.0
<sub>2026-12-28 · today</sub>

> **🤖 AI-Generated Changelog**
> **What's New**
> **New Commands**
> - **`pipenv build`** – Build source and wheel distributions for your project, with a `--build` convenience flag and distribution metadata inspection helpers.
> - **`pipenv publish`** – Publish distributions to PyPI or a custom repository, with dry-run support, repository resolution, publisher enforcement, and Twine integration. Prompts are now shown correctly and blank destinations are rejected.
> - **`pipenv attest`** – Verify PyPI PEP 740 attestations for installed packages.
> …

### [v2026.18.0](https://github.com/pypa/pipenv/releases/tag/v2026.18.0) — Release v2026.18.0
<sub>2026-12-27 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - **Virtual environment management**
>   - Recreate a virtualenv in the same location and keep the destination path consistent across retries
>   - Abort virtualenv replacement if partial removal leaves it in a broken state; keep retrying when mounted on a volume
>   - Keep the existing virtualenv when `--python` names the Python already in use
> …

### [v2026.17.4](https://github.com/pypa/pipenv/releases/tag/v2026.17.4) — Release v2026.17.4
<sub>2026-12-26 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Performance**
> - Improved startup time by deferring loading of `urllib3`, `ssl`, and `http.client` modules until they are needed
> **Fixed**
> - Expanded variables in `WORKON_HOME` environment setting again
> - Excluded paths with query parameters from PyPI mirror URL matching
> …

### [v2026.17.3](https://github.com/pypa/pipenv/releases/tag/v2026.17.3) — Release v2026.17.3
<sub>2026-12-25 · 3d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Reject overlapping dev pins before writing pylock to prevent invalid lock file generation
> - Restore installable development lock for releases to ensure correct dependency resolution
> - Reject overlapping development dependency pins before writing the lockfile, preventing invalid lock states
> - Restore installable development lock for release workflows
> …

### [v2026.17.1](https://github.com/pypa/pipenv/releases/tag/v2026.17.1) — Release v2026.17.1
<sub>2026-12-25 · 3d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Reuse cached Simple API responses during `pylock` generation to avoid redundant network requests when the warm cache contains valid data
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.17.0...v2026.17.1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [Release v2026.19.0](https://github.com/pypa/pipenv/commit/a42928b23e8edaa7c45122162ca3bb06467e8572) | matteius |
| 2026-12-28 | [Bumped version to 2026.19.0.](https://github.com/pypa/pipenv/commit/af4480885709f885444010256b441551ce982ea2) | matteius |
| 2026-12-28 | [Merge pull request #7094 from zimingwu18/fix/pylock-exclude-unrequest…](https://github.com/pypa/pipenv/commit/9122f8c1b87920a30703d56a10111ab9c33f387b) | matteius |
| 2026-12-28 | [fix: align _check_pylock_environment with default extra selection](https://github.com/pypa/pipenv/commit/97c3edbecffa1557358a9d494c68ec12f4167654) | zimingwu18 |
| 2026-12-28 | [fix: exclude unrequested extras from pylock default selection](https://github.com/pypa/pipenv/commit/1cc4908351d4379e7ca20fd41a1f3f8d5ee803dc) | zimingwu18 |
| 2026-12-28 | [Merge pull request #7036 from matteius/supply-chain-attest](https://github.com/pypa/pipenv/commit/0f12ffb081f21fc713fa11c88b31dc1348ceb230) | matteius |
| 2026-12-28 | [Merge pull request #7093 from jimmyallinai/fix/sbom-windows-path-base…](https://github.com/pypa/pipenv/commit/fcff611df96dc0a386c835cdda9f1b8f1c79b5d3) | matteius |
| 2026-12-28 | [Merge pull request #7091 from pypa/fix/reject-extra-wheel-dist-info](https://github.com/pypa/pipenv/commit/ad2b5a13b32398c0fe488be4dd97bd55cb19a20a) | matteius |
| 2026-12-28 | [fix: keep Windows path sources in SBOMs to their basename](https://github.com/pypa/pipenv/commit/e7e7058f38fba779a453fecba1562ef97e487436) | jimmyallinai |
| 2026-12-28 | [fix: reject wheels with multiple dist-info directories](https://github.com/pypa/pipenv/commit/06f18e9c7e305049465466330aef778dee6f14b7) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
