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
| 💻 **Languages** | Python 84% · HTML 16% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `pip` `python` `packaging` `virtualenv` `pipfile` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2017-01-20 |
| 📦 **Latest release** | [v2026.19.0](https://github.com/pypa/pipenv/releases/tag/v2026.19.0) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 239.5 MB |
| 🌐 **Website** | https://pipenv.pypa.io |

## 📦 Recent releases

### [v2026.19.0](https://github.com/pypa/pipenv/releases/tag/v2026.19.0) — Release v2026.19.0
<sub>2026-12-28 · yesterday</sub>

> **🤖 AI-Generated Changelog**
> **What's New**
> **New Commands**
> - **`pipenv build`** – Build source and wheel distributions for your project, with a `--build` convenience flag and distribution metadata inspection helpers.
> - **`pipenv publish`** – Publish distributions to PyPI or a custom repository, with dry-run support, repository resolution, publisher enforcement, and Twine integration. Prompts are now shown correctly and blank destinations are rejected.
> - **`pipenv attest`** – Verify PyPI PEP 740 attestations for installed packages.
> …

### [v2026.18.0](https://github.com/pypa/pipenv/releases/tag/v2026.18.0) — Release v2026.18.0
<sub>2026-12-27 · 2d ago</sub>

> **🤖 AI-Generated Changelog**
> **Bug Fixes**
> - **Virtual environment management**
>   - Recreate a virtualenv in the same location and keep the destination path consistent across retries
>   - Abort virtualenv replacement if partial removal leaves it in a broken state; keep retrying when mounted on a volume
>   - Keep the existing virtualenv when `--python` names the Python already in use
> …

### [v2026.17.4](https://github.com/pypa/pipenv/releases/tag/v2026.17.4) — Release v2026.17.4
<sub>2026-12-26 · 3d ago</sub>

> **🤖 AI-Generated Changelog**
> **Performance**
> - Improved startup time by deferring loading of `urllib3`, `ssl`, and `http.client` modules until they are needed
> **Fixed**
> - Expanded variables in `WORKON_HOME` environment setting again
> - Excluded paths with query parameters from PyPI mirror URL matching
> …

### [v2026.17.3](https://github.com/pypa/pipenv/releases/tag/v2026.17.3) — Release v2026.17.3
<sub>2026-12-25 · 4d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Reject overlapping dev pins before writing pylock to prevent invalid lock file generation
> - Restore installable development lock for releases to ensure correct dependency resolution
> - Reject overlapping development dependency pins before writing the lockfile, preventing invalid lock states
> - Restore installable development lock for release workflows
> …

### [v2026.17.1](https://github.com/pypa/pipenv/releases/tag/v2026.17.1) — Release v2026.17.1
<sub>2026-12-25 · 4d ago</sub>

> **🤖 AI-Generated Changelog**
> **Fixed**
> - Reuse cached Simple API responses during `pylock` generation to avoid redundant network requests when the warm cache contains valid data
> ---
> 🔗 **Full Changelog**: https://github.com/pypa/pipenv/compare/v2026.17.0...v2026.17.1

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Merge pull request #7101 from Ibrahem-al/fix/script-sequence-path](https://github.com/pypa/pipenv/commit/24e9a4eaba962bbfa3474dd6b3c11d4e94d4f692) | matteius |
| 2026-12-29 | [Merge pull request #7096 from zimingwu18/feat/pylock-attestation-iden…](https://github.com/pypa/pipenv/commit/7baea9c3f6f636a2c4e013d6b52d3ad98c703570) | matteius |
| 2026-12-29 | [Merge pull request #7097 from ksuvar/fix-pipenv-extra-categories](https://github.com/pypa/pipenv/commit/d4ba30b90d7249682ac20a61eaae82935a6a9464) | matteius |
| 2026-12-29 | [fix(run): use each script step's PATH to find its command](https://github.com/pypa/pipenv/commit/11548f2b0cf1d8ed40906f0d76dab365df160a41) | Ibrahem-al |
| 2026-12-29 | [fix: require fully qualified HTTPS provenance URLs and validate redir…](https://github.com/pypa/pipenv/commit/35b4ead3874eed78b84eb8a578ec5b506ba663a0) | zimingwu18 |
| 2026-12-29 | [fix: do not turn --extras into categories for pyproject.toml projects](https://github.com/pypa/pipenv/commit/11cbaf8b15f246c3d689b733aa3b15e5948ddc07) | ksuvar |
| 2026-12-29 | [Merge pull request #7099 from ksuvar/fix/install-resolver](https://github.com/pypa/pipenv/commit/fba06d0350e4e881ee6a326b0aea7e5a2de1a25f) | matteius |
| 2026-12-29 | [news: name the fragment after the pull request](https://github.com/pypa/pipenv/commit/949b41823cbed531ec042aee9983ef418cb80bbd) | ksuvar |
| 2026-12-29 | [fix: keep the selected resolver when installing a package](https://github.com/pypa/pipenv/commit/83eaf7f04f07aeebdb46f62c11e176bdf368b774) | ksuvar |
| 2026-12-29 | [Merge pull request #7098 from jimmyallinai/fix/sdist-member-escape](https://github.com/pypa/pipenv/commit/f6440ff0a6330e5479a8e273c5cd95a01a77dafd) | matteius |

[See all commits ↗](https://github.com/pypa/pipenv/commits)

## ⬇️ Get it

```bash
git clone https://github.com/pypa/pipenv.git
```
