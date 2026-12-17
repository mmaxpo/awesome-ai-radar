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
| ⭐ **Stars** | 76.4k |
| 🍴 **Forks** | 24.1k |
| 🐞 **Open issues + PRs** | [11](https://github.com/ai-job-search-dev/ai-job-search/issues) |
| 💻 **Languages** | Python 99% · TeX 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `ai-agents` `career` `claude-code` `cover-letter` `cv` `interview-preparation` `job-application` `job-hunting` `job-search` `latex` `resume` |
| 🕒 **Last activity** | 2026-12-16 (yesterday) |
| 📅 **Created** | 2026-03-18 |
| 📦 **Latest release** | [v2.3.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.3.0) — 2026-12-14 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 6.1 MB |

## 📦 Recent releases

### [v2.3.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.3.0)
<sub>2026-12-14 · 3d ago</sub>

> **What's Changed**
> * fix(cv-template): keep CV bullets as text in the PDF text layer by @anatolykoptev in https://github.com/ai-job-search-dev/ai-job-search/pull/875
> * feat(rank): flag roles at a company already in the tracker by @houzaifkhan in https://github.com/ai-job-search-dev/ai-job-search/pull/926
> * chore(license): credit ai-job-search contributors in the copyright line by @MadsLorentzen in https://github.com/ai-job-search-dev/ai-job-search/pull/939
> * fix(cv): stop \cventry overflowing the right margin by 1em by @tariklruiz in https://github.com/ai-job-search-dev/ai-job-search/pull/933
> **New Contributors**
> …

### [v2.2.1](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.2.1)
<sub>2026-12-07 · 10d ago</sub>

> **What's Changed**
> * fix(security-guards): refuse a fork-local negation that re-includes a required personal-data rule under another spelling by @MadsLorentzen in https://github.com/ai-job-search-dev/ai-job-search/pull/910
> * fix(posting-guard): widen you-are-AI pattern to real-world canary and injection variants by @mlubbad in https://github.com/ai-job-search-dev/ai-job-search/pull/909
> * fix(upskill): run the posting gate on a fetched posting before reading it by @ayobamiseun in https://github.com/ai-job-search-dev/ai-job-search/pull/786
> * fix(scrape): ignore orphaned portal directories without cli/src in contract test (fixes #889) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/898
> * fix(templates): print the LinkedIn and GitHub URLs as text so ATS parsers keep them by @davicalvarenga in https://github.com/ai-job-search-dev/ai-job-search/pull/862
> …

### [v2.2.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.2.0)
<sub>2026-11-30 · 17d ago</sub>

> **What's Changed**
> * feat(html-report): render the dashboard from a script instead of hand-written HTML by @loxator in https://github.com/ai-job-search-dev/ai-job-search/pull/796
> * feat(apply): flag posting phrases copied into the CV and cover letter by @TheMattHub in https://github.com/ai-job-search-dev/ai-job-search/pull/807
> * fix(tools): confine fetch_page and posting_guard file arguments to the temp directory by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/886
> * fix(robots-check): check every hop's host before connecting and bound robots.txt size by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/887
> * fix(guards): refuse a tracked settings.local.json and read .gitignore like git by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/888
> …

### [v2.1.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.1.0)
<sub>2026-11-23 · 24d ago</sub>

> **What's Changed**
> * ci: add a stable CLI checks result job for required checks by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/856
> * ci: check PR titles against Conventional Commits with commitizen by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/863
> * fix(posting-guard): refuse empty input and exit 1 (fixes #798) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/815
> * fix(posting-guard): detect CSS invisibility tricks in inline styles (#785) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/834
> * feat(setup): recommend a minimal TeX install instead of texlive-full by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/873
> …

### [v2.0.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.0.0)
<sub>2026-11-16 · 1mo ago</sub>

> **What's Changed**
> * fix(scrape): send one plain term per CLI call and make portals state their query syntax (#536) by @ai-tvang in https://github.com/ai-job-search-dev/ai-job-search/pull/653
> * fix(rank): report a non-object seen_jobs.json entry instead of a traceback by @rudycelekli in https://github.com/ai-job-search-dev/ai-job-search/pull/636
> * fix(salary): split combined name-and-city workbook columns by @mvanhorn in https://github.com/ai-job-search-dev/ai-job-search/pull/660
> * fix(fetch-page): decode standard zlib-wrapped HTTP deflate by @rudycelekli in https://github.com/ai-job-search-dev/ai-job-search/pull/711
> * fix(add-portal): keep generated tests offline in CI by @rudycelekli in https://github.com/ai-job-search-dev/ai-job-search/pull/714
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [docs(cv): make the section rules match the 2-page budget (#955)](https://github.com/ai-job-search-dev/ai-job-search/commit/babd3443e7f6b109d621108dfda1016cc595c089) | Sujay1709 |
| 2026-12-16 | [docs(cover-letter): use Dear Hiring Manager when the reader is unknow…](https://github.com/ai-job-search-dev/ai-job-search/commit/f7999ee780bfd970ddf65798b01f940d81f38538) | Sujay1709 |
| 2026-12-16 | [docs(setup): link releases with an absolute URL (#965)](https://github.com/ai-job-search-dev/ai-job-search/commit/cf8283b499f11dd6013dc52e8316b38404ff8c9f) | Sujay1709 |
| 2026-12-16 | [docs(setup): lead with a private copy, and fork only to contribute (#…](https://github.com/ai-job-search-dev/ai-job-search/commit/81be65d84ca65c1bf3037410f46b961e521e8b14) | Sujay1709 |
| 2026-12-16 | [docs(setup): point the public-fork warning at the setup interview's s…](https://github.com/ai-job-search-dev/ai-job-search/commit/550b983a6f558b01a4a14fa63fee0bb7eb7b6abb) | Sujay1709 |
| 2026-12-16 | [docs(setup): say Python is for the tools, not only salary lookup (#964)](https://github.com/ai-job-search-dev/ai-job-search/commit/48df1fc2543d8a378ff27713735668cc32d769ed) | Sujay1709 |
| 2026-12-16 | [fix(scrape): key a hit with no company field as an unnamed employer i…](https://github.com/ai-job-search-dev/ai-job-search/commit/39ae5905190ee425aefbaaf32e741ff3090ab3ae) | Sujay1709 |
| 2026-12-13 | [fix(cv): stop \cventry overflowing the right margin by 1em (#933)](https://github.com/ai-job-search-dev/ai-job-search/commit/dcab18872bcddce5147ccfa95cdc9b14be95b051) | tariklruiz |
| 2026-12-12 | [chore(license): credit ai-job-search contributors in the copyright li…](https://github.com/ai-job-search-dev/ai-job-search/commit/fbd3cf548eb2348f30af8e50d994a8a339720237) | MadsLorentzen |
| 2026-12-07 | [feat(rank): flag roles at a company already in the tracker (#926)](https://github.com/ai-job-search-dev/ai-job-search/commit/143aa6c00e5bf0faa8838619449953fb4e468af6) | houzaifkhan |

[See all commits ↗](https://github.com/ai-job-search-dev/ai-job-search/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ai-job-search-dev/ai-job-search.git
```
