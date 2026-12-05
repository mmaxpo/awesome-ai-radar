# elementalsouls/Claude-BugHunter

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/elementalsouls/Claude-BugHunter)

> A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🛡 Security & OSINT |
| **Project** | — |
| **Why it's worth a look** | Claude Code skill bundle for bug hunting and red teaming |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 35.5k |
| 🍴 **Forks** | 3.5k |
| 🐞 **Open issues + PRs** | [3](https://github.com/elementalsouls/Claude-BugHunter/issues) |
| 💻 **Languages** | Python 92% · PowerShell 4% · Shell 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code` `claude-skills` `ethical-hacking` `hackerone` `offensive-security` `pentesting` `red-team` `security-tools` `web-security` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-05-05 |
| 📦 **Latest release** | [v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1) — 2026-06-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 6.7 MB |
| 🌐 **Website** | https://elementalsouls.github.io/Claude-BugHunter/ |

## 📦 Recent releases

### [v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1) — v2.1 — community skills · CI gate · security fixes
<sub>2026-06-05 · 6mo ago</sub>

> Second major bundle release. **51 → 71 skills**, a CI quality/safety gate, a docs site, and security fixes to the toolkit's own code.
> **✨ Added**
> - **20 new `hunt-*` skills** (community v3 expansion — thanks @muhsiindeniiz): `hunt-lfi`, `hunt-nosqli`, `hunt-deserialization`, `hunt-cors`, `hunt-host-header`, `hunt-open-redirect`, `hunt-brute-force`, `hunt-session`, `hunt-ldap`, `hunt-nextjs`, `hunt-nodejs`, `hunt-dom`, `hunt-websocket`, `hunt-grpc`, `hunt-laravel`, `hunt-springboot`, `hunt-k8s`, `hunt-cicd`, `hunt-source-leak`, `hunt-tls-network`. (28 → 48 hunt modules.)
> - **CI skill-linter** — validates every `SKILL.md` and blocks leaked secrets + client/engagement identifiers (SHA-256 denylist; plaintext names never enter the repo).
> - **Docs site** — GitHub Pages under `docs/` with a searchable, auto-generated [skill catalog](https://github.com/elementalsouls/Claude-BugHunter/blob/main/docs/skills.md).
> - **Community infrastructure** — issue/PR templates, `CODEOWNERS`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`, `FUNDING.yml`.
> …

### [v2.0](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.0) — v2.0 — report-curation + 5 missing surfaces + chains + engagements
<sub>2026-05-25 · 6mo ago</sub>

> Workstream A — Report-curation backfill across 11 hunt-* skills.
>   hunt-graphql 3 -> 12 | hunt-race-condition 3 -> 12 | hunt-xxe 4 -> 10
>   hunt-cache-poison 4 -> 10 | hunt-auth-bypass 4 -> 12 | hunt-business-logic 7 -> 12
>   hunt-sqli 8 -> 12 | hunt-ssrf 9 -> 15 | hunt-csrf 10 -> 15
>   hunt-oauth 10 -> 19 | hunt-subdomain 11 -> 15.
>   Citations are primary-source URLs (HackerOne reports, GitHub Security
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [docs(changelog): record the in-house triage batch under Unreleased](https://github.com/elementalsouls/Claude-BugHunter/commit/de18e3640a613d9241cc590ae5afca0a9d646e91) | elementalsouls |
| 2026-12-05 | [chore: regenerate skill index and catalog after report_count correction](https://github.com/elementalsouls/Claude-BugHunter/commit/52bf488090de5a832eb9c64184c956bf40807fd9) | elementalsouls |
| 2026-12-05 | [docs/lint: fix stale counts and dead links; check home.html fallbacks…](https://github.com/elementalsouls/Claude-BugHunter/commit/064392e9ae1b5bd4bc3ec970892b1f794f8fe83a) | elementalsouls |
| 2026-12-05 | [fix(osint): make the dashboard's documented LAN mode work](https://github.com/elementalsouls/Claude-BugHunter/commit/9c72e0d9e787dbe45cbf6034b3309ccff6335c0d) | elementalsouls |
| 2026-12-05 | [fix(engine): keep verdict past stray bracket; list removed surface; s…](https://github.com/elementalsouls/Claude-BugHunter/commit/453ea1b24180c9985328662dfaa6119662590e76) | elementalsouls |
| 2026-12-05 | [fix(recon): run curl probes with -g/-- ; keep katana crawl in engagem…](https://github.com/elementalsouls/Claude-BugHunter/commit/0c4387d1e34a3ae909263bc8af8d319a8f794329) | elementalsouls |
| 2026-12-05 | [fix(memory): parse vuln class from last key field; sanitize host as r…](https://github.com/elementalsouls/Claude-BugHunter/commit/807227e26cac06bf32949f9944e890c4beb51f6a) | elementalsouls |
| 2026-12-05 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/a147fd0ee990e135f50b0ccd164a5234ea2a79fa) | github-actions[bot] |
| 2026-12-04 | [fix(triage-validation): make the two-account and unauth-PoC bars hard…](https://github.com/elementalsouls/Claude-BugHunter/commit/841096dfd1a3f470ff35f51648a74cc75f140f9a) | elementalsouls |
| 2026-12-04 | [docs(changelog): record the 14 PRs merged this triage batch](https://github.com/elementalsouls/Claude-BugHunter/commit/06b0a3d168feecc56e1041c6d3d2a9c44fdd642a) | elementalsouls |

[See all commits ↗](https://github.com/elementalsouls/Claude-BugHunter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```
