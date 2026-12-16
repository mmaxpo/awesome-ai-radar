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
| 💻 **Languages** | Python 82% · HTML 18% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1) — 2026-12-14 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 237.0 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.13.1](https://github.com/pypa/pipenv/releases/tag/v2026.13.1) — Release v2026.13.1
<sub>2026-12-14 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Preserve disjoint platform pins when combining requirement categories, preventing platform-specific dependency constraints from being incorrectly merged or dropped
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.13.0...v2026.13.1

### [v2026.13.0](https://github.com/pypa/pipenv/releases/tag/v2026.13.0) — Release v2026.13.0
<sub>2026-12-14 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **Added**
> - Show bracketed section names in output for better visibility of Pipfile categories
> - Publish pytest and resolver coverage reports as CI artifacts
> **Changed**
> - Vendor updated pip (26.3.1), packaging, pipdeptree, and tomlkit
> …

### [v2026.12.6](https://github.com/pypa/pipenv/releases/tag/v2026.12.6) — Release v2026.12.6
<sub>2026-12-08 · 7d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Exit with a non-zero status code when `pipenv run` fails to execute a `[scripts]` entry, ensuring scripts and CI pipelines correctly detect execution failures
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.5...v2026.12.6

### [v2026.12.5](https://github.com/pypa/pipenv/releases/tag/v2026.12.5) — Release v2026.12.5
<sub>2026-12-07 · 8d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup in subprocess output and error paths to prevent formatting corruption
> - Normalize package names in reverse dependency map during updates
> - Normalize Pipfile package names when detecting modified entries during upgrades
> - Match normalized Pipfile package names in requirements generation
> …

### [v2026.12.4](https://github.com/pypa/pipenv/releases/tag/v2026.12.4) — Release v2026.12.4
<sub>2026-12-03 · 12d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Escape Rich markup characters in `PipenvCmdError` output to prevent formatting errors when error messages contain markup-like syntax
> - Preserve explicit Git revisions (e.g., `@ git+https://...@<revision>`) in requirements exports instead of stripping them
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.12.3...v2026.12.4

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-15 | [Merge pull request #6872 from matteius/2027-pure-python-resolver-default](https://github.com/pypa/pipenv/commit/77b3d6beaeab5d094974c37aec7977668dd773c3) | matteius |
| 2026-12-15 | [Merge pull request #6890 from pypa/agents-md](https://github.com/pypa/pipenv/commit/1673b643c69a897e598e73388abd03af163561bc) | matteius |
| 2026-12-15 | [Merge pull request #6893 from Lushiyao5/perf/bound-requirements-search](https://github.com/pypa/pipenv/commit/828f8737529944b2fbba12596008d3da44020109) | matteius |
| 2026-12-15 | [docs(resolver): document the pure-python backend's direct reference s…](https://github.com/pypa/pipenv/commit/c60298f1eea4703fae372a42926bc557b9beef47) | matteius |
| 2026-12-15 | [chore(resolver): simplify path forwarding](https://github.com/pypa/pipenv/commit/9e7edb890f896e69bf99266b8c95c53a57c732e0) | matteius |
| 2026-12-15 | [chore(resolver): drop a redundant no-op call](https://github.com/pypa/pipenv/commit/357a07633cfae1f0c880e04d24dd92642186bf84) | matteius |
| 2026-12-15 | [fix(resolver): parenthesize or-markers when AND-joining them](https://github.com/pypa/pipenv/commit/56991cf3b9073144c194460f1882026517b99bb4) | matteius |
| 2026-12-15 | [feat(resolver): keep skipped direct references in the lock](https://github.com/pypa/pipenv/commit/ab8240f22f947b120edab8c925fb319a616bfe3a) | matteius |
| 2026-12-15 | [feat(resolver): resolve direct references and fix marker parity](https://github.com/pypa/pipenv/commit/fa1b44b9986d5574da70695ea5553d2cde8af8de) | matteius |
| 2026-12-15 | [Use PR number for discovery news fragment](https://github.com/pypa/pipenv/commit/c53001f42545252f22c641ed0f740b80b1083133) | Lushiyao5 |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
