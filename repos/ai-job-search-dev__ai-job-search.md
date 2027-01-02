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
| ⭐ **Stars** | 77.6k |
| 🍴 **Forks** | 24.3k |
| 🐞 **Open issues + PRs** | [13](https://github.com/ai-job-search-dev/ai-job-search/issues) |
| 💻 **Languages** | Python 99% · TeX 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `ai-agents` `career` `claude-code` `cover-letter` `cv` `interview-preparation` `job-application` `job-hunting` `job-search` `latex` `resume` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-03-18 |
| 📦 **Latest release** | [v2.4.1](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.4.1) — 2026-12-28 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 6.8 MB |

## 📦 Recent releases

### [v2.4.1](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.4.1)
<sub>2026-12-28 · 5d ago</sub>

> **What's Changed**
> * fix(posting-guard): treat a closed dialog as hidden content by @ayobamiseun in https://github.com/ai-job-search-dev/ai-job-search/pull/880
> * ci(latex-smoke): move smoke tests into a Dockerfile by @lucacome in https://github.com/ai-job-search-dev/ai-job-search/pull/968
> * fix(rank): carry prior_outcome into the apply output Step 5 reports from by @houzaifkhan in https://github.com/ai-job-search-dev/ai-job-search/pull/980
> * ci: set job timeouts and make two shell checks pipefail-safe by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/987
> * build: lock Python dependencies with pyproject.toml and uv.lock by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/988
> …

### [v2.4.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.4.0)
<sub>2026-12-21 · 12d ago</sub>

> **What's Changed**
> * fix(scrape): key a hit with no company field as an unnamed employer instead of crashing the batch by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/943
> * docs(setup): say Python is for the tools, not only salary lookup by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/964
> * docs(setup): point the public-fork warning at the setup interview's section number by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/942
> * docs(setup): lead with a private copy, and fork only to contribute by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/963
> * docs(setup): link releases with an absolute URL by @Sujay1709 in https://github.com/ai-job-search-dev/ai-job-search/pull/965
> …

### [v2.3.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.3.0)
<sub>2026-12-14 · 19d ago</sub>

> **What's Changed**
> * fix(cv-template): keep CV bullets as text in the PDF text layer by @anatolykoptev in https://github.com/ai-job-search-dev/ai-job-search/pull/875
> * feat(rank): flag roles at a company already in the tracker by @houzaifkhan in https://github.com/ai-job-search-dev/ai-job-search/pull/926
> * chore(license): credit ai-job-search contributors in the copyright line by @MadsLorentzen in https://github.com/ai-job-search-dev/ai-job-search/pull/939
> * fix(cv): stop \cventry overflowing the right margin by 1em by @tariklruiz in https://github.com/ai-job-search-dev/ai-job-search/pull/933
> **New Contributors**
> …

### [v2.2.1](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.2.1)
<sub>2026-12-07 · 26d ago</sub>

> **What's Changed**
> * fix(security-guards): refuse a fork-local negation that re-includes a required personal-data rule under another spelling by @MadsLorentzen in https://github.com/ai-job-search-dev/ai-job-search/pull/910
> * fix(posting-guard): widen you-are-AI pattern to real-world canary and injection variants by @mlubbad in https://github.com/ai-job-search-dev/ai-job-search/pull/909
> * fix(upskill): run the posting gate on a fetched posting before reading it by @ayobamiseun in https://github.com/ai-job-search-dev/ai-job-search/pull/786
> * fix(scrape): ignore orphaned portal directories without cli/src in contract test (fixes #889) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/898
> * fix(templates): print the LinkedIn and GitHub URLs as text so ATS parsers keep them by @davicalvarenga in https://github.com/ai-job-search-dev/ai-job-search/pull/862
> …

### [v2.2.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.2.0)
<sub>2026-11-30 · 1mo ago</sub>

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
| 2027-01-02 | [docs(agents): say what the read-only subagents' Bash grant really cov…](https://github.com/ai-job-search-dev/ai-job-search/commit/eceeef8428435d1457b6b038ed157dda7fe5d964) | ayobamiseun |
| 2027-01-02 | [fix(fetch-page): save a body as UTF-8 when only the HTTP header names…](https://github.com/ai-job-search-dev/ai-job-search/commit/351529243ec325a20c5f72b657d56a4928fc8e92) | ayobamiseun |
| 2027-01-01 | [feat(apply): offer an email draft for postings that ask to apply by e…](https://github.com/ai-job-search-dev/ai-job-search/commit/1b3ac0ba80fc47ea15475d338228c3fc6d4c666c) | SudoArcadian |
| 2027-01-01 | [fix(scrape): stop dropping non-Latin postings when the URL has the em…](https://github.com/ai-job-search-dev/ai-job-search/commit/a9fcea3a81cdd552754e2448846e43343208e7c4) | iskhakovzak |
| 2027-01-01 | [fix(salary): read the whole sheet when the workbook stores a wrong us…](https://github.com/ai-job-search-dev/ai-job-search/commit/430028fc581cd7a417d49ae394c8bac3be1639ce) | mansur-akhmadi |
| 2026-12-31 | [fix(posting-guard): read tags the way a browser does (#1011)](https://github.com/ai-job-search-dev/ai-job-search/commit/51fd2300f0624f74175253841d83831b75ab53aa) | MadsLorentzen |
| 2026-12-29 | [fix(gmail-sync): keep other companies' mail for the next full sync (#…](https://github.com/ai-job-search-dev/ai-job-search/commit/6af107c30b3b57598b7fd68990655924734b337f) | estebanbacl |
| 2026-12-29 | [fix(rank): skip past-deadline new/unreachable candidates and retire t…](https://github.com/ai-job-search-dev/ai-job-search/commit/97b945b74b198542d7434bf1fde84f2f3d0bb861) | houzaifkhan |
| 2026-12-29 | [fix(security-guards): reject portal lockfiles that download from else…](https://github.com/ai-job-search-dev/ai-job-search/commit/8b57843e310233f63e561856d3827dfdab1f81b3) | jakob1379 |
| 2026-12-29 | [docs(security): name the write limit of rank_state and job_key (#1015)](https://github.com/ai-job-search-dev/ai-job-search/commit/1ca2f0d8b2138186df93c9cbc0298316164e44d8) | jakob1379 |

[See all commits ↗](https://github.com/ai-job-search-dev/ai-job-search/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ai-job-search-dev/ai-job-search.git
```
