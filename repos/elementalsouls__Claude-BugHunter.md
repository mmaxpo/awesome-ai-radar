# elementalsouls/Claude-BugHunter

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/elementalsouls/Claude-BugHunter)

> A Claude Code skill bundle for bug hunting and external red-team work - 88 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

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
| ⭐ **Stars** | 41.2k |
| 🍴 **Forks** | 3.6k |
| 🐞 **Open issues + PRs** | [43](https://github.com/elementalsouls/Claude-BugHunter/issues) |
| 💻 **Languages** | Python 93% · PowerShell 4% · Shell 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code` `claude-skills` `ethical-hacking` `hackerone` `offensive-security` `pentesting` `red-team` `security-tools` `web-security` |
| 🕒 **Last activity** | 2026-12-28 (today) |
| 📅 **Created** | 2026-05-05 |
| 📦 **Latest release** | [v2.1.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1.1) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 8.2 MB |
| 🌐 **Website** | https://elementalsouls.github.io/Claude-BugHunter/ |

## 📦 Recent releases

### [v2.1.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1.1) — v2.1.1 — security + feature release
<sub>2026-12-15 · 12d ago</sub>

> Security + feature release. Ships the four GitHub Security Advisories fixed on `main` after the v2.1.0 tag (which lagged 118 commits):
> - **GHSA-4wf7-g5hc-fwv5**, **GHSA-vf2h-gj32-wqpj** — dashboard DNS-rebinding (Host-header validation)
> - **GHSA-pmmw-qpcm-xcgj** — curl-probe shell-metacharacter neutralization
> - **GHSA-7r2g-4cwq-g66g** — GraphQL-Cop install-from-source (supply-chain)
> Plus the scope-gate fail-open hardening cluster, the `grill-me` intake skill, `exploit-research`, blind-XSS OOB callback persistence, 2026 core-infra CVE coverage, and everything else since v2.1.0. Full detail in [CHANGELOG.md](https://github.com/elementalsouls/Claude-BugHunter/blob/main/CHANGELOG.md).
> Closes the stale-tag advisory gap (#442).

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
<sub>2026-05-25 · 7mo ago</sub>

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
| 2026-12-28 | [feat(memory): finding death-condition — TTL + re-verify for carried f…](https://github.com/elementalsouls/Claude-BugHunter/commit/7d9dee9660c4427ffa3c9bf9fe3f19b5b051e11b) | elementalsouls |
| 2026-12-28 | [fix: Tier-1 correctness batch — routing, skill desc, triage gate, memory](https://github.com/elementalsouls/Claude-BugHunter/commit/d18d464dc5c90df1b288f33468e04f07f326dafa) | elementalsouls |
| 2026-12-28 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/1c58d981e247b141e3e8f72efcf57f046cc34bd9) | github-actions[bot] |
| 2026-12-27 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/7d56ca5f3705778be9751685df0989f521fdacde) | github-actions[bot] |
| 2026-12-26 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/b33858bbaccb43c0ce6bbfe05230be3f0ba8b808) | github-actions[bot] |
| 2026-12-25 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/09c9e52071ce32380b81dbacc534b80b51c50fec) | github-actions[bot] |
| 2026-12-24 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/03d9b39dd521ca48d0fa19c4485fd7ca5c91d5fd) | github-actions[bot] |
| 2026-12-23 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/bffea524abb2a9e5c841e9019d36c57ce5494bbd) | github-actions[bot] |
| 2026-12-22 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/5c820cff3ae3e9926d4e7ae7460b344a5ac3ea99) | github-actions[bot] |
| 2026-12-21 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/f2fbee552cee50e7154e843220fed447db42cd98) | github-actions[bot] |

[See all commits ↗](https://github.com/elementalsouls/Claude-BugHunter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```
