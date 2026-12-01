# alibaba/open-code-review

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/alibaba/open-code-review)

> Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | Alibaba's AI code-review CLI: LLM agent + deterministic checks, line-level comments, CI-ready |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 57.7k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [352](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · JavaScript 11% · TypeScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.14.6](https://github.com/alibaba/open-code-review/releases/tag/v1.14.6) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 57.4 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.14.6](https://github.com/alibaba/open-code-review/releases/tag/v1.14.6)
<sub>2026-12-01 · today</sub>

> **🐛 Bug Fixes**
> - fix(diff): report gitignored files as excluded instead of dropping them (#1805)
> - fix(viewer): show a live review as running instead of aborted (#1757)
> - fix(diff): honor negated gitignore directories (#1794)
> **📖 Documentation**
> - docs(ci): standardize review-language configuration (#1293)
> …

### [v1.14.5](https://github.com/alibaba/open-code-review/releases/tag/v1.14.5)
<sub>2026-11-30 · yesterday</sub>

> **🚀 Features**
> - feat: support OCR_HOME for persistent CLI storage (#2090)
> - feat(opencode): support delegated review execution (#1926) (#1929)
> - feat(pages): add Indonesian UI localization (#2112)
> **🐛 Bug Fixes**
> - fix(cmd): allow rules check in non-git directories (#2054)
> …

### [v1.14.4](https://github.com/alibaba/open-code-review/releases/tag/v1.14.4)
<sub>2026-11-26 · 5d ago</sub>

> **🚀 Features**
> - feat(allowlist): exclude C and C++ test and benchmark paths (#2081)
> - feat(i18n): add Vietnamese (vi-VN) translation (#2035)
> - feat(skills): review GitHub PRs from pinned snapshots (#2038)
> - feat(session): persist retry reports in session end (#1083)
> **🐛 Bug Fixes**
> …

### [v1.14.3](https://github.com/alibaba/open-code-review/releases/tag/v1.14.3)
<sub>2026-11-24 · 7d ago</sub>

> **🐛 Bug Fixes**
> - fix(tool): return a model-facing error for invalid code_search regex (#1811)
> - fix(deps): update OpenTelemetry to v1.47.0 (#2067)
> **📖 Documentation**
> - docs(actions): explain how to allow pull_request_target (#2068)
> - docs(review-rules): note that include also overrides the extension allowlist (#1913)
> …

### [v1.14.2](https://github.com/alibaba/open-code-review/releases/tag/v1.14.2)
<sub>2026-11-23 · 8d ago</sub>

> **🚀 Features**
> - feat(i18n): add Turkish README, site docs and VS Code localization (#1986)
> **🐛 Bug Fixes**
> - fix(rules): recognize BOM-prefixed Objective-C source (#1964)
> **🔧 Refactoring**
> - refactor: adopt modern Go stdlib helpers (#1566)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [feat(raw): include analysis attempts in the review capture (#2155)](https://github.com/alibaba/open-code-review/commit/af97d1e87dc3ce119891b7dfa2a08cee31795efb) | lizhengfeng101 |
| 2026-12-01 | [feat(plugins): add Google Antigravity integration (#2111)](https://github.com/alibaba/open-code-review/commit/673331c2451928d29fb3115ddb2a3865d6c404ab) | Qiyuanqiii |
| 2026-12-01 | [fix(review): keep log.showSignature output out of the commit-message …](https://github.com/alibaba/open-code-review/commit/979e4eb8ad04794f5bac32baad45667f70c90fb4) | abhisheksharma2411 |
| 2026-12-01 | [fix(diff): report gitignored files as excluded instead of dropping th…](https://github.com/alibaba/open-code-review/commit/9791d18ca4efa33e750492351ca764d655128d81) | abhisheksharma2411 |
| 2026-12-01 | [fix(viewer): show a live review as running instead of aborted (#1757)](https://github.com/alibaba/open-code-review/commit/272e90d8507bee419005f2b71eb427ef9f310a78) | Frank-zhu2000 |
| 2026-12-01 | [fix(diff): honor negated gitignore directories (#1794)](https://github.com/alibaba/open-code-review/commit/997e5d6c978cbafbaada5d7d582a945d2f0b6ec7) | LuckVd |
| 2026-12-01 | [docs(ci): standardize review-language configuration (#1293)](https://github.com/alibaba/open-code-review/commit/0d48dd103740cfa1dacc14a3002b842a1394931a) | katepallewarprathmesh-sketch |
| 2026-11-30 | [feat: support OCR_HOME for persistent CLI storage (#2090)](https://github.com/alibaba/open-code-review/commit/de86a3b8461833376ede9c1ad03cf267d9056432) | iluv7 |
| 2026-11-30 | [fix(cmd): allow rules check in non-git directories (#2054)](https://github.com/alibaba/open-code-review/commit/d3a67211395aae82ef4b39efffd5c655765a5258) | wzxsdf |
| 2026-11-30 | [fix(pages): pages docs does not redirect (URL) to docs index with 404…](https://github.com/alibaba/open-code-review/commit/954fd19af0ad05f7d892711923da5db0caa845d1) | wu21-web |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
