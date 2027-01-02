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
| ⭐ **Stars** | 41.5k |
| 🍴 **Forks** | 3.6k |
| 🐞 **Open issues + PRs** | [13](https://github.com/elementalsouls/Claude-BugHunter/issues) |
| 💻 **Languages** | Python 94% · PowerShell 3% · Shell 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code` `claude-skills` `ethical-hacking` `hackerone` `offensive-security` `pentesting` `red-team` `security-tools` `web-security` |
| 🕒 **Last activity** | 2027-01-02 (today) |
| 📅 **Created** | 2026-05-05 |
| 📦 **Latest release** | [v2.1.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1.1) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 8.3 MB |
| 🌐 **Website** | https://elementalsouls.github.io/Claude-BugHunter/ |

## 📦 Recent releases

### [v2.1.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1.1) — v2.1.1 — security + feature release
<sub>2026-12-15 · 17d ago</sub>

> Security + feature release. Ships the four GitHub Security Advisories fixed on `main` after the v2.1.0 tag (which lagged 118 commits):
> - **GHSA-4wf7-g5hc-fwv5**, **GHSA-vf2h-gj32-wqpj** — dashboard DNS-rebinding (Host-header validation)
> - **GHSA-pmmw-qpcm-xcgj** — curl-probe shell-metacharacter neutralization
> - **GHSA-7r2g-4cwq-g66g** — GraphQL-Cop install-from-source (supply-chain)
> Plus the scope-gate fail-open hardening cluster, the `grill-me` intake skill, `exploit-research`, blind-XSS OOB callback persistence, 2026 core-infra CVE coverage, and everything else since v2.1.0. Full detail in [CHANGELOG.md](https://github.com/elementalsouls/Claude-BugHunter/blob/main/CHANGELOG.md).
> Closes the stale-tag advisory gap (#442).

### [v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1) — v2.1 — community skills · CI gate · security fixes
<sub>2026-06-05 · 7mo ago</sub>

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
| 2027-01-02 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/98990fa69691319f43f852aa54da1a799a79828d) | github-actions[bot] |
| 2027-01-01 | [fix(eval): parse claude -p event-list output and make the skills arm …](https://github.com/elementalsouls/Claude-BugHunter/commit/371f5fe4975a4920daaa6001a7e01556e5a461fa) | elementalsouls |
| 2027-01-01 | [docs(offensive-osint): add ScanMalware as a §27 subdomain source](https://github.com/elementalsouls/Claude-BugHunter/commit/6ea6c7f75a1528e6ce2ee5f9d2d977ef1cbc6def) | elementalsouls |
| 2027-01-01 | [fix: scope/verifier/leak-guard hardening + CVSS doc accuracy](https://github.com/elementalsouls/Claude-BugHunter/commit/2d43ff2dfb2fff9ddc0561e870d65064831d5bc2) | elementalsouls |
| 2027-01-01 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/894920fba4f12c4a17f22dfa5bfd136762866007) | github-actions[bot] |
| 2026-12-31 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/62fb146c61d97b9d047f702db37ddfc85d7150b0) | github-actions[bot] |
| 2026-12-30 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/b9d91cba3c1c6de347f0c48ad7dbd8b045bb3b64) | github-actions[bot] |
| 2026-12-29 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/d0feb02cc4a06924a1a8ee0a5195c103eba58d64) | github-actions[bot] |
| 2026-12-28 | [feat(memory): finding death-condition — TTL + re-verify for carried f…](https://github.com/elementalsouls/Claude-BugHunter/commit/7d9dee9660c4427ffa3c9bf9fe3f19b5b051e11b) | elementalsouls |
| 2026-12-28 | [fix: Tier-1 correctness batch — routing, skill desc, triage gate, memory](https://github.com/elementalsouls/Claude-BugHunter/commit/d18d464dc5c90df1b288f33468e04f07f326dafa) | elementalsouls |

[See all commits ↗](https://github.com/elementalsouls/Claude-BugHunter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```
