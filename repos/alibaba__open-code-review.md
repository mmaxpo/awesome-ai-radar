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
| 🐞 **Open issues + PRs** | [338](https://github.com/alibaba/open-code-review/issues) |
| 💻 **Languages** | Go 70% · TypeScript 11% · JavaScript 11% · Kotlin 5% · CSS 2% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agent` `code-review` `code-review-assistant` `harness` `repository-level-context` `agent-skills` |
| 🕒 **Last activity** | 2026-12-21 (today) |
| 📅 **Created** | 2026-05-18 |
| 📦 **Latest release** | [v1.14.17](https://github.com/alibaba/open-code-review/releases/tag/v1.14.17) — 2026-12-21 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 62.2 MB |
| 🌐 **Website** | https://open-codereview.ai |

## 📦 Recent releases

### [v1.14.17](https://github.com/alibaba/open-code-review/releases/tag/v1.14.17)
<sub>2026-12-21 · today</sub>

> **🐛 Bug Fixes**
> - fix(pages): restore homepage rendering and catch blank production builds (#2380)
> **📖 Documentation**
> - docs(review): correct the default exclude list and test it against the json (#1541)
> - docs(i18n): add Indonesian integrations and troubleshooting guides (#2323)
> **Other Changes**
> …

### [v1.14.16](https://github.com/alibaba/open-code-review/releases/tag/v1.14.16)
<sub>2026-12-19 · yesterday</sub>

> **🚀 Features**
> - feat(agent): group review files using diff evidence and file relationships (#2316)
> **🐛 Bug Fixes**
> - fix(gitlab_ci): send old_line for unchanged line_range endpoints (#2299)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.15...v1.14.16

### [v1.14.15](https://github.com/alibaba/open-code-review/releases/tag/v1.14.15)
<sub>2026-12-17 · 3d ago</sub>

> **🐛 Bug Fixes**
> - fix(tool): coerce string-typed line arguments in file_read (#1900)
> **📖 Documentation**
> - docs(readme): refresh and localize highlights screenshots (#2321)
> - docs(cli): clarify how to check for rejected comment submissions (#2320)
> - docs(i18n): add Indonesian review and diagnostics guides (#2315)
> …

### [v1.14.14](https://github.com/alibaba/open-code-review/releases/tag/v1.14.14)
<sub>2026-12-15 · 5d ago</sub>

> **🚀 Features**
> - feat(allowlist): add Tera template support (#2157)
> - feat(action): review full PRs on push and deduplicate inline comments (#2250)
> **🐛 Bug Fixes**
> - fix(tool): accept string-typed file_patterns in code_search (#2165)
> - fix(prompts): preserve literal placeholders in review and scan inputs (#2303)
> …

### [v1.14.13](https://github.com/alibaba/open-code-review/releases/tag/v1.14.13)
<sub>2026-12-14 · 7d ago</sub>

> **🚀 Features**
> - feat(review): pin workspace reviews to a shared snapshot (#2282)
> **🐛 Bug Fixes**
> - fix(preview): reject commit previews across a shallow boundary (#2281)
> **Full Changelog**: https://github.com/alibaba/open-code-review/compare/v1.14.12...v1.14.13

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-21 | [docs(npm): clarify cached hints when updates are disabled (#2262)](https://github.com/alibaba/open-code-review/commit/51bf5e259b546d7fb98e25dc9cf41c2f185f1e69) | XY-code1 |
| 2026-12-21 | [perf(review): make review planning opt-in (#2379)](https://github.com/alibaba/open-code-review/commit/b3d51d1260798705a67a6e771b5d2c1b35d1bc79) | lizhengfeng101 |
| 2026-12-21 | [fix(pages): restore homepage rendering and catch blank production bui…](https://github.com/alibaba/open-code-review/commit/15356c310b6387bc10d45637e81e688abaf34a62) | lizhengfeng101 |
| 2026-12-21 | [docs(review): correct the default exclude list and test it against th…](https://github.com/alibaba/open-code-review/commit/9decaf9e22a07bc80c49dfa96fbe666becc181d1) | basil-k-aji-dev |
| 2026-12-21 | [docs(i18n): add Indonesian integrations and troubleshooting guides (#…](https://github.com/alibaba/open-code-review/commit/8a616f4e8952e0a6ff2f4f3a08edac57386cd3c9) | Yoruxyv |
| 2026-12-21 | [perf(session): reuse unchanged completed summaries in session list (#…](https://github.com/alibaba/open-code-review/commit/42599a237eac4358053032ff140e71bb259220b5) | Hanaroku152 |
| 2026-12-19 | [feat(agent): group review files using diff evidence and file relation…](https://github.com/alibaba/open-code-review/commit/0ec4f613d66e1d291b7d424f154235bebafc58bb) | lizhengfeng101 |
| 2026-12-18 | [fix(gitlab_ci): send old_line for unchanged line_range endpoints (#2299)](https://github.com/alibaba/open-code-review/commit/fcfc49ce916aaae2c85f9a775db40e652c2aff16) | LuckVd |
| 2026-12-17 | [docs(readme): refresh and localize highlights screenshots (#2321)](https://github.com/alibaba/open-code-review/commit/814bc27283301154d6cc056709fe1df8de157870) | lizhengfeng101 |
| 2026-12-17 | [docs(cli): clarify how to check for rejected comment submissions (#2320)](https://github.com/alibaba/open-code-review/commit/e58e74c35ad72858d2bb0a2b1987a96dbdd25ac0) | lizhengfeng101 |

[See all commits ↗](https://github.com/alibaba/open-code-review/commits)

## ⬇️ Get it

```bash
git clone https://github.com/alibaba/open-code-review.git
```
