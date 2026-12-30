# browser-use/browser-use

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/browser-use/browser-use)

> Stealth browser infrastructure for AI agents.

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
| ⭐ **Stars** | 124.7k |
| 🍴 **Forks** | 14.0k |
| 🐞 **Open issues + PRs** | [543](https://github.com/browser-use/browser-use/issues) |
| 💻 **Languages** | Python 99% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `llm` `ai-agents` `ai-tools` `browser-automation` `python` `browser-use` `playwright` `browser-agent` `cdp` `cloud-browser` `computer-use` `headless-browser` `mcp` `remote-browser` `stealth-browser` `web-automation` `web-scraping` `browser-infrastructure` |
| 🕒 **Last activity** | 2026-12-28 (yesterday) |
| 📅 **Created** | 2024-10-31 |
| 📦 **Latest release** | [1.0.12](https://github.com/browser-use/browser-use/releases/tag/1.0.12) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 43.5 MB |
| 🌐 **Website** | https://browser-use.com |

## 📦 Recent releases

### [1.0.12](https://github.com/browser-use/browser-use/releases/tag/1.0.12)
<sub>2026-12-08 · 21d ago</sub>

> **Stealth browser infrastructure for AI agents.**
> - The action highlight is drawn with the DevTools overlay, not an element injected into the page: pages and their scripts never see it (#6611).
> - browser-harness 0.1.16: CLI usage events carry sizes only, background-tab screenshots on cloud browsers, opt-in CDP deny list.
> - Bedrock strict-tool fix for OpenRouter models (#6600).
> - README, PyPI summary and MCP registry lead with the new positioning.
> Install: `pip install 'browser-use==1.0.12'`

### [1.0.11](https://github.com/browser-use/browser-use/releases/tag/1.0.11)
<sub>2026-12-02 · 27d ago</sub>

> **What's Changed**
> * Use browser-harness 0.1.14: captcha in CLI and MCP by @gregpr07 in https://github.com/browser-use/browser-use/pull/6434
> * One Browser Use: --mcp is browser_exec, captcha events in CLI and MCP by @gregpr07 in https://github.com/browser-use/browser-use/pull/6419
> * One CLI: use harness page_info/http_get/telemetry when available by @gregpr07 in https://github.com/browser-use/browser-use/pull/6428
> * release 1.0.11: browser-harness 0.1.14 (captcha in CLI and MCP) by @sarath-menon in https://github.com/browser-use/browser-use/pull/6594
> **Full Changelog**: https://github.com/browser-use/browser-use/compare/1.0.10...1.0.11

### [1.0.10](https://github.com/browser-use/browser-use/releases/tag/1.0.10) — browser-use 1.0.10
<sub>2026-11-30 · 1mo ago</sub>

> `pip install 'browser-use==1.0.10'`
> - Security: `pillow==13.0.0` (was 12.3.0). It fixes the open Pillow advisories.
> - `browser-harness==0.1.13.1` (was 0.1.13): the same code with the `pillow==13.0.0` pin.
> No source change.

### [1.0.9](https://github.com/browser-use/browser-use/releases/tag/1.0.9) — browser-use 1.0.9
<sub>2026-11-26 · 1mo ago</sub>

> `pip install 'browser-use==1.0.9'`
> - `rotate_proxy(country=None)`: the same Browser Use cloud browser gets a new exit IP, and its tabs, cookies and logins stay. It works over the browser's own connection with no API key; the API is only a fallback. The agent is pointed to it only when a page is a block for its IP, at most once per site. For a site that serves one country (.ru, .de, .co.uk, .kr), it's told to use an exit in that country. On 11 sites that block cloud browsers, the pass rate went from 48% to 62% (#6537, #6540).
> - `rotate_proxy()` now fails clearly when the cloud reports no new exit IP. A `Browser(cdp_url=...)` on any browser-use.com host counts as a cloud browser (#6540).
> - Claude prompt caching now works on every route: `openrouter:anthropic/...`, `bedrock:` Claude models, and `ChatOpenAI(..., base_url='https://openrouter.ai/api/v1')`. Before this, every step re-billed the whole prompt there (cache_read was always 0). Bedrock is covered by unit tests only and wasn't tested live (#6546, fixes #6543).
> PRs: https://github.com/browser-use/browser-use/pull/6540, https://github.com/browser-use/browser-use/pull/6546

### [1.0.8](https://github.com/browser-use/browser-use/releases/tag/1.0.8) — browser-use 1.0.8
<sub>2026-11-22 · 1mo ago</sub>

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
| 2026-12-26 | [Cloud skill: one short V4 file (#6829)](https://github.com/browser-use/browser-use/commit/fb2d8d0d31b2ad1203c291c9f304a53e833d360f) | gregpr07 |
| 2026-12-26 | [Merge branch 'main' into gregpr07/cloud-skill-for-agents](https://github.com/browser-use/browser-use/commit/700160841ddb769c069ca14968212732babbd34f) | gregpr07 |
| 2026-12-26 | [README and CLOUD.md: correct outdated facts (#6831)](https://github.com/browser-use/browser-use/commit/ffa42093dc4958dd8f09c37e4df7603c7f31e697) | gregpr07 |
| 2026-12-26 | [Cloud skill: restore trigger words in the description](https://github.com/browser-use/browser-use/commit/9564067a49c9a9d4eac04aa696825c7f9bf11e43) | gregpr07 |
| 2026-12-26 | [Merge branch 'main' into gregpr07/readme-cloud-facts](https://github.com/browser-use/browser-use/commit/4bdf80d7e31f803cf32769b85aee2a817c2ed56a) | gregpr07 |
| 2026-12-26 | [Cloud skill: keep the key on the server](https://github.com/browser-use/browser-use/commit/c9715719313d88b45f933b7683855dec4ca12433) | gregpr07 |
| 2026-12-26 | [x402 skill: the npm package is browser-use-sdk (#6830)](https://github.com/browser-use/browser-use/commit/17458e58014305fac326c70c4bec428dfe7713d7) | gregpr07 |
| 2026-12-26 | [CLOUD.md: Enterprise can run it on-prem](https://github.com/browser-use/browser-use/commit/518e8de27df3bf25f05bd05db94661fbc2591a9a) | gregpr07 |
| 2026-12-26 | [Cloud skill: hide the CDP secret on failure, state the TypeScript uni…](https://github.com/browser-use/browser-use/commit/08b22844da80dc37d658515ea7ce84dd198d9f98) | gregpr07 |
| 2026-12-26 | [x402 skill: the npm package is browser-use-sdk](https://github.com/browser-use/browser-use/commit/7ca7aac39895087ca1d88821a0e93e4b7d5cc81a) | gregpr07 |

[See all commits ↗](https://github.com/browser-use/browser-use/commits)

## ⬇️ Get it

```bash
git clone https://github.com/browser-use/browser-use.git
```
