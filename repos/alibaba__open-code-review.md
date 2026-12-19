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
| ⭐ **Stars** | 59.7k |
| 🍴 **Forks** | 4.7k |
| 🐞 **Open issues + PRs** | [340](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 69% · TypeScript 11% · JavaScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.14.15](https://github.com/alibaba/open-code-review/releases/tag/v1.14.15) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.9 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.14.15](https://github.com/alibaba/open-code-review/releases/tag/v1.14.15)
<sub>2026-12-17 · yesterday</sub>

> **🐛 Bug Fixes**
> - fix(tool): coerce string-typed line arguments in file_read (#1900)
> **📖 Documentation**
> - docs(readme): refresh and localize highlights screenshots (#2321)
> - docs(cli): clarify how to check for rejected comment submissions (#2320)
> - docs(i18n): add Indonesian review and diagnostics guides (#2315)
> …

### [v1.14.14](https://github.com/alibaba/open-code-review/releases/tag/v1.14.14)
<sub>2026-12-15 · 3d ago</sub>

> **🚀 Features**
> - feat(allowlist): add Tera template support (#2157)
> - feat(action): review full PRs on push and deduplicate inline comments (#2250)
> **🐛 Bug Fixes**
> - fix(tool): accept string-typed file_patterns in code_search (#2165)
> - fix(prompts): preserve literal placeholders in review and scan inputs (#2303)
> …

### [v1.14.13](https://github.com/alibaba/open-code-review/releases/tag/v1.14.13)
<sub>2026-12-14 · 5d ago</sub>

> **🚀 Features**
> - feat(review): pin workspace reviews to a shared snapshot (#2282)
> **🐛 Bug Fixes**
> - fix(preview): reject commit previews across a shallow boundary (#2281)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.12...v1.14.13

### [v1.14.12](https://github.com/alibaba/open-code-review/releases/tag/v1.14.12)
<sub>2026-12-12 · 7d ago</sub>

> **🚀 Features**
> - feat(review): support workspace analysis with isolated snapshots (#2273)
> **🐛 Bug Fixes**
> - fix(ci): update Go to 1.26.12 and x/net to v0.64.0 (#2274)
> **📖 Documentation**
> - docs: add a unified overview of coding agent integrations (#2224)
> …

### [v1.14.11](https://github.com/alibaba/open-code-review/releases/tag/v1.14.11)
<sub>2026-12-10 · 8d ago</sub>

> **🚀 Features**
> - feat(pages): add agent skill installation and simplify onboarding (#2255)
> - feat(pages): publish versioned AACR benchmark leaderboards (#2253)
> **🐛 Bug Fixes**
> - fix(tool): bound regex search excerpts around the first match (#2258)
> - fix(github-actions): skip suggestions equal to existing code (#2254)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-18 | [fix(gitlab_ci): send old_line for unchanged line_range endpoints (#2299)](https://github.com/alibaba/open-code-review/commit/fcfc49ce916aaae2c85f9a775db40e652c2aff16) | LuckVd |
| 2026-12-17 | [docs(readme): refresh and localize highlights screenshots (#2321)](https://github.com/alibaba/open-code-review/commit/814bc27283301154d6cc056709fe1df8de157870) | lizhengfeng101 |
| 2026-12-17 | [docs(cli): clarify how to check for rejected comment submissions (#2320)](https://github.com/alibaba/open-code-review/commit/e58e74c35ad72858d2bb0a2b1987a96dbdd25ac0) | lizhengfeng101 |
| 2026-12-17 | [fix(tool): coerce string-typed line arguments in file_read (#1900)](https://github.com/alibaba/open-code-review/commit/e888fb1293efe96b9ab04fef98993ee5167650e3) | mehdikarimi55 |
| 2026-12-17 | [test(rules): cover file references from relative --rule configs (#2056)](https://github.com/alibaba/open-code-review/commit/ec2d023a21e6216bbe956bd321cf1afb2096dc38) | Leeminjing |
| 2026-12-17 | [docs(i18n): add Indonesian review and diagnostics guides (#2315)](https://github.com/alibaba/open-code-review/commit/a5eee51b5a4e3238a1dbef5b979f7a4990dafccb) | Yoruxyv |
| 2026-12-16 | [docs(i18n): add Indonesian setup and CLI guides (#2314)](https://github.com/alibaba/open-code-review/commit/539d12b532b8eab995ed6ca3b1027f83fc0d5d92) | Yoruxyv |
| 2026-12-15 | [fix(tool): accept string-typed file_patterns in code_search (#2165)](https://github.com/alibaba/open-code-review/commit/9cb5ae13aa2a842e0f03e5638e5ac2f00df56931) | Komorebi-GZM |
| 2026-12-15 | [test: strengthen regression coverage and improve test isolation (#2307)](https://github.com/alibaba/open-code-review/commit/67f613e11083bd87d4382a7fecb8d349bb03d592) | lizhengfeng101 |
| 2026-12-15 | [feat(allowlist): add Tera template support (#2157)](https://github.com/alibaba/open-code-review/commit/e15d6738a6a26f60657a6826ab339de381c23acd) | gomitrah |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
