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
| ⭐ **Stars** | 77.3k |
| 🍴 **Forks** | 24.2k |
| 🐞 **Open issues + PRs** | [15](https://github.com/ai-job-search-dev/ai-job-search/issues) |
| 💻 **Languages** | Python 99% · TeX 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `ai-agents` `career` `claude-code` `cover-letter` `cv` `interview-preparation` `job-application` `job-hunting` `job-search` `latex` `resume` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-03-18 |
| 📦 **Latest release** | [v2.4.1](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.4.1) — 2026-12-28 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 6.9 MB |

## 📦 Recent releases

### [v2.4.1](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.4.1)
<sub>2026-12-28 · today</sub>

> **What's Changed**
> * fix(posting-guard): treat a closed dialog as hidden content by @ayobamiseun in https://github.com/ai-job-search-dev/ai-job-search/pull/880
> * ci(latex-smoke): move smoke tests into a Dockerfile by @lucacome in https://github.com/ai-job-search-dev/ai-job-search/pull/968
> * fix(rank): carry prior_outcome into the apply output Step 5 reports from by @houzaifkhan in https://github.com/ai-job-search-dev/ai-job-search/pull/980
> * ci: set job timeouts and make two shell checks pipefail-safe by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/987
> * build: lock Python dependencies with pyproject.toml and uv.lock by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/988
> …

### [v2.4.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.4.0)
<sub>2026-12-21 · 7d ago</sub>

> **What's Changed**
> * fix(scrape): key a hit with no company field as an unnamed employer instead of crashing the batch by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/943
> * docs(setup): say Python is for the tools, not only salary lookup by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/964
> * docs(setup): point the public-fork warning at the setup interview's section number by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/942
> * docs(setup): lead with a private copy, and fork only to contribute by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/963
> * docs(setup): link releases with an absolute URL by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/965
> …

### [v2.3.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.3.0)
<sub>2026-12-14 · 14d ago</sub>

> **What's Changed**
> * fix(cv-template): keep CV bullets as text in the PDF text layer by @anatolykoptev in https://github.com/ai-job-search-dev/ai-job-search/pull/875
> * feat(rank): flag roles at a company already in the tracker by @houzaifkhan in https://github.com/ai-job-search-dev/ai-job-search/pull/926
> * chore(license): credit ai-job-search contributors in the copyright line by @MadsLorentzen in https://github.com/ai-job-search-dev/ai-job-search/pull/939
> * fix(cv): stop \cventry overflowing the right margin by 1em by @tariklruiz in https://github.com/ai-job-search-dev/ai-job-search/pull/933
> **New Contributors**
> …

### [v2.2.1](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.2.1)
<sub>2026-12-07 · 21d ago</sub>

> **What's Changed**
> * fix(security-guards): refuse a fork-local negation that re-includes a required personal-data rule under another spelling by @MadsLorentzen in https://github.com/ai-job-search-dev/ai-job-search/pull/910
> * fix(posting-guard): widen you-are-AI pattern to real-world canary and injection variants by @mlubbad in https://github.com/ai-job-search-dev/ai-job-search/pull/909
> * fix(upskill): run the posting gate on a fetched posting before reading it by @ayobamiseun in https://github.com/ai-job-search-dev/ai-job-search/pull/786
> * fix(scrape): ignore orphaned portal directories without cli/src in contract test (fixes #889) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/898
> * fix(templates): print the LinkedIn and GitHub URLs as text so ATS parsers keep them by @davicalvarenga in https://github.com/ai-job-search-dev/ai-job-search/pull/862
> …

### [v2.2.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.2.0)
<sub>2026-11-30 · 28d ago</sub>

> **What's Changed**
> * feat(html-report): render the dashboard from a script instead of hand-written HTML by @loxator in https://github.com/ai-job-search-dev/ai-job-search/pull/796
> * feat(apply): flag posting phrases copied into the CV and cover letter by @TheMattHub in https://github.com/ai-job-search-dev/ai-job-search/pull/807
> * fix(tools): confine fetch_page and posting_guard file arguments to the temp directory by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/886
> * fix(robots-check): check every hop's host before connecting and bound robots.txt size by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/887
> * fix(guards): refuse a tracked settings.local.json and read .gitignore like git by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/888
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [fix(html-report): align over-time chart y-axis ticks with integer cou…](https://github.com/ai-job-search-dev/ai-job-search/commit/1f9f4ec3d86d32b031a31720131b2a6552b2b668) | houzaifkhan |
| 2026-12-28 | [fix(posting-guard): close <p> through inline tags in button scope (#7…](https://github.com/ai-job-search-dev/ai-job-search/commit/2d31b9fc76692d6c4fcb139bab5dc32b94fcf348) | Tanmay9223 |
| 2026-12-28 | [fix(posting-guard): parse start-tag attributes like HTML5 (#785) (#995)](https://github.com/ai-job-search-dev/ai-job-search/commit/f8a803d851ec0f9cfccb8cd907341b8da6afd6e5) | Tanmay9223 |
| 2026-12-28 | [fix(posting-guard): remove control characters before the instruction …](https://github.com/ai-job-search-dev/ai-job-search/commit/bfc39830051a092c5e54a8f24efa7c21ab380834) | jakob1379 |
| 2026-12-28 | [test(posting-guard): make the time limits catch the old code (#1008)](https://github.com/ai-job-search-dev/ai-job-search/commit/8f83499a5deb93f6984e5b0f2c13e74a4abeb264) | jakob1379 |
| 2026-12-28 | [fix(posting-guard): keep pages with unclosed or unmatched tags fast (…](https://github.com/ai-job-search-dev/ai-job-search/commit/c50c7b7adbbbc85935a5535a0a50dc93c83c438e) | jakob1379 |
| 2026-12-28 | [docs(posting-guard): describe the plain findings format (#1009)](https://github.com/ai-job-search-dev/ai-job-search/commit/b3441ca9987802935bf62ca43cb6d692be908fa3) | jakob1379 |
| 2026-12-27 | [fix(posting-guard): keep long pages fast and the text marker unambigu…](https://github.com/ai-job-search-dev/ai-job-search/commit/a964396aa4517b7b0047ea37f68f3e3fc6b26796) | MadsLorentzen |
| 2026-12-25 | [fix(posting-guard): hide text with a zero-alpha colour (part of #785)…](https://github.com/ai-job-search-dev/ai-job-search/commit/af68201ba99f9f03270fa3778e11530cc55540d1) | rajultandi |
| 2026-12-24 | [fix(posting-guard): catch zero-area clip and clip-path shapes (#785) …](https://github.com/ai-job-search-dev/ai-job-search/commit/3049ea6059fc3c38ec34eb3ea88e25643deffb11) | Tanmay9223 |

[See all commits ↗](https://github.com/ai-job-search-dev/ai-job-search/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ai-job-search-dev/ai-job-search.git
```
