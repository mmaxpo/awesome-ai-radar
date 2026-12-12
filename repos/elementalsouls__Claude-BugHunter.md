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
| ⭐ **Stars** | 37.8k |
| 🍴 **Forks** | 3.5k |
| 🐞 **Open issues + PRs** | [23](https://github.com/elementalsouls/Claude-BugHunter/issues) |
| 💻 **Languages** | Python 93% · PowerShell 4% · Shell 3% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `ai-security` `anthropic` `application-security` `bug-bounty` `bugbounty` `bugcrowd` `claude` `claude-code` `claude-skills` `ethical-hacking` `hackerone` `offensive-security` `pentesting` `red-team` `security-tools` `web-security` |
| 🕒 **Last activity** | 2026-12-12 (today) |
| 📅 **Created** | 2026-05-05 |
| 📦 **Latest release** | [v2.1](https://github.com/elementalsouls/Claude-BugHunter/releases/tag/v2.1) — 2026-06-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 7.0 MB |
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
| 2026-12-12 | [fix(tooling): code-fence lint, KEV scope trim, trailing-dash secret m…](https://github.com/elementalsouls/Claude-BugHunter/commit/07436c6e8470a4e2b602d5798991765a50db93eb) | elementalsouls |
| 2026-12-12 | [fix(scope-import): a root-path query does not make an asset path-limited](https://github.com/elementalsouls/Claude-BugHunter/commit/19398345c2cb071b53c32833629cdce9d00be2b1) | elementalsouls |
| 2026-12-12 | [fix(agent): surface the CLI's own error when it prints no JSON](https://github.com/elementalsouls/Claude-BugHunter/commit/f4a1fd6a92ff4995f4ffa6ef381b830d5ae995ef) | elementalsouls |
| 2026-12-12 | [fix(diff): flag a secret rotated inside the same source as new](https://github.com/elementalsouls/Claude-BugHunter/commit/31b9be29d8ad99c73edfcb59597198e152b666cd) | elementalsouls |
| 2026-12-12 | [fix(metrics): record targets recon could not fingerprint](https://github.com/elementalsouls/Claude-BugHunter/commit/364828e24566909da7d3da16c1cdb8ade9a0384a) | elementalsouls |
| 2026-12-12 | [fix(engine): reject negative --max-hunts and keep PoC code spans intact](https://github.com/elementalsouls/Claude-BugHunter/commit/1a917196f8655e2b367fb32323926c67322a3a2d) | elementalsouls |
| 2026-12-12 | [fix(recon): match short path keywords at word end and read real form …](https://github.com/elementalsouls/Claude-BugHunter/commit/400378179057779bbf3fa010335402c1a1bf0e64) | elementalsouls |
| 2026-12-12 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/131310e46cb5bdf015adadbfbe8284db72ca84dd) | github-actions[bot] |
| 2026-12-11 | [chore(assets): refresh star history chart](https://github.com/elementalsouls/Claude-BugHunter/commit/552974dfb47a9bc7f2911be581e79cb48ef43130) | github-actions[bot] |
| 2026-12-10 | [fix(skill-map): match tech skills against versioned fingerprints](https://github.com/elementalsouls/Claude-BugHunter/commit/d4a12c91b4b9dc0026747212e355a226a00500db) | elementalsouls |

[See all commits ↗](https://github.com/elementalsouls/Claude-BugHunter/commits)

## ⬇️ Get it

```bash
git clone https://github.com/elementalsouls/Claude-BugHunter.git
```
