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
| ⭐ **Stars** | 37.3k |
| 🍴 **Forks** | 3.5k |
| 🐞 **Open issues + PRs** | [18](https://github.com/elementalsouls/Claude-BugHunter/issues) |
| 💻 **Languages** | Python 93% · PowerShell 4% · Shell 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code` `claude-skills` `ethical-hacking` `hackerone` `offensive-security` `pentesting` `red-team` `security-tools` `web-security` |
| 🕒 **Last activity** | 2026-12-10 (today) |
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
| 2026-12-10 | [fix(skill-map): match tech skills against versioned fingerprints](https://github.com/elementalsouls/Claude-BugHunter/commit/d4a12c91b4b9dc0026747212e355a226a00500db) | elementalsouls |
| 2026-12-10 | [fix(memory): key dead-class negatives on tech names, not versions](https://github.com/elementalsouls/Claude-BugHunter/commit/17ef0e8bc48cd66874ae50de0b8484d0eeeee35d) | elementalsouls |
| 2026-12-10 | [fix(engine): count only real hunt attempts in --use-metrics](https://github.com/elementalsouls/Claude-BugHunter/commit/18c083512a2d5a5eccb57b082c8433a3c967edfa) | elementalsouls |
| 2026-12-10 | [fix(osint): a host that answered is live even when its redirects loop…](https://github.com/elementalsouls/Claude-BugHunter/commit/15494a5fe4ce85641576ca1fa0da36f10fc7fb94) | elementalsouls |
| 2026-12-10 | [fix(cli): rank hosts by their own subdomain labels, and honour --repo…](https://github.com/elementalsouls/Claude-BugHunter/commit/0d1c1455e209e97063821798f709034122cdaa4b) | elementalsouls |
| 2026-12-10 | [fix(recon): judge endpoint liveness, OpenAPI base path, auth-sweep an…](https://github.com/elementalsouls/Claude-BugHunter/commit/63708c6b4a65f062598dfd8130d5bc360f8d4a35) | elementalsouls |
| 2026-12-10 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/03817b086199730664268aa71e640e5ae78760b1) | github-actions[bot] |
| 2026-12-09 | [fix(install): keep skill backups outside the skill loading path](https://github.com/elementalsouls/Claude-BugHunter/commit/899b79fa554a694d8e8f311ed0d3b0ec83490a1e) | elementalsouls |
| 2026-12-09 | [fix(engine): replay curl-form GET findings and read hosts_contacted a…](https://github.com/elementalsouls/Claude-BugHunter/commit/858e495aa7e4d7cfbf164da1a9d41a3f1901b0a8) | elementalsouls |
| 2026-12-09 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/fa2f1415c0180c42acd8f1a80672280932851ac6) | github-actions[bot] |

[See all commits ↗](https://github.com/elementalsouls/Claude-BugHunter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```
