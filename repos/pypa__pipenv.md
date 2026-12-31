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
| 🐞 **Open issues + PRs** | [28](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 85% · HTML 15% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-31 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.20.3](https://github.com/pypa/pipenv/releases/tag/v2026.20.3) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 240.6 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.20.3](https://github.com/pypa/pipenv/releases/tag/v2026.20.3) — Release v2026.20.3
<sub>2026-12-30 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Fixed handling of archive order and exact names for sdist hard links; hard links without a corresponding file member are now rejected.
> - Fixed importing of named editable VCS requirements.
> - Fixed writing of dotted package keys (e.g. `package.extras`) as a single inline table in the Pipfile.
> ---
> …

### [v2026.20.2](https://github.com/pypa/pipenv/releases/tag/v2026.20.2) — Release v2026.20.2
<sub>2026-12-30 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> **Dependency Resolution & Locking**
> - Fixed an issue where distribution links that resolve in a cycle were not properly rejected
> - Fixed an issue where distribution links cycling through a subpath are now correctly rejected
> - Fixed repeated use of resolved directory links being incorrectly disallowed
> …

### [v2026.20.1](https://github.com/pypa/pipenv/releases/tag/v2026.20.1) — Release v2026.20.1
<sub>2026-12-30 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> **Installation & Uninstall**
> - Keep dependencies of pinned packages on uninstall
> - Add upgraded dev editables to dev-packages
> **Upgrade**
> …

### [v2026.20.0](https://github.com/pypa/pipenv/releases/tag/v2026.20.0) — Release v2026.20.0
<sub>2026-12-30 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Fixed duplicate member detection in distribution archives to correctly recognize tar directory entries during sdist checks.
> - Fixed `pipenv uninstall --skip-lock` to leave an incomplete lockfile unchanged rather than modifying it.
> - Fixed `pipenv run` to pass the expanded inline `PATH` to child processes, and to use each script step's own `PATH` when resolving its command.
> - Fixed the dependency graph (`pipenv graph`) to skip dependencies of ignored packages.
> …

### [v2026.19.0](https://github.com/pypa/pipenv/releases/tag/v2026.19.0) — Release v2026.19.0
<sub>2026-12-28 · 3d ago</sub>

> **🤖 AI-Generated Changelog**
> **What's New**
> **New Commands**
> - **`pipenv build`** – Build source and wheel distributions for your project, with a `--build` convenience flag and distribution metadata inspection helpers.
> - **`pipenv publish`** – Publish distributions to PyPI or a custom repository, with dry-run support, repository resolution, publisher enforcement, and Twine integration. Prompts are now shown correctly and blank destinations are rejected.
> - **`pipenv attest`** – Verify PyPI PEP 740 attestations for installed packages.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-31 | [Merge pull request #7198 from leninworld/test-activated-restores-state](https://github.com/pypa/pipenv/commit/bede693beca3b9fb31fb375690d3eb3a8b0eb22d) | matteius |
| 2026-12-31 | [Merge pull request #7199 from leninworld/test-sync-pin-checks](https://github.com/pypa/pipenv/commit/aa26f442291ac26ebd04750234d84697f1435de1) | matteius |
| 2026-12-31 | [test: check that Environment.activated restores interpreter state](https://github.com/pypa/pipenv/commit/87868c16a475e6ab49d875216f5a9c2b60274f1d) | leninworld |
| 2026-12-31 | [test: cover sync pin checks for string pins and direct references](https://github.com/pypa/pipenv/commit/3091c5a691a5fb5618c9d0f11ac615294fc70a12) | leninworld |
| 2026-12-31 | [Merge pull request #7186 from Roshan-w/fix/skip-empty-pip-phase](https://github.com/pypa/pipenv/commit/dff637b256cc0d51c14af0101516caab138b52b7) | matteius |
| 2026-12-31 | [fix: do not run pip on an empty requirements file](https://github.com/pypa/pipenv/commit/31ca885851e3036cbb3fcd345e410afee3e476a6) | Roshan-w |
| 2026-12-31 | [Merge pull request #7185 from pypa/fix/twine-wrapped-reports](https://github.com/pypa/pipenv/commit/6fb499d2b8fb04774824735222f235e1472ba4c0) | matteius |
| 2026-12-31 | [fix: recognize wrapped Twine filenames in publish reports](https://github.com/pypa/pipenv/commit/bc3f32631105bf9ad77486836c1b04414f0a4894) | matteius |
| 2026-12-31 | [Merge pull request #7160 from Mort1d/fix/upgrade-dev-locked-default-pins](https://github.com/pypa/pipenv/commit/30450660fc3bf9c6f0e7e840799961144b863d6a) | matteius |
| 2026-12-31 | [fix: keep transitive pins under inactive direct requirements](https://github.com/pypa/pipenv/commit/0e59aa013a9e8de1c7b8726589d83f15508cf4fc) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
