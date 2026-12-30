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
| 🐞 **Open issues + PRs** | [6](https://github.com/pypa/pipenv/issues) |
| 💻 **Languages** | Python 85% · HTML 15% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.20.3](https://github.com/pypa/pipenv/releases/tag/v2026.20.3) — 2026-12-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 240.7 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.20.3](https://github.com/pypa/pipenv/releases/tag/v2026.20.3) — Release v2026.20.3
<sub>2026-12-30 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Fixed handling of archive order and exact names for sdist hard links; hard links without a corresponding file member are now rejected.
> - Fixed importing of named editable VCS requirements.
> - Fixed writing of dotted package keys (e.g. `package.extras`) as a single inline table in the Pipfile.
> ---
> …

### [v2026.20.2](https://github.com/pypa/pipenv/releases/tag/v2026.20.2) — Release v2026.20.2
<sub>2026-12-30 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> **Dependency Resolution & Locking**
> - Fixed an issue where distribution links that resolve in a cycle were not properly rejected
> - Fixed an issue where distribution links cycling through a subpath are now correctly rejected
> - Fixed repeated use of resolved directory links being incorrectly disallowed
> …

### [v2026.20.1](https://github.com/pypa/pipenv/releases/tag/v2026.20.1) — Release v2026.20.1
<sub>2026-12-30 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> **Installation & Uninstall**
> - Keep dependencies of pinned packages on uninstall
> - Add upgraded dev editables to dev-packages
> **Upgrade**
> …

### [v2026.20.0](https://github.com/pypa/pipenv/releases/tag/v2026.20.0) — Release v2026.20.0
<sub>2026-12-30 · today</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - Fixed duplicate member detection in distribution archives to correctly recognize tar directory entries during sdist checks.
> - Fixed `pipenv uninstall --skip-lock` to leave an incomplete lockfile unchanged rather than modifying it.
> - Fixed `pipenv run` to pass the expanded inline `PATH` to child processes, and to use each script step's own `PATH` when resolving its command.
> - Fixed the dependency graph (`pipenv graph`) to skip dependencies of ignored packages.
> …

### [v2026.19.0](https://github.com/pypa/pipenv/releases/tag/v2026.19.0) — Release v2026.19.0
<sub>2026-12-28 · 2d ago</sub>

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
| 2026-12-30 | [Merge pull request #7155 from leninworld/fix/script-signal-status](https://github.com/pypa/pipenv/commit/6b82950a28ff002e8599703ebb079fe2503c3315) | matteius |
| 2026-12-30 | [Merge pull request #7158 from pypa/fix/python-316-prerelease](https://github.com/pypa/pipenv/commit/307c40b335bb29ee0cb87674c1007a0ca2bb068b) | matteius |
| 2026-12-30 | [fix: preserve Python prereleases when locking and creating projects](https://github.com/pypa/pipenv/commit/1403c946cb4fbe3ce7ffc7133aeb514d70da4ca5) | matteius |
| 2026-12-30 | [fix: report signals as 128 plus their number in script lists](https://github.com/pypa/pipenv/commit/d94b28c51b8eb265eeb975954d56e67f36d4b7e7) | leninworld |
| 2026-12-30 | [Merge pull request #7153 from pypa/ci/python-316-alpha](https://github.com/pypa/pipenv/commit/b08036f82cb56150786e3bfc26ba4b16492ddd88) | matteius |
| 2026-12-30 | [chore: link the Python 3.16 CI release note to #7153](https://github.com/pypa/pipenv/commit/3e226d332d1a45df02a5d1fef8ed5e50f60867aa) | matteius |
| 2026-12-30 | [chore: test Python 3.16 prereleases on Linux, macOS and Windows](https://github.com/pypa/pipenv/commit/473c39c0cbe8496825ab5f4248edc0dda650a8e5) | matteius |
| 2026-12-30 | [Merge pull request #7151 from pypa/fix/default-transitive-index](https://github.com/pypa/pipenv/commit/fde96dca1968eddeaeff4c714ecabcb5c8c59087) | matteius |
| 2026-12-30 | [chore: link the index fix release note to #7151](https://github.com/pypa/pipenv/commit/497791679b72b9314a3a57796ef0d2a14fe141bd) | matteius |
| 2026-12-30 | [fix: restrict pure-Python resolution to the selected index](https://github.com/pypa/pipenv/commit/65e4cd579a8ddf07caae0efb8833b4605e376d80) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
