# browser-use/browser-use

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/browser-use/browser-use)

> Browser Use: open source browser agent infrastructure

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🤖 Agent frameworks & multi-agent |
| **Project** | — |
| **Why it's worth a look** | Python library for AI browser agents |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 123.0k |
| 🍴 **Forks** | 13.8k |
| 🐞 **Open issues + PRs** | [579](https://github.com/browser-use/browser-use/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `ai-agents` `ai-tools` `browser-automation` `python` `browser-use` `playwright` `browser-agent` `cdp` `cloud-browser` `computer-use` `headless-browser` `mcp` `remote-browser` `stealth-browser` `web-automation` `web-scraping` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2024-10-31 |
| 📦 **Latest release** | [1.0.11](https://github.com/browser-use/browser-use/releases/tag/1.0.11) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 43.0 MB |
| 🌐 **Website** | https://browser-use.com |

## 📦 Recent releases

### [1.0.11](https://github.com/browser-use/browser-use/releases/tag/1.0.11)
<sub>2026-12-02 · 6d ago</sub>

> **What's Changed**
> * Use browser-harness 0.1.14: captcha in CLI and MCP by @gregpr07 in https://github.com/browser-use/browser-use/pull/6434
> * One Browser Use: --mcp is browser_exec, captcha events in CLI and MCP by @gregpr07 in https://github.com/browser-use/browser-use/pull/6419
> * One CLI: use harness page_info/http_get/telemetry when available by @gregpr07 in https://github.com/browser-use/browser-use/pull/6428
> * release 1.0.11: browser-harness 0.1.14 (captcha in CLI and MCP) by @sarath-menon in https://github.com/browser-use/browser-use/pull/6594
> **Full Changelog**: https://github.com/browser-use/browser-use/compare/1.0.10...1.0.11

### [1.0.10](https://github.com/browser-use/browser-use/releases/tag/1.0.10) — browser-use 1.0.10
<sub>2026-11-30 · 8d ago</sub>

> `pip install 'browser-use==1.0.10'`
> - Security: `pillow==13.0.0` (was 12.3.0). It fixes the open Pillow advisories.
> - `browser-harness==0.1.13.1` (was 0.1.13): the same code with the `pillow==13.0.0` pin.
> No source change.

### [1.0.9](https://github.com/browser-use/browser-use/releases/tag/1.0.9) — browser-use 1.0.9
<sub>2026-11-26 · 11d ago</sub>

> `pip install 'browser-use==1.0.9'`
> - `rotate_proxy(country=None)`: the same Browser Use cloud browser gets a new exit IP, and its tabs, cookies and logins stay. It works over the browser's own connection with no API key; the API is only a fallback. The agent is pointed to it only when a page is a block for its IP, at most once per site. For a site that serves one country (.ru, .de, .co.uk, .kr), it's told to use an exit in that country. On 11 sites that block cloud browsers, the pass rate went from 48% to 62% (#6537, #6540).
> - `rotate_proxy()` now fails clearly when the cloud reports no new exit IP. A `Browser(cdp_url=...)` on any browser-use.com host counts as a cloud browser (#6540).
> - Claude prompt caching now works on every route: `openrouter:anthropic/...`, `bedrock:` Claude models, and `ChatOpenAI(..., base_url='https://openrouter.ai/api/v1')`. Before this, every step re-billed the whole prompt there (cache_read was always 0). Bedrock is covered by unit tests only and wasn't tested live (#6546, fixes #6543).
> PRs: https://github.com/browser-use/browser-use/pull/6540, https://github.com/browser-use/browser-use/pull/6546

### [1.0.8](https://github.com/browser-use/browser-use/releases/tag/1.0.8) — browser-use 1.0.8
<sub>2026-11-22 · 16d ago</sub>

> `pip install 'browser-use==1.0.8'`
> - The judge asks as one more turn of the run, so the provider reads the run from its cache instead of billing the trace again. It returns the same verdict fields, gotchas included (#6457).
> - No API key over SSH or on a headless machine: the run prints a link and a code to approve on any device, then continues (#6427).
> - DeepSeek and Qwen in thinking mode: when the model refuses the forced final call at the step limit, the agent asks again without forcing, so the run returns its answer (#6453).
> - `bu.type` never prints a password field's value (#6455).
> - `Browser(cdp_url=...)` attaches the one page already open instead of a new blank tab (#6456).
> …

### [1.0.8rc1](https://github.com/browser-use/browser-use/releases/tag/1.0.8rc1) — 1.0.8rc1: release candidate for 1.0.8 _(pre-release)_
<sub>2026-11-20 · 17d ago</sub>

> `pip install 'browser-use==1.0.8rc1'`
> - The judge asks as one more turn of the run, so the provider reads the run from its cache instead of billing the trace again. It returns the same verdict fields, gotchas included (#6457).
> - No API key over SSH or on a headless machine: the run prints a link and a code to approve on any device, then continues (#6427).
> - DeepSeek and Qwen in thinking mode: when the model refuses the forced final call at the step limit, the agent asks again without forcing, so the run returns its answer (#6453).
> - `bu.type` never prints a password field's value (#6455).
> - `Browser(cdp_url=...)` attaches the one page already open instead of a new blank tab (#6456).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [tests: cut the macOS critical path by removing fixed 15-35 s waits (#…](https://github.com/browser-use/browser-use/commit/51b3cf3062e88fb3aec5223ef8ec6e47bf58dac9) | gregpr07 |
| 2026-12-07 | [Merge branch 'main' into ci/faster-critical-path](https://github.com/browser-use/browser-use/commit/5b215ab91bb948bc241b84b6aa4b97ac7c80c245) | gregpr07 |
| 2026-12-06 | [Scrub Browser Use keys, CDP tokens, webhook secrets and JWTs from eve…](https://github.com/browser-use/browser-use/commit/30dffbb9285e7bd8d2c81698d8a4712d5953ada5) | reformedot |
| 2026-12-06 | [Merge branch 'main' into posthog-secret-scrub](https://github.com/browser-use/browser-use/commit/db63bb2f0600f56aa497d976eec76314ab483ea1) | reformedot |
| 2026-12-06 | [Merge remote-tracking branch 'origin/main' into ci/faster-critical-path](https://github.com/browser-use/browser-use/commit/2c04824a6181b6284326eaed2c5e0980f9d7700e) | gregpr07 |
| 2026-12-06 | [Test a key form inside a JWT header](https://github.com/browser-use/browser-use/commit/d7495f49094fce8a304115a47a1c14619c082e75) | reformedot |
| 2026-12-06 | [Merge key and JWT ranges in one scan](https://github.com/browser-use/browser-use/commit/2d69cb4d7605cdf743427408085b6c2f167fa100) | reformedot |
| 2026-12-06 | [Replace keys before the JWT scan](https://github.com/browser-use/browser-use/commit/11919bda4a61561b55f2250ba528ffaa8b1b9e0b) | reformedot |
| 2026-12-06 | [rotate_proxy: read the browser id from zoned CDP hosts (#6625)](https://github.com/browser-use/browser-use/commit/14ea9cad606e5f43a5cab3f3e1cb0e96c5fd7f49) | sarath-menon |
| 2026-12-05 | [Find a JWT that follows a dotted prefix](https://github.com/browser-use/browser-use/commit/5b58a6a461ceea99b41575d4963f30b96110be1a) | reformedot |

[See all commits ↗](https://github.com/browser-use/browser-use/commits)

## ⬇️ Get it

```bash
git clone https://github.com/browser-use/browser-use.git
```
