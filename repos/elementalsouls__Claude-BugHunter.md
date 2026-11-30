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
| ⭐ **Stars** | 29.7k |
| 🍴 **Forks** | 3.0k |
| 🐞 **Open issues + PRs** | [19](https://github.com/elementalsouls/Claude-BugHunter/issues) |
| 💻 **Languages** | Python 91% · PowerShell 5% · Shell 4% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code` `claude-skills` `ethical-hacking` `hackerone` `offensive-security` `pentesting` `red-team` `security-tools` `web-security` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2026-05-05 |
| 📦 **Latest release** | [v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1) — 2026-06-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 5.3 MB |
| 🌐 **Website** | https://elementalsouls.github.io/Claude-BugHunter/ |

## 📦 Recent releases

### [v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1) — v2.1 — community skills · CI gate · security fixes
<sub>2026-06-05 · 5mo ago</sub>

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
| 2026-11-30 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/08e7a233aef636d778555076f339270dd8f86928) | github-actions[bot] |
| 2026-11-29 | [fix(skills): install GraphQL-Cop from source, not the quarantined PyP…](https://github.com/elementalsouls/Claude-BugHunter/commit/18670ab9dc9c171e2b198a2b7d3dadbc5e1d4af5) | elementalsouls |
| 2026-11-29 | [fix(osint): validate Host header on the dashboard to block DNS rebind…](https://github.com/elementalsouls/Claude-BugHunter/commit/396cf485af6d26986b349d891a9190e87f4147b2) | elementalsouls |
| 2026-11-29 | [fix(engine): neutralize shell metacharacters in curl probe URLs (GHSA…](https://github.com/elementalsouls/Claude-BugHunter/commit/e07ffefc9ff11a33cc7f9da3b434610aeb1cd0fa) | elementalsouls |
| 2026-11-29 | [chore: regenerate skill catalog after grounding cluster](https://github.com/elementalsouls/Claude-BugHunter/commit/a3c39aa960af74952f52e4e92e9247e1a9523f15) | elementalsouls |
| 2026-11-29 | [chore: regenerate bundled skill index after grounding cluster](https://github.com/elementalsouls/Claude-BugHunter/commit/c95e2f6c78c4f7d9a624a98a4c53b7963ece9f4f) | elementalsouls |
| 2026-11-29 | [docs(disclosed-reports): reconcile running counts once to 608 cited /…](https://github.com/elementalsouls/Claude-BugHunter/commit/35a9af507c7ffab7d67031403b3b1d784e0f15e5) | elementalsouls |
| 2026-11-29 | [fix(disclosed-reports): add an uncited grounding state for classes wi…](https://github.com/elementalsouls/Claude-BugHunter/commit/c8250b4cb63d8418166f00086582a72d2027f621) | elementalsouls |
| 2026-11-29 | [fix(disclosed-reports): ground 8 hunt-* web classes with cited disclo…](https://github.com/elementalsouls/Claude-BugHunter/commit/daa0664889a08d28bc7f96ff1e8ef3fd18b77235) | elementalsouls |
| 2026-11-29 | [fix(disclosed-reports): reconcile hunt-xss to a cited corpus of 29](https://github.com/elementalsouls/Claude-BugHunter/commit/c3437927d0b30831e349d0df99db7f3260e005a4) | elementalsouls |

[See all commits ↗](https://github.com/elementalsouls/Claude-BugHunter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```
