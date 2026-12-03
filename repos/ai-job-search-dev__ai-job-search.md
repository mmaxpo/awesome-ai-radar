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
| ⭐ **Stars** | 74.4k |
| 🍴 **Forks** | 23.7k |
| 🐞 **Open issues + PRs** | [19](https://github.com/ai-job-search-dev/ai-job-search/issues) |
| 💻 **Languages** | Python 99% · TeX 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai` `ai-agents` `career` `claude-code` `cover-letter` `cv` `interview-preparation` `job-application` `job-hunting` `job-search` `latex` `resume` |
| 🕒 **Last activity** | 2026-12-02 (today) |
| 📅 **Created** | 2026-03-18 |
| 📦 **Latest release** | [v2.2.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.2.0) — 2026-11-30 |
| 🌿 **Default branch** | `master` |
| 💾 **Size** | 5.9 MB |

## 📦 Recent releases

### [v2.2.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.2.0)
<sub>2026-11-30 · 2d ago</sub>

> **What's Changed**
> * feat(html-report): render the dashboard from a script instead of hand-written HTML by @loxator in https://github.com/ai-job-search-dev/ai-job-search/pull/796
> * feat(apply): flag posting phrases copied into the CV and cover letter by @TheMattHub in https://github.com/ai-job-search-dev/ai-job-search/pull/807
> * fix(tools): confine fetch_page and posting_guard file arguments to the temp directory by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/886
> * fix(robots-check): check every hop's host before connecting and bound robots.txt size by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/887
> * fix(guards): refuse a tracked settings.local.json and read .gitignore like git by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/888
> …

### [v2.1.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.1.0)
<sub>2026-11-23 · 9d ago</sub>

> **What's Changed**
> * ci: add a stable CLI checks result job for required checks by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/856
> * ci: check PR titles against Conventional Commits with commitizen by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/863
> * fix(posting-guard): refuse empty input and exit 1 (fixes #798) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/815
> * fix(posting-guard): detect CSS invisibility tricks in inline styles (#785) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/834
> * feat(setup): recommend a minimal TeX install instead of texlive-full by @jakob1379 in https://github.com/ai-job-search-dev/ai-job-search/pull/873
> …

### [v2.0.0](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v2.0.0)
<sub>2026-11-16 · 16d ago</sub>

> **What's Changed**
> * fix(scrape): send one plain term per CLI call and make portals state their query syntax (#536) by @ai-tvang in https://github.com/ai-job-search-dev/ai-job-search/pull/653
> * fix(rank): report a non-object seen_jobs.json entry instead of a traceback by @rudycelekli in https://github.com/ai-job-search-dev/ai-job-search/pull/636
> * fix(salary): split combined name-and-city workbook columns by @mvanhorn in https://github.com/ai-job-search-dev/ai-job-search/pull/660
> * fix(fetch-page): decode standard zlib-wrapped HTTP deflate by @rudycelekli in https://github.com/ai-job-search-dev/ai-job-search/pull/711
> * fix(add-portal): keep generated tests offline in CI by @rudycelekli in https://github.com/ai-job-search-dev/ai-job-search/pull/714
> …

### [v1.7.5](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v1.7.5)
<sub>2026-11-09 · 23d ago</sub>

> **What's Changed**
> * fix(job-key): fold Latin letters without an NFKD decomposition and add --audit --migrate by @ai-tvang in https://github.com/ai-job-search-dev/ai-job-search/pull/637
> * fix(notion-sync): re-key a row matched by URL when its Key has drifted by @ai-tvang in https://github.com/ai-job-search-dev/ai-job-search/pull/761
> * fix(install): find bun at standard install locations when PATH misses it (fixes #707) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/762
> * fix(fetch-page): pass --compressed only when curl supports it (fixes #705) by @ahmed-husssain in https://github.com/ai-job-search-dev/ai-job-search/pull/759
> * fix(scrape): force UTF-8 output in scrape_state.py by @harshajv7981 in https://github.com/ai-job-search-dev/ai-job-search/pull/744
> …

### [v1.7.4](https://github.com/ai-job-search-dev/ai-job-search/releases/tag/v1.7.4)
<sub>2026-11-02 · 1mo ago</sub>

> **What's Changed**
> * fix(freehire-search): reject detail URLs on other hosts instead of asking the API for their last segment (#622) by @ayobamiseun in https://github.com/ai-job-search-dev/ai-job-search/pull/623
> * fix(freehire-search): reject --description-format on detail instead of ignoring it by @rudycelekli in https://github.com/ai-job-search-dev/ai-job-search/pull/648
> * freehire-search: honor Retry-After on 429/503 by @strelov1 in https://github.com/ai-job-search-dev/ai-job-search/pull/632
> * freehire-search: us is a country, not a region by @strelov1 in https://github.com/ai-job-search-dev/ai-job-search/pull/630
> * fix(freehire-search): say what --region is, and warn when it matches a thin bucket by @GOPNIK64 in https://github.com/ai-job-search-dev/ai-job-search/pull/651
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [fix(posting-guard): flag disregard-guidance, you-are-now-a-bot and di…](https://github.com/ai-job-search-dev/ai-job-search/commit/3257efd1f80355f88fadd71a3572e1ea106962d5) | MadsLorentzen |
| 2026-12-02 | [fix(posting-guard): tell /upskill and /notion-sync what to do when th…](https://github.com/ai-job-search-dev/ai-job-search/commit/b412fc0696629b5aeea802309c76e31dd082a2bc) | MadsLorentzen |
| 2026-12-02 | [ci: gate heavy jobs behind lint and security guards, cancel supersede…](https://github.com/ai-job-search-dev/ai-job-search/commit/ab8ca81580e0a9440d56cffe2cf045864128be80) | jakob1379 |
| 2026-12-02 | [fix(templates): print the LinkedIn and GitHub URLs as text so ATS par…](https://github.com/ai-job-search-dev/ai-job-search/commit/0f1319dd9d6d0ef00f37f424fd1734a23b8d7701) | davicalvarenga |
| 2026-12-01 | [fix(scrape): find installed portals by SKILL.md in the contract test,…](https://github.com/ai-job-search-dev/ai-job-search/commit/98dbac6ef71d7c7353cd854695d2b393c4179a3e) | ahmed-husssain |
| 2026-12-01 | [fix(upskill): run the posting gate on a fetched posting before readin…](https://github.com/ai-job-search-dev/ai-job-search/commit/223a2d4531a394ac089d3d61f0e48d4cbde5baac) | ayobamiseun |
| 2026-12-01 | [fix(posting-guard): widen you-are-AI pattern to real-world canary and…](https://github.com/ai-job-search-dev/ai-job-search/commit/cb2257e7c0860963703e286174b212f93ae325c5) | mlubbad |
| 2026-11-30 | [fix(security-guards): refuse a fork-local negation that re-includes a…](https://github.com/ai-job-search-dev/ai-job-search/commit/f9aabf5d6c4228f686fd6cf8dd095556a206e13c) | MadsLorentzen |
| 2026-11-30 | [fix(security-guards): read the fork negation file through a BOM and r…](https://github.com/ai-job-search-dev/ai-job-search/commit/44635cf1bfa67d2631fd3502288bb39be0c6e82a) | ayobamiseun |
| 2026-11-29 | [fix(rank): carry employment_type from seen_jobs.json into the candida…](https://github.com/ai-job-search-dev/ai-job-search/commit/937bbf926e5f0f2e9f805dc45445f6be275336f4) | ayobamiseun |

[See all commits ↗](https://github.com/ai-job-search-dev/ai-job-search/commits)

## ⬇️ Get it

```bash
git clone https://github.com/ai-job-search-dev/ai-job-search.git
```
