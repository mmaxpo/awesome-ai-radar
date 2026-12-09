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
| ⭐ **Stars** | 59.1k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [322](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · TypeScript 12% · JavaScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.14.10](https://github.com/alibaba/open-code-review/releases/tag/v1.14.10) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 58.3 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.14.10](https://github.com/alibaba/open-code-review/releases/tag/v1.14.10)
<sub>2026-12-09 · today</sub>

> **🚀 Features**
> - feat(i18n): add Brazilian Portuguese (pt-BR) translation (#2248)
> - feat(llm): add Qwen Cloud token plan preset (#1675)
> **🐛 Bug Fixes**
> - fix(vscode): preserve valid review results in noisy CLI output (#2243)
> - fix(plugin): isolate the Codex installation root (#2245)
> …

### [v1.14.9](https://github.com/alibaba/open-code-review/releases/tag/v1.14.9)
<sub>2026-12-04 · 5d ago</sub>

> **🚀 Features**
> - feat(llm): add JSON provider catalog output (#1700)
> **🐛 Bug Fixes**
> - fix(llmloop): apply context limits to tool-less retries (#2073)
> **🔧 Refactoring**
> - refactor(analysis): identify the OCR build and narrow context reads (#2193)
> …

### [v1.14.8](https://github.com/alibaba/open-code-review/releases/tag/v1.14.8)
<sub>2026-12-03 · 6d ago</sub>

> **🐛 Bug Fixes**
> - fix(tool): report the search mode when code_search finds no matches (#2176)
> - fix(tool): distinguish directories from missing files in file_read (#2171)
> - fix(analysis): use H3 and H4 for report headings (#2174)
> - fix(opencode): remove the SDK dependency that pulls in tar (#2173)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.7...v1.14.8

### [v1.14.7](https://github.com/alibaba/open-code-review/releases/tag/v1.14.7)
<sub>2026-12-02 · 7d ago</sub>

> **🚀 Features**
> - feat(analysis): honor Git lazy fetching in partial clones (#2158)
> - feat(raw): include analysis attempts in the review capture (#2155)
> - feat(plugins): add Google Antigravity integration (#2111)
> **🐛 Bug Fixes**
> - fix(review): keep log.showSignature output out of the commit-message background (#2145)
> …

### [v1.14.6](https://github.com/alibaba/open-code-review/releases/tag/v1.14.6)
<sub>2026-12-01 · 8d ago</sub>

> **🐛 Bug Fixes**
> - fix(diff): report gitignored files as excluded instead of dropping them (#1805)
> - fix(viewer): show a live review as running instead of aborted (#1757)
> - fix(diff): honor negated gitignore directories (#1794)
> **📖 Documentation**
> - docs(ci): standardize review-language configuration (#1293)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [feat(pages): publish versioned AACR benchmark leaderboards (#2253)](https://github.com/alibaba/open-code-review/commit/871e2a5f4d2b05f8097c362cdb442cf8501feff1) | lizhengfeng101 |
| 2026-12-09 | [fix(vscode): preserve valid review results in noisy CLI output (#2243)](https://github.com/alibaba/open-code-review/commit/30b060606ce57d6e4bf83348f18cf165ea5b2847) | nickhuuu |
| 2026-12-09 | [feat(i18n): add Brazilian Portuguese (pt-BR) translation (#2248)](https://github.com/alibaba/open-code-review/commit/9bfa7269ea73f58e527bc0782156e94181f2fc06) | gustafsilva |
| 2026-12-09 | [docs(i18n): add Indonesian readme (#2242)](https://github.com/alibaba/open-code-review/commit/626da319e2b6b35e3b76cd25c86d5b15e23b81c1) | Yoruxyv |
| 2026-12-08 | [fix(plugin): isolate the Codex installation root (#2245)](https://github.com/alibaba/open-code-review/commit/c135e05f5658e5e2c4366d3ff18c10a0fe9399fe) | lizhengfeng101 |
| 2026-12-08 | [ci(codeql): isolate scan concurrency by event (#2246)](https://github.com/alibaba/open-code-review/commit/407cc23110e4eaf9fe6a93f30c2e8f2b969e9aad) | lizhengfeng101 |
| 2026-12-04 | [llmloop: feed zero-tool-call rounds to the empty-round guard (#2011)](https://github.com/alibaba/open-code-review/commit/22cfc246eec3436e19716c3f2af8a3d7a4bbbf38) | Batianxieshen1 |
| 2026-12-04 | [feat(llm): add Qwen Cloud token plan preset (#1675)](https://github.com/alibaba/open-code-review/commit/999affc6cd0e2488bffdaf9f54875c7c51953680) | nothingyuancando |
| 2026-12-04 | [test: give the concurrent ChatGPT login a realistic deadline (#2216)](https://github.com/alibaba/open-code-review/commit/f4385d845fee4c159cb0797d7e8ed8bbd537f057) | wzxsdf |
| 2026-12-04 | [fix(gitlab_ci): fail on review publication errors (#2002)](https://github.com/alibaba/open-code-review/commit/2b11672e6a8613c3feccde776f8c2bc1d217e089) | gengwg |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
