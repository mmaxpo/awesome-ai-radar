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
| ⭐ **Stars** | 58.1k |
| 🍴 **Forks** | 4.6k |
| 🐞 **Open issues + PRs** | [325](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · JavaScript 11% · TypeScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.14.9](https://github.com/alibaba/open-code-review/releases/tag/v1.14.9) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 57.8 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.14.9](https://github.com/alibaba/open-code-review/releases/tag/v1.14.9)
<sub>2026-12-04 · today</sub>

> **🚀 Features**
> - feat(llm): add JSON provider catalog output (#1700)
> **🐛 Bug Fixes**
> - fix(llmloop): apply context limits to tool-less retries (#2073)
> **🔧 Refactoring**
> - refactor(analysis): identify the OCR build and narrow context reads (#2193)
> …

### [v1.14.8](https://github.com/alibaba/open-code-review/releases/tag/v1.14.8)
<sub>2026-12-03 · yesterday</sub>

> **🐛 Bug Fixes**
> - fix(tool): report the search mode when code_search finds no matches (#2176)
> - fix(tool): distinguish directories from missing files in file_read (#2171)
> - fix(analysis): use H3 and H4 for report headings (#2174)
> - fix(opencode): remove the SDK dependency that pulls in tar (#2173)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.7...v1.14.8

### [v1.14.7](https://github.com/alibaba/open-code-review/releases/tag/v1.14.7)
<sub>2026-12-02 · yesterday</sub>

> **🚀 Features**
> - feat(analysis): honor Git lazy fetching in partial clones (#2158)
> - feat(raw): include analysis attempts in the review capture (#2155)
> - feat(plugins): add Google Antigravity integration (#2111)
> **🐛 Bug Fixes**
> - fix(review): keep log.showSignature output out of the commit-message background (#2145)
> …

### [v1.14.6](https://github.com/alibaba/open-code-review/releases/tag/v1.14.6)
<sub>2026-12-01 · 2d ago</sub>

> **🐛 Bug Fixes**
> - fix(diff): report gitignored files as excluded instead of dropping them (#1805)
> - fix(viewer): show a live review as running instead of aborted (#1757)
> - fix(diff): honor negated gitignore directories (#1794)
> **📖 Documentation**
> - docs(ci): standardize review-language configuration (#1293)
> …

### [v1.14.5](https://github.com/alibaba/open-code-review/releases/tag/v1.14.5)
<sub>2026-11-30 · 3d ago</sub>

> **🚀 Features**
> - feat: support OCR_HOME for persistent CLI storage (#2090)
> - feat(opencode): support delegated review execution (#1926) (#1929)
> - feat(pages): add Indonesian UI localization (#2112)
> **🐛 Bug Fixes**
> - fix(cmd): allow rules check in non-git directories (#2054)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [fix(gitlab_ci): fail on review publication errors (#2002)](https://github.com/alibaba/open-code-review/commit/2b11672e6a8613c3feccde776f8c2bc1d217e089) | gengwg |
| 2026-12-04 | [fix(llmloop): apply context limits to tool-less retries (#2073)](https://github.com/alibaba/open-code-review/commit/90457245bcd4a0af3ad32856c8a4f03051c43e5f) | biheto |
| 2026-12-04 | [chore(providers): refresh built-in provider models (#2127)](https://github.com/alibaba/open-code-review/commit/194272ac378a123c9961e899b3d279b8be546539) | wu21-web |
| 2026-12-04 | [perf(scan): reuse the binary sniff buffer across files (#2202)](https://github.com/alibaba/open-code-review/commit/56c049c367cba1ba4668492e1164b8a11dec0115) | Afloat16 |
| 2026-12-04 | [chore(deps, deprecation): bump @actions group to Node24 compliants (#…](https://github.com/alibaba/open-code-review/commit/8cfc31a771a03a50e9b2b47ae634283486946da9) | wu21-web |
| 2026-12-03 | [refactor(analysis): identify the OCR build and narrow context reads (…](https://github.com/alibaba/open-code-review/commit/e3142916961c8c74e5dfcf2b83090ef9bc9deac6) | lizhengfeng101 |
| 2026-12-03 | [feat(llm): add JSON provider catalog output (#1700)](https://github.com/alibaba/open-code-review/commit/704e0dc1856d7c25246963406e6239ae8178dec7) | OUAO-FRANK |
| 2026-12-03 | [fix(tool): report the search mode when code_search finds no matches (…](https://github.com/alibaba/open-code-review/commit/8cabd5732ba1090ea3aebf10251be1629333c660) | lizhengfeng101 |
| 2026-12-03 | [fix(tool): distinguish directories from missing files in file_read (#…](https://github.com/alibaba/open-code-review/commit/5da9387b4418353db0cf99ea7e5302d310a37bef) | lizhengfeng101 |
| 2026-12-02 | [fix(analysis): use H3 and H4 for report headings (#2174)](https://github.com/alibaba/open-code-review/commit/03058127e595517ee064db128c3e9711a8714645) | lizhengfeng101 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
