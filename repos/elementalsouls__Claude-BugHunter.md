# elementalsouls/Claude-BugHunter

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/elementalsouls/Claude-BugHunter)

> A Claude Code skill bundle for bug hunting and external red-team work - 87 skills, 17 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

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
| ⭐ **Stars** | 38.7k |
| 🍴 **Forks** | 3.6k |
| 🐞 **Open issues + PRs** | [12](https://github.com/elementalsouls/Claude-BugHunter/issues) |
| 💻 **Languages** | Python 93% · PowerShell 4% · Shell 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code` `claude-skills` `ethical-hacking` `hackerone` `offensive-security` `pentesting` `red-team` `security-tools` `web-security` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2026-05-05 |
| 📦 **Latest release** | [v2.1.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1.1) — 2026-12-15 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 7.9 MB |
| 🌐 **Website** | https://elementalsouls.github.io/Claude-BugHunter/ |

## 📦 Recent releases

### [v2.1.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1.1) — v2.1.1 — security + feature release
<sub>2026-12-15 · today</sub>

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
| 2026-12-15 | [release: v2.1.1 — security + feature release](https://github.com/elementalsouls/Claude-BugHunter/commit/094b8ea9199e86cf468114452bf84a9803183c79) | elementalsouls |
| 2026-12-15 | [feat(ci): wire banner raster freshness into the doc-count gate](https://github.com/elementalsouls/Claude-BugHunter/commit/1656c6fbba0e8a93bb91d72a45cbf27f39cf9468) | elementalsouls |
| 2026-12-15 | [feat(cve-coverage,exploit-research): track the 2026 core-infra wave; …](https://github.com/elementalsouls/Claude-BugHunter/commit/81e6bc514764afe219c5613396051e1266e4e8f4) | elementalsouls |
| 2026-12-15 | [fix(assets): regenerate banner rasters at 87 skills / 17 commands](https://github.com/elementalsouls/Claude-BugHunter/commit/fffba6184a33962e0f6c8bd26797789595abc2be) | elementalsouls |
| 2026-12-15 | [feat(grill-me): pre-engagement intake interrogation skill + /grill-me…](https://github.com/elementalsouls/Claude-BugHunter/commit/7bf124040450ad05ad3f1b36a5fb7eb82e3d0c54) | elementalsouls |
| 2026-12-15 | [feat(engine): blind-XSS OOB callback persistence across runs](https://github.com/elementalsouls/Claude-BugHunter/commit/30c37dbc9110933dd830a939fa17c9314469a680) | elementalsouls |
| 2026-12-15 | [feat(redteam-mindset): strategic class-selection framing ("the purging")](https://github.com/elementalsouls/Claude-BugHunter/commit/26574e890dda114f00881cf84723bcc44dd3381d) | elementalsouls |
| 2026-12-15 | [feat(hunt-auth-bypass): trusted-header auth-bypass spray class](https://github.com/elementalsouls/Claude-BugHunter/commit/7d0d371ae287d4c3abea3b31e4410313ba2134a0) | elementalsouls |
| 2026-12-15 | [feat(hunt-xss,hunt-dom): blind-XSS recon-first tradecraft + local tar…](https://github.com/elementalsouls/Claude-BugHunter/commit/e478b6a287bc9420ba408809fff2d0712ff9b912) | elementalsouls |
| 2026-12-15 | [Merge pull request #380 from dbsectrainer/feat/exploit-research](https://github.com/elementalsouls/Claude-BugHunter/commit/eea65a76fed0978c170a725c2f427120ab4a8681) | elementalsouls |

[See all commits ↗](https://github.com/elementalsouls/Claude-BugHunter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```
