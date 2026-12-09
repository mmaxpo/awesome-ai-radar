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
| ⭐ **Stars** | 37.0k |
| 🍴 **Forks** | 3.5k |
| 🐞 **Open issues + PRs** | [24](https://github.com/elementalsouls/Claude-BugHunter/issues) |
| 💻 **Languages** | Python 92% · PowerShell 4% · Shell 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code` `claude-skills` `ethical-hacking` `hackerone` `offensive-security` `pentesting` `red-team` `security-tools` `web-security` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-05-05 |
| 📦 **Latest release** | [v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1) — 2026-06-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 6.9 MB |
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
| 2026-12-09 | [fix(install): keep skill backups outside the skill loading path](https://github.com/elementalsouls/Claude-BugHunter/commit/899b79fa554a694d8e8f311ed0d3b0ec83490a1e) | elementalsouls |
| 2026-12-09 | [fix(engine): replay curl-form GET findings and read hosts_contacted a…](https://github.com/elementalsouls/Claude-BugHunter/commit/858e495aa7e4d7cfbf164da1a9d41a3f1901b0a8) | elementalsouls |
| 2026-12-09 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/fa2f1415c0180c42acd8f1a80672280932851ac6) | github-actions[bot] |
| 2026-12-08 | [docs(skills): align report counts in descriptions with cited reports](https://github.com/elementalsouls/Claude-BugHunter/commit/5d1c9f319cc0a669ebc2066561b1a08aade72cba) | elementalsouls |
| 2026-12-08 | [fix(mcp): harden harness MCP config writing in setup_harness_mcp.py](https://github.com/elementalsouls/Claude-BugHunter/commit/63090c0abb0bc515a119834a6d2ac1b10b10cb62) | elementalsouls |
| 2026-12-08 | [fix: reject malformed scope entries and stop option injection in run_h1](https://github.com/elementalsouls/Claude-BugHunter/commit/c978ee6e35f3036ca5effe8ae1d9c78c566aa653) | elementalsouls |
| 2026-12-08 | [fix(cbh): parse qualified remediation headings; sort live-hosts.json](https://github.com/elementalsouls/Claude-BugHunter/commit/32c266e38a48976d66dc4c9f678a58ee0e893147) | elementalsouls |
| 2026-12-08 | [fix(scope): parse common markdown forms on out-of-scope bullets](https://github.com/elementalsouls/Claude-BugHunter/commit/f7b93b2a5211bd134ccf93e23af9539dd8efc1b7) | elementalsouls |
| 2026-12-08 | [fix(engine): ledger negatives only for hunted items; keep error-page …](https://github.com/elementalsouls/Claude-BugHunter/commit/e65438d641dd0fdb77bec263dae6e5199f4b73db) | elementalsouls |
| 2026-12-08 | [fix(metrics): record real stacks and count resumed runs once](https://github.com/elementalsouls/Claude-BugHunter/commit/77ccf972267babd4bea3f62a53bb58d2b81f343a) | elementalsouls |

[See all commits ↗](https://github.com/elementalsouls/Claude-BugHunter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```
