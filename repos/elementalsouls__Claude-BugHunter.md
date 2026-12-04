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
| ⭐ **Stars** | 34.7k |
| 🍴 **Forks** | 3.4k |
| 🐞 **Open issues + PRs** | [6](https://github.com/elementalsouls/Claude-BugHunter/issues) |
| 💻 **Languages** | Python 92% · PowerShell 4% · Shell 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code` `claude-skills` `ethical-hacking` `hackerone` `offensive-security` `pentesting` `red-team` `security-tools` `web-security` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-05-05 |
| 📦 **Latest release** | [v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1) — 2026-06-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 6.6 MB |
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
| 2026-12-04 | [docs(changelog): record the 14 PRs merged this triage batch](https://github.com/elementalsouls/Claude-BugHunter/commit/06b0a3d168feecc56e1041c6d3d2a9c44fdd642a) | elementalsouls |
| 2026-12-04 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/766265c393346214cf523fdccf14a29027325c37) | github-actions[bot] |
| 2026-12-04 | [fix(scope): reject non-HTTP/WS schemes and curl {}[] host globs in _h…](https://github.com/elementalsouls/Claude-BugHunter/commit/a6433e0d35eb7a055abff4076ed940dec23e8c4c) | mlubbad |
| 2026-12-03 | [fix(scripts): fail the leak guard on file read errors (#363)](https://github.com/elementalsouls/Claude-BugHunter/commit/669430057aa9c3c9715242bf611b8c9df4a05364) | LifeByTechAI |
| 2026-12-03 | [fix(engine): corroborate against the full response, not the redacted …](https://github.com/elementalsouls/Claude-BugHunter/commit/eed460f3cc94899490871922ae31b115415c5d6c) | magrathean-uk |
| 2026-12-03 | [fix(mcp/hackerone): encode '/' in program handle so it can't escape /…](https://github.com/elementalsouls/Claude-BugHunter/commit/d5f99a437f8b783ff67c29cb03b51e38f283b220) | Vin509 |
| 2026-12-03 | [fix(scope import): refuse truncated HackerOne scope exports (#359)](https://github.com/elementalsouls/Claude-BugHunter/commit/61ca9e756b1fb2dafe9bd81f4abf3747969f1dbc) | basanta-codexa |
| 2026-12-03 | [fix(mcp): wire --burp-url with --hackerone and drop stale V1 config (…](https://github.com/elementalsouls/Claude-BugHunter/commit/a71fe343149823cc5d7fa152c9addeca0e87b4d1) | SuDefRequests |
| 2026-12-03 | [fix(diff): preserve case-sensitive URL paths and queries in surface c…](https://github.com/elementalsouls/Claude-BugHunter/commit/7544b59e31b70fe9f2ab7fb0c0f9dcb10468bdce) | mschoi0411 |
| 2026-12-03 | [fix(ci): watch the architecture diagrams in doc-count-check path filters](https://github.com/elementalsouls/Claude-BugHunter/commit/5a32fa81c7e0823f6069abd6471cd0489a6c6ba8) | elementalsouls |

[See all commits ↗](https://github.com/elementalsouls/Claude-BugHunter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```
