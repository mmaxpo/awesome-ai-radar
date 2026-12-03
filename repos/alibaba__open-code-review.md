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
| ⭐ **Stars** | 57.9k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [354](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · JavaScript 11% · TypeScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.14.8](https://github.com/alibaba/open-code-review/releases/tag/v1.14.8) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 57.7 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.14.8](https://github.com/alibaba/open-code-review/releases/tag/v1.14.8)
<sub>2026-12-03 · today</sub>

> **🐛 Bug Fixes**
> - fix(tool): report the search mode when code_search finds no matches (#2176)
> - fix(tool): distinguish directories from missing files in file_read (#2171)
> - fix(analysis): use H3 and H4 for report headings (#2174)
> - fix(opencode): remove the SDK dependency that pulls in tar (#2173)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.7...v1.14.8

### [v1.14.7](https://github.com/alibaba/open-code-review/releases/tag/v1.14.7)
<sub>2026-12-02 · today</sub>

> **🚀 Features**
> - feat(analysis): honor Git lazy fetching in partial clones (#2158)
> - feat(raw): include analysis attempts in the review capture (#2155)
> - feat(plugins): add Google Antigravity integration (#2111)
> **🐛 Bug Fixes**
> - fix(review): keep log.showSignature output out of the commit-message background (#2145)
> …

### [v1.14.6](https://github.com/alibaba/open-code-review/releases/tag/v1.14.6)
<sub>2026-12-01 · yesterday</sub>

> **🐛 Bug Fixes**
> - fix(diff): report gitignored files as excluded instead of dropping them (#1805)
> - fix(viewer): show a live review as running instead of aborted (#1757)
> - fix(diff): honor negated gitignore directories (#1794)
> **📖 Documentation**
> - docs(ci): standardize review-language configuration (#1293)
> …

### [v1.14.5](https://github.com/alibaba/open-code-review/releases/tag/v1.14.5)
<sub>2026-11-30 · 2d ago</sub>

> **🚀 Features**
> - feat: support OCR_HOME for persistent CLI storage (#2090)
> - feat(opencode): support delegated review execution (#1926) (#1929)
> - feat(pages): add Indonesian UI localization (#2112)
> **🐛 Bug Fixes**
> - fix(cmd): allow rules check in non-git directories (#2054)
> …

### [v1.14.4](https://github.com/alibaba/open-code-review/releases/tag/v1.14.4)
<sub>2026-11-26 · 7d ago</sub>

> **🚀 Features**
> - feat(allowlist): exclude C and C++ test and benchmark paths (#2081)
> - feat(i18n): add Vietnamese (vi-VN) translation (#2035)
> - feat(skills): review GitHub PRs from pinned snapshots (#2038)
> - feat(session): persist retry reports in session end (#1083)
> **🐛 Bug Fixes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-03 | [fix(tool): report the search mode when code_search finds no matches (…](https://github.com/alibaba/open-code-review/commit/8cabd5732ba1090ea3aebf10251be1629333c660) | lizhengfeng101 |
| 2026-12-03 | [fix(tool): distinguish directories from missing files in file_read (#…](https://github.com/alibaba/open-code-review/commit/5da9387b4418353db0cf99ea7e5302d310a37bef) | lizhengfeng101 |
| 2026-12-02 | [fix(analysis): use H3 and H4 for report headings (#2174)](https://github.com/alibaba/open-code-review/commit/03058127e595517ee064db128c3e9711a8714645) | lizhengfeng101 |
| 2026-12-02 | [fix(opencode): remove the SDK dependency that pulls in tar (#2173)](https://github.com/alibaba/open-code-review/commit/24b1a3bd49f370756e4efbdcfe08cc8c2c7a8b8c) | lizhengfeng101 |
| 2026-12-02 | [feat(analysis): honor Git lazy fetching in partial clones (#2158)](https://github.com/alibaba/open-code-review/commit/c445fb4e377d7ece749468c0c80870deb60fe473) | lizhengfeng101 |
| 2026-12-01 | [feat(raw): include analysis attempts in the review capture (#2155)](https://github.com/alibaba/open-code-review/commit/af97d1e87dc3ce119891b7dfa2a08cee31795efb) | lizhengfeng101 |
| 2026-12-01 | [feat(plugins): add Google Antigravity integration (#2111)](https://github.com/alibaba/open-code-review/commit/673331c2451928d29fb3115ddb2a3865d6c404ab) | Qiyuanqiii |
| 2026-12-01 | [fix(review): keep log.showSignature output out of the commit-message …](https://github.com/alibaba/open-code-review/commit/979e4eb8ad04794f5bac32baad45667f70c90fb4) | abhisheksharma2411 |
| 2026-12-01 | [fix(diff): report gitignored files as excluded instead of dropping th…](https://github.com/alibaba/open-code-review/commit/9791d18ca4efa33e750492351ca764d655128d81) | abhisheksharma2411 |
| 2026-12-01 | [fix(viewer): show a live review as running instead of aborted (#1757)](https://github.com/alibaba/open-code-review/commit/272e90d8507bee419005f2b71eb427ef9f310a78) | Frank-zhu2000 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
