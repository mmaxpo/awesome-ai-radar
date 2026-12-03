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
| ⭐ **Stars** | 33.4k |
| 🍴 **Forks** | 3.3k |
| 🐞 **Open issues + PRs** | [29](https://github.com/elementalsouls/Claude-BugHunter/issues) |
| 💻 **Languages** | Python 91% · PowerShell 5% · Shell 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code` `claude-skills` `ethical-hacking` `hackerone` `offensive-security` `pentesting` `red-team` `security-tools` `web-security` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-05-05 |
| 📦 **Latest release** | [v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1) — 2026-06-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 7.6 MB |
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
| 2026-12-03 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/325f9027737c4bffe98e31ab791424fb4b0e47ac) | github-actions[bot] |
| 2026-12-02 | [fix(assets): re-render banner-v2 PNG/JPEG at true 1920x800 (full bann…](https://github.com/elementalsouls/Claude-BugHunter/commit/d7fd6ce39697d6b7f1c2aa777eb3d732e3908be4) | elementalsouls |
| 2026-12-02 | [assets: add PNG + JPEG renders of banner-v2, drop orphaned banner.png](https://github.com/elementalsouls/Claude-BugHunter/commit/9fe0cb8964200088444562b40e57e8b020387df4) | elementalsouls |
| 2026-12-02 | [fix(ci): assert OpenCode V2 mcp.servers.burp path in install-smoke](https://github.com/elementalsouls/Claude-BugHunter/commit/99424593d1f480057c504aefc6af5eb1b8ac3c51) | elementalsouls |
| 2026-12-02 | [fix(docs): fix broken USAGE and INSTALL links on the architecture page](https://github.com/elementalsouls/Claude-BugHunter/commit/129f1b16dd53937bf73bf475529f22bfff02bac1) | elementalsouls |
| 2026-12-02 | [fix(docs): align Credits license summary with README and link both li…](https://github.com/elementalsouls/Claude-BugHunter/commit/e6bcf39d268bc2098cc8a40a96bad569d08a734c) | elementalsouls |
| 2026-12-02 | [docs(contributing): document the automated test suite](https://github.com/elementalsouls/Claude-BugHunter/commit/bd86d92324ae3607387611f51a09eccf19420db7) | elementalsouls |
| 2026-12-02 | [docs(evidence-hygiene): add Burp Suite project & export sanitization …](https://github.com/elementalsouls/Claude-BugHunter/commit/d283bd2c044b1dab660fe3a1b3f36a5daca3d58e) | elementalsouls |
| 2026-12-02 | [fix(docs): make Quickstart tabs keyboard accessible](https://github.com/elementalsouls/Claude-BugHunter/commit/49dd03ae19ea0bc4fe0e6b457f41f7fdc4db78c7) | elementalsouls |
| 2026-12-02 | [docs: fix slash command count, stale skill count and hunt-race refs](https://github.com/elementalsouls/Claude-BugHunter/commit/7aae2efe066ebf706ee7d0625ef20b3fe4b409a5) | elementalsouls |

[See all commits ↗](https://github.com/elementalsouls/Claude-BugHunter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```
