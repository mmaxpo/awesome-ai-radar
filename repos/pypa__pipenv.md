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
| 💻 **Languages** | Python 82% · HTML 18% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 236.9 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1) — Release v2026.13.1
<sub>2026-12-14 · today</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve disjoint platform pins when combining requirement categories, preventing platform-specific dependency constraints from being incorrectly merged or dropped
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.13.0...v2026.13.1

### [v2026.13.0](https://github.com/pypa/pipenv/releases/tag/v2026.13.0) — Release v2026.13.0
<sub>2026-12-14 · today</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Show bracketed section names in output for better visibility of Pipfile categories
> - Publish pytest and resolver coverage reports as CI artifacts
> **Changed**
> - Vendor updated pip (26.3.1), packaging, pipdeptree, and tomlkit
> …

### [v2026.12.6](https://github.com/pypa/pipenv/releases/tag/v2026.12.6) — Release v2026.12.6
<sub>2026-12-08 · 6d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Exit with a non-zero status code when `pipenv run` fails to execute a `[scripts]` entry, ensuring scripts and CI pipelines correctly detect execution failures
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.5...v2026.12.6

### [v2026.12.5](https://github.com/pypa/pipenv/releases/tag/v2026.12.5) — Release v2026.12.5
<sub>2026-12-07 · 7d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in subprocess output and error paths to prevent formatting corruption
> - Normalize package names in reverse dependency map during updates
> - Normalize Pipfile package names when detecting modified entries during upgrades
> - Match normalized Pipfile package names in requirements generation
> …

### [v2026.12.4](https://github.com/pypa/pipenv/releases/tag/v2026.12.4) — Release v2026.12.4
<sub>2026-12-03 · 11d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup characters in `PipenvCmdError` output to prevent formatting errors when error messages contain markup-like syntax
> - Preserve explicit Git revisions (e.g., `@ git+https://...@<revision>`) in requirements exports instead of stripping them
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.3...v2026.12.4

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-14 | [Release v2026.13.1](https://github.com/pypa/pipenv/commit/0159ec07489de2543be32cc71e1c2561374da9da) | matteius |
| 2026-12-14 | [Bumped version to 2026.13.1.](https://github.com/pypa/pipenv/commit/b39bb3d594f8b1c9273f33859eca7a0807a3893e) | matteius |
| 2026-12-14 | [Merge pull request #6887 from collapsingsea/fix/requirements-disjoint…](https://github.com/pypa/pipenv/commit/61e9bc8afd951723b08e76b5ec4dadcbc24d0b89) | matteius |
| 2026-12-14 | [fix(requirements): keep disjoint platform pins when combining categories](https://github.com/pypa/pipenv/commit/21b398f5a751bccad6b3b6e29ed54caf1e8a7513) | collapsingsea |
| 2026-12-14 | [Release v2026.13.0](https://github.com/pypa/pipenv/commit/5d80419fce29cff69882d249aeabacf9c164f0aa) | matteius |
| 2026-12-14 | [Bumped version to 2026.13.0.](https://github.com/pypa/pipenv/commit/bd0e8a3da619d74535b49e313d4e25661c56cc17) | matteius |
| 2026-12-14 | [Merge pull request #6885 from SMAbbasHussain/fix/gh6879-pylock-deploy…](https://github.com/pypa/pipenv/commit/37e990ecd27d966a9d407f9f5b93d460d57b089a) | matteius |
| 2026-12-14 | [Normalize Windows newlines in pylock deploy test](https://github.com/pypa/pipenv/commit/cdb69bad7977c512454d1efed17d86ac7e1caaae) | matteius |
| 2026-12-14 | [Compare plain text in pylock deploy diagnostics tests](https://github.com/pypa/pipenv/commit/72a2ece8ce4f5ce4f74c2761e7a57b5ad35020e0) | matteius |
| 2026-12-14 | [Merge pull request #6886 from mayoka0/fix/pylock-custom-sources](https://github.com/pypa/pipenv/commit/3d673231ac7b4b76361537c57cc48a54c0cadc53) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
