# usestrix/strix

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/usestrix/strix)

> Open-source AI penetration testing tool to find and fix your app’s vulnerabilities.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🛡 Security & OSINT |
| **Project** | — |
| **Why it's worth a look** | AI penetration testing to find and fix app vulnerabilities |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 78.8k |
| 🍴 **Forks** | 9.1k |
| 🐞 **Open issues + PRs** | [699](https://github.com/usestrix/strix/issues) |
| 💻 **Languages** | Python 79% · Go 11% · TypeScript 8% · Jinja 1% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `agents` `artificial-intelligence` `cybersecurity` `penetration-testing` `ai-penetration-testing` `ai-pentesting` `ai-security` `bug-bounty` `ctf-tools` `cybersecurity-tools` `ethical-hacking` `llm-security` `offensive-security` `pentesting-tools` `red-teaming` `security-automation` `security` `code-quality` `ai-hacking` `hacking` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2025-08-05 |
| 📦 **Latest release** | [v1.8.0](https://github.com/usestrix/strix/releases/tag/v1.8.0) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 18.8 MB |
| 🌐 **Website** | https://strix.ai |

## 📦 Recent releases

### [v1.8.0](https://github.com/usestrix/strix/releases/tag/v1.8.0)
<sub>2026-11-30 · 2d ago</sub>

> **What's Changed**
> * fix(tui): allow a longer startup when launching through go run by @aniyow07 in https://github.com/usestrix/strix/pull/1647
> * feat(skills): strengthen security impact-chain detection by @theo-at-strix in https://github.com/usestrix/strix/pull/1739
> * test(runner): give the mock settings a telemetry namespace by @seanturner83 in https://github.com/usestrix/strix/pull/1577
> * fix(proxy): correct the HTTPQL syntax in the list_requests tool description by @0xallam in https://github.com/usestrix/strix/pull/1747
> * fix(mcp): return non-matching tools when the catalog fits the limit by @bearsyankees in https://github.com/usestrix/strix/pull/1764
> …

### [v1.7.1](https://github.com/usestrix/strix/releases/tag/v1.7.1)
<sub>2026-11-10 · 22d ago</sub>

> **What's Changed**
> * Stop the run after finish_pr_review by @ian-at-strix in https://github.com/usestrix/strix/pull/1451
> * Stop false "ended without calling finish_scan" error on PR reviews by @ian-at-strix in https://github.com/usestrix/strix/pull/1449
> * feat(cli): add -r and a title column to the resume picker by @ian-at-strix in https://github.com/usestrix/strix/pull/1450
> * feat(tui): set the terminal title to the scan target by @ian-at-strix in https://github.com/usestrix/strix/pull/1479
> * fix(logging): suppress Agents SDK PTY warning that interferes with TUI by @ian-at-strix in https://github.com/usestrix/strix/pull/1392
> …

### [v1.7.0](https://github.com/usestrix/strix/releases/tag/v1.7.0)
<sub>2026-10-05 · 1mo ago</sub>

> **What's Changed**
> * fix(models): frontier model check matches the model name only, never the provider route by @0xallam in https://github.com/usestrix/strix/pull/1280
> * feat(reporting): link HTTP exchange evidence by @bearsyankees in https://github.com/usestrix/strix/pull/1281
> * feat(prompts): require http_exchange_ids for proxy-validated findings by @0xallam in https://github.com/usestrix/strix/pull/1292
> * docs: add Vercel AI Gateway provider guide by @erulkey in https://github.com/usestrix/strix/pull/1254
> * fix(web_search): send only the agent's query to Exa search by @0xallam in https://github.com/usestrix/strix/pull/1306
> …

### [v1.6.2](https://github.com/usestrix/strix/releases/tag/v1.6.2)
<sub>2026-09-05 · 2mo ago</sub>

> **What's Changed**
> * fix(agents): stop parents waiting on finished non-interactive children by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1241
> * fix(cloud): print top-up instructions on 402 and guide oversize or ar… by @bearsyankees in https://github.com/usestrix/strix/pull/1242
> * fix(viewer): show stopped run status by @kusonooyasumi in https://github.com/usestrix/strix/pull/1249
> * feat(web_search): add Exa as a web search provider alongside Perplexity by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1270
> * fix(cli): join the import warm-up before the engine imports, drop the orphan purge by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1273
> …

### [v1.6.1](https://github.com/usestrix/strix/releases/tag/v1.6.1)
<sub>2026-09-02 · 3mo ago</sub>

> **What's Changed**
> * skills: reference new cloud cli by @bearsyankees in https://github.com/usestrix/strix/pull/1227
> * MCP call errors no longer quarantine the connection by @yoni-at-strix in https://github.com/usestrix/strix/pull/1228
> * fix(tui): run environment and model checks on the no-target start screen by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1232
> * fix(ci): make the pre-commit mypy hook and the test suite pass on a fresh checkout by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1234
> * fix(config): merge env into cli-config.json and invalidate the linked LLM connection on change by @devin-ai-integration[bot] in https://github.com/usestrix/strix/pull/1236
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-02 | [feat(skills): add internal corporate network pentesting skill (#1897)](https://github.com/usestrix/strix/commit/95686be728ff93e515a6d0b165305b26b6d2b007) | bearsyankees |
| 2026-12-02 | [Test that LiteLLM-mapped OpenAI quota errors are still classified](https://github.com/usestrix/strix/commit/36f8b2be9ab892d722147e09016541c2233c5a79) | 0xallam |
| 2026-12-02 | [Make the provider-quota pause opt-in and name it in the TUI](https://github.com/usestrix/strix/commit/c71b776e9b220caa9170abcef6bb2eb7abe50ff0) | 0xallam |
| 2026-12-02 | [Resume hint prints the budget cap exactly](https://github.com/usestrix/strix/commit/ec74b12ede104ab2dd46a23f58e181a19c836d43) | 0xallam |
| 2026-12-02 | [Resume hint keeps headless mode and names the options a resume does n…](https://github.com/usestrix/strix/commit/b83d53401355d472128277ab9448df5f2f99bfab) | 0xallam |
| 2026-12-02 | [Say how to resume a quota-paused headless run](https://github.com/usestrix/strix/commit/715d04ad01d5e4226fe262fbaba188c9475b5697) | 0xallam |
| 2026-12-02 | [A provider pause waits for an explicit resume](https://github.com/usestrix/strix/commit/4c67ee852a11a75276c6ba1fd2db5199f733dcc8) | 0xallam |
| 2026-12-02 | [No provider checks while the operator holds the scan; a probe re-park…](https://github.com/usestrix/strix/commit/fc91e80b7408e7cdcb1853f2519b126c33093cfb) | 0xallam |
| 2026-12-02 | [Only a transient error re-parks a provider probe; a rejected key stil…](https://github.com/usestrix/strix/commit/cb8f63498ad8609fe999861cbeba3f296239a12e) | 0xallam |
| 2026-12-02 | [Keep an operator pause through provider recovery, re-park a probe tha…](https://github.com/usestrix/strix/commit/74f0211189b66bdb3703d517bd09e489fa4d3c20) | 0xallam |

[See all commits ↗](https://github.com/usestrix/strix/commits)

## ⬇️ Get it

```bash
git clone https://github.com/usestrix/strix.git
```
