# browser-use/browser-use

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/browser-use/browser-use)

> Stealth browser infrastructure for AI agents. 90.5% through bot walls on Stealth Bench V2, #1 of 7.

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
| ⭐ **Stars** | 123.2k |
| 🍴 **Forks** | 13.8k |
| 🐞 **Open issues + PRs** | [577](https://github.com/browser-use/browser-use/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `ai-agents` `ai-tools` `browser-automation` `python` `browser-use` `playwright` `browser-agent` `cdp` `cloud-browser` `computer-use` `headless-browser` `mcp` `remote-browser` `stealth-browser` `web-automation` `web-scraping` `browser-infrastructure` |
| 🕒 **Last activity** | 2026-12-09 (yesterday) |
| 📅 **Created** | 2024-10-31 |
| 📦 **Latest release** | [1.0.12](https://github.com/browser-use/browser-use/releases/tag/1.0.12) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 43.2 MB |
| 🌐 **Website** | https://browser-use.com |

## 📦 Recent releases

### [1.0.12](https://github.com/browser-use/browser-use/releases/tag/1.0.12)
<sub>2026-12-08 · yesterday</sub>

> **Stealth browser infrastructure for AI agents.**
> - The action highlight is drawn with the DevTools overlay, not an element injected into the page: pages and their scripts never see it (#6611).
> - browser-harness 0.1.16: CLI usage events carry sizes only, background-tab screenshots on cloud browsers, opt-in CDP deny list.
> - Bedrock strict-tool fix for OpenRouter models (#6600).
> - README, PyPI summary and MCP registry lead with the new positioning.
> Install: `pip install 'browser-use==1.0.12'`

### [1.0.11](https://github.com/browser-use/browser-use/releases/tag/1.0.11)
<sub>2026-12-02 · 8d ago</sub>

> **What's Changed**
> * Use browser-harness 0.1.14: captcha in CLI and MCP by @gregpr07 in https://github.com/browser-use/browser-use/pull/6434
> * One Browser Use: --mcp is browser_exec, captcha events in CLI and MCP by @gregpr07 in https://github.com/browser-use/browser-use/pull/6419
> * One CLI: use harness page_info/http_get/telemetry when available by @gregpr07 in https://github.com/browser-use/browser-use/pull/6428
> * release 1.0.11: browser-harness 0.1.14 (captcha in CLI and MCP) by @sarath-menon in https://github.com/browser-use/browser-use/pull/6594
> **Full Changelog**: https://github.com/browser-use/browser-use/compare/1.0.10...1.0.11

### [1.0.10](https://github.com/browser-use/browser-use/releases/tag/1.0.10) — browser-use 1.0.10
<sub>2026-11-30 · 10d ago</sub>

> `pip install 'browser-use==1.0.10'`
> - Security: `pillow==13.0.0` (was 12.3.0). It fixes the open Pillow advisories.
> - `browser-harness==0.1.13.1` (was 0.1.13): the same code with the `pillow==13.0.0` pin.
> No source change.

### [1.0.9](https://github.com/browser-use/browser-use/releases/tag/1.0.9) — browser-use 1.0.9
<sub>2026-11-26 · 13d ago</sub>

> `pip install 'browser-use==1.0.9'`
> - `rotate_proxy(country=None)`: the same Browser Use cloud browser gets a new exit IP, and its tabs, cookies and logins stay. It works over the browser's own connection with no API key; the API is only a fallback. The agent is pointed to it only when a page is a block for its IP, at most once per site. For a site that serves one country (.ru, .de, .co.uk, .kr), it's told to use an exit in that country. On 11 sites that block cloud browsers, the pass rate went from 48% to 62% (#6537, #6540).
> - `rotate_proxy()` now fails clearly when the cloud reports no new exit IP. A `Browser(cdp_url=...)` on any browser-use.com host counts as a cloud browser (#6540).
> - Claude prompt caching now works on every route: `openrouter:anthropic/...`, `bedrock:` Claude models, and `ChatOpenAI(..., base_url='https://openrouter.ai/api/v1')`. Before this, every step re-billed the whole prompt there (cache_read was always 0). Bedrock is covered by unit tests only and wasn't tested live (#6546, fixes #6543).
> PRs: https://github.com/browser-use/browser-use/pull/6540, https://github.com/browser-use/browser-use/pull/6546

### [1.0.8](https://github.com/browser-use/browser-use/releases/tag/1.0.8) — browser-use 1.0.8
<sub>2026-11-22 · 18d ago</sub>

> `pip install 'browser-use==1.0.8'`
> - The judge asks as one more turn of the run, so the provider reads the run from its cache instead of billing the trace again. It returns the same verdict fields, gotchas included (#6457).
> - No API key over SSH or on a headless machine: the run prints a link and a code to approve on any device, then continues (#6427).
> - DeepSeek and Qwen in thinking mode: when the model refuses the forced final call at the step limit, the agent asks again without forcing, so the run returns its answer (#6453).
> - `bu.type` never prints a password field's value (#6455).
> - `Browser(cdp_url=...)` attaches the one page already open instead of a new blank tab (#6456).
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [Telemetry timing tests: 6x bound on Windows CI (#6664)](https://github.com/browser-use/browser-use/commit/8e6a1c11b8f869f066a8331f6c53975480946aee) | gregpr07 |
| 2026-12-09 | [Telemetry tests: stretch wall-time bounds 6x on Windows CI](https://github.com/browser-use/browser-use/commit/37f73330d939fa1e4cb6d2724ce0a2f099005f0a) | gregpr07 |
| 2026-12-09 | [Fix 2 flaky telemetry timing tests on macOS CI (#6662)](https://github.com/browser-use/browser-use/commit/c3bc0348cef9ad6b35f1c0f70cd1bf378a076c75) | gregpr07 |
| 2026-12-09 | [Telemetry tests: stretch wall-time bounds on CI, check the listing it…](https://github.com/browser-use/browser-use/commit/9e641d37b48bdc77467d9a44cd8fc6c866fc96c2) | gregpr07 |
| 2026-12-09 | [README: Dec 8 stealth benchmark numbers (#6658)](https://github.com/browser-use/browser-use/commit/8ced75f8f0816c9ffdada6ac51840b038bc2d0b2) | gregpr07 |
| 2026-12-09 | [README: Dec 8 stealth numbers](https://github.com/browser-use/browser-use/commit/7545800e92720406fb99413428fe3c4ae618ee81) | gregpr07 |
| 2026-12-09 | [Ask agent feedback what else they tried or compared us to (#6657)](https://github.com/browser-use/browser-use/commit/b06add34c9357f46d63140fbe0b1e296717b026a) | gregpr07 |
| 2026-12-09 | [Ask agent feedback what else they tried or compared us to](https://github.com/browser-use/browser-use/commit/7d7ab726c81699237ecfebb0481ada5496ce65e3) | gregpr07 |
| 2026-12-08 | [1.0.12: hidden action highlight, browser-harness 0.1.16 (#6653)](https://github.com/browser-use/browser-use/commit/6cc0b70b6d20d43d41d20fd9c30e4e4888c78feb) | gregpr07 |
| 2026-12-08 | [Positioning copy from #6654: README, PyPI summary, MCP registry descr…](https://github.com/browser-use/browser-use/commit/524175230e917da59c85862817b9a713a1c36d37) | gregpr07 |

[See all commits ↗](https://github.com/browser-use/browser-use/commits)

## ⬇️ Get it

```bash
git clone https://github.com/browser-use/browser-use.git
```
