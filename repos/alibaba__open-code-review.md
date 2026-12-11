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
| ⭐ **Stars** | 59.3k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [320](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · TypeScript 11% · JavaScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-11 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.14.11](https://github.com/alibaba/open-code-review/releases/tag/v1.14.11) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 60.5 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.14.11](https://github.com/alibaba/open-code-review/releases/tag/v1.14.11)
<sub>2026-12-10 · yesterday</sub>

> **🚀 Features**
> - feat(pages): add agent skill installation and simplify onboarding (#2255)
> - feat(pages): publish versioned AACR benchmark leaderboards (#2253)
> **🐛 Bug Fixes**
> - fix(tool): bound regex search excerpts around the first match (#2258)
> - fix(github-actions): skip suggestions equal to existing code (#2254)
> …

### [v1.14.10](https://github.com/alibaba/open-code-review/releases/tag/v1.14.10)
<sub>2026-12-09 · 2d ago</sub>

> **🚀 Features**
> - feat(i18n): add Brazilian Portuguese (pt-BR) translation (#2248)
> - feat(llm): add Qwen Cloud token plan preset (#1675)
> **🐛 Bug Fixes**
> - fix(vscode): preserve valid review results in noisy CLI output (#2243)
> - fix(plugin): isolate the Codex installation root (#2245)
> …

### [v1.14.9](https://github.com/alibaba/open-code-review/releases/tag/v1.14.9)
<sub>2026-12-04 · 7d ago</sub>

> **🚀 Features**
> - feat(llm): add JSON provider catalog output (#1700)
> **🐛 Bug Fixes**
> - fix(llmloop): apply context limits to tool-less retries (#2073)
> **🔧 Refactoring**
> - refactor(analysis): identify the OCR build and narrow context reads (#2193)
> …

### [v1.14.8](https://github.com/alibaba/open-code-review/releases/tag/v1.14.8)
<sub>2026-12-03 · 8d ago</sub>

> **🐛 Bug Fixes**
> - fix(tool): report the search mode when code_search finds no matches (#2176)
> - fix(tool): distinguish directories from missing files in file_read (#2171)
> - fix(analysis): use H3 and H4 for report headings (#2174)
> - fix(opencode): remove the SDK dependency that pulls in tar (#2173)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.7...v1.14.8

### [v1.14.7](https://github.com/alibaba/open-code-review/releases/tag/v1.14.7)
<sub>2026-12-02 · 9d ago</sub>

> **🚀 Features**
> - feat(analysis): honor Git lazy fetching in partial clones (#2158)
> - feat(raw): include analysis attempts in the review capture (#2155)
> - feat(plugins): add Google Antigravity integration (#2111)
> **🐛 Bug Fixes**
> - fix(review): keep log.showSignature output out of the commit-message background (#2145)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-11 | [feat(review): support workspace analysis with isolated snapshots (#2273)](https://github.com/alibaba/open-code-review/commit/d924178d2637413fbf924d138922a59a778c2c5a) | lizhengfeng101 |
| 2026-12-11 | [docs: add a unified overview of coding agent integrations (#2224)](https://github.com/alibaba/open-code-review/commit/a5486f67c94980c02cc437fe2944542ed1eaf1d6) | Qiyuanqiii |
| 2026-12-11 | [fix(ci): update Go to 1.26.12 and x/net to v0.64.0 (#2274)](https://github.com/alibaba/open-code-review/commit/eccd0f1a07a37f8dc423d4f8e00228375722f8cb) | lizhengfeng101 |
| 2026-12-10 | [docs: explain requirements-aware review context (#1376)](https://github.com/alibaba/open-code-review/commit/6bb0753a002fc6277ddb93be8980cba580362eab) | Wanming08 |
| 2026-12-10 | [fix(tool): bound regex search excerpts around the first match (#2258)](https://github.com/alibaba/open-code-review/commit/3e206f47fdebbd38ad1e71b674eb3ba103e53764) | lizhengfeng101 |
| 2026-12-10 | [ci(coverage): publish main branch Go coverage to Codecov (#2260)](https://github.com/alibaba/open-code-review/commit/8106c8c0e832efa4f3ba7de44105fe70fca051f1) | lizhengfeng101 |
| 2026-12-10 | [fix(github-actions): skip suggestions equal to existing code (#2254)](https://github.com/alibaba/open-code-review/commit/a5018ba247758418f3899a64132cb721f0a0db73) | rickdaalhuizen |
| 2026-12-10 | [docs(readme): refresh benchmark guidance and screenshots (#2257)](https://github.com/alibaba/open-code-review/commit/0fd5b83f51bd8d24b7dbec14e90d76d2fbb36272) | lizhengfeng101 |
| 2026-12-10 | [feat(pages): add agent skill installation and simplify onboarding (#2…](https://github.com/alibaba/open-code-review/commit/8b516676af040fdea3727ffdc57d9e75eec1a046) | lizhengfeng101 |
| 2026-12-10 | [Show literal search matches in long lines and support byte-offset rea…](https://github.com/alibaba/open-code-review/commit/0ec14dea416b379fdb93658c65f201ec8df3b8e7) | Bbbtt04 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
