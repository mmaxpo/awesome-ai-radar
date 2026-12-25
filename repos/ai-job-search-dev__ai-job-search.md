# ai-job-search-dev/ai-job-search

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/ai-job-search-dev/ai-job-search)

> The job search that runs on your machine. AI job application framework built on Claude Code: evaluate postings, tailor CVs, write cover letters, prep interviews. Fork it and own it.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🛠 Apps & other |
| **Project** | — |
| **Why it's worth a look** | Local AI job-search framework on Claude Code: evaluate postings, tailor CVs, cover letters, interview prep |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 77.1k |
| 🍴 **Forks** | 24.2k |
| 🐞 **Open issues + PRs** | [16](https://github.com/ai-job-search-dev/ai-job-search/issues) |
| 💻 **Languages** | Python 99% · TeX 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `ai-agents` `career` `claude-code` `cover-letter` `cv` `interview-preparation` `job-application` `job-hunting` `job-search` `latex` `resume` |
| 🕒 **Last activity** | 2026-12-25 (today) |
| 📅 **Created** | 2026-03-18 |
| 📦 **Latest release** | [v2.4.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.4.0) — 2026-12-21 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 6.6 MB |

## 📦 Recent releases

### [v2.4.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.4.0)
<sub>2026-12-21 · 4d ago</sub>

> **What's Changed**
> * fix(scrape): key a hit with no company field as an unnamed employer instead of crashing the batch by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/943
> * docs(setup): say Python is for the tools, not only salary lookup by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/964
> * docs(setup): point the public-fork warning at the setup interview's section number by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/942
> * docs(setup): lead with a private copy, and fork only to contribute by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/963
> * docs(setup): link releases with an absolute URL by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/965
> …

### [v2.3.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.3.0)
<sub>2026-12-14 · 11d ago</sub>

> **What's Changed**
> * fix(cv-template): keep CV bullets as text in the PDF text layer by @anatolykoptev in https://github.com/ai-job-search-dev/ai-job-search/pull/875
> * feat(rank): flag roles at a company already in the tracker by @houzaifkhan in https://github.com/ai-job-search-dev/ai-job-search/pull/926
> * chore(license): credit ai-job-search contributors in the copyright line by @MadsLorentzen in https://github.com/ai-job-search-dev/ai-job-search/pull/939
> * fix(cv): stop \cventry overflowing the right margin by 1em by @tariklruiz in https://github.com/ai-job-search-dev/ai-job-search/pull/933
> **New Contributors**
> …

### [v2.2.1](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.2.1)
<sub>2026-12-07 · 18d ago</sub>

> **What's Changed**
> * fix(security-guards): refuse a fork-local negation that re-includes a required personal-data rule under another spelling by @MadsLorentzen in https://github.com/ai-job-search-dev/ai-job-search/pull/910
> * fix(posting-guard): widen you-are-AI pattern to real-world canary and injection variants by @mlubbad in https://github.com/ai-job-search-dev/ai-job-search/pull/909
> * fix(upskill): run the posting gate on a fetched posting before reading it by @ayobamiseun in https://github.com/ai-job-search-dev/ai-job-search/pull/786
> * fix(scrape): ignore orphaned portal directories without cli/src in contract test (fixes #889) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/898
> * fix(templates): print the LinkedIn and GitHub URLs as text so ATS parsers keep them by @davicalvarenga in https://github.com/ai-job-search-dev/ai-job-search/pull/862
> …

### [v2.2.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.2.0)
<sub>2026-11-30 · 25d ago</sub>

> **What's Changed**
> * feat(html-report): render the dashboard from a script instead of hand-written HTML by @loxator in https://github.com/ai-job-search-dev/ai-job-search/pull/796
> * feat(apply): flag posting phrases copied into the CV and cover letter by @TheMattHub in https://github.com/ai-job-search-dev/ai-job-search/pull/807
> * fix(tools): confine fetch_page and posting_guard file arguments to the temp directory by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/886
> * fix(robots-check): check every hop's host before connecting and bound robots.txt size by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/887
> * fix(guards): refuse a tracked settings.local.json and read .gitignore like git by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/888
> …

### [v2.1.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.1.0)
<sub>2026-11-23 · 1mo ago</sub>

> **What's Changed**
> * ci: add a stable CLI checks result job for required checks by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/856
> * ci: check PR titles against Conventional Commits with commitizen by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/863
> * fix(posting-guard): refuse empty input and exit 1 (fixes #798) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/815
> * fix(posting-guard): detect CSS invisibility tricks in inline styles (#785) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/834
> * feat(setup): recommend a minimal TeX install instead of texlive-full by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/873
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-24 | [fix(posting-guard): catch zero-area clip and clip-path shapes (#785) …](https://github.com/ai-job-search-dev/ai-job-search/commit/3049ea6059fc3c38ec34eb3ea88e25643deffb11) | Tanmay9223 |
| 2026-12-24 | [fix(posting-guard): hide text in its background's colour (part of #78…](https://github.com/ai-job-search-dev/ai-job-search/commit/be729516645fa83ad4f642dc170872789ccc5d4c) | rajultandi |
| 2026-12-24 | [fix(posting-guard): hide content-visibility:hidden, filter:opacity(0)…](https://github.com/ai-job-search-dev/ai-job-search/commit/64facc92b78e540e4dc522cad3baadb41354cb26) | rajultandi |
| 2026-12-23 | [docs(apply): record the posting's language without assuming Danish or…](https://github.com/ai-job-search-dev/ai-job-search/commit/4ca04e795782d4a100326bf2fc0d74156353304b) | MadsLorentzen |
| 2026-12-22 | [build: lock Python dependencies with pyproject.toml and uv.lock (#988)](https://github.com/ai-job-search-dev/ai-job-search/commit/71c9b983e764193a9d494c739325c929eae90629) | jakob1379 |
| 2026-12-22 | [ci: set job timeouts and make two shell checks pipefail-safe (#987)](https://github.com/ai-job-search-dev/ai-job-search/commit/8cda66452a4361113030382d4630661952f407e1) | jakob1379 |
| 2026-12-22 | [fix(rank): carry prior_outcome into the apply output Step 5 reports f…](https://github.com/ai-job-search-dev/ai-job-search/commit/74093a1b1c531493f152f8860a33ed685448f473) | houzaifkhan |
| 2026-12-21 | [ci(latex-smoke): move smoke tests into a Dockerfile (#968)](https://github.com/ai-job-search-dev/ai-job-search/commit/345600c408f22496b67f4f771fdddd55264fa800) | lucacome |
| 2026-12-21 | [fix(posting-guard): treat a closed dialog as hidden content (#880)](https://github.com/ai-job-search-dev/ai-job-search/commit/79b841ccc8536904698ab07df3bc8fe370bb02ec) | ayobamiseun |
| 2026-12-20 | [feat: add /story and a Stories discussion form so hired users can sha…](https://github.com/ai-job-search-dev/ai-job-search/commit/54c0e22350adba0f9a3638ebcc398650903d7258) | MadsLorentzen |

[See all commits ↗](https://github.com/ai-job-search-dev/ai-job-search/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ai-job-search-dev/ai-job-search.git
```
