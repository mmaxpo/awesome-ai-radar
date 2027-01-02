# microsoft/playwright-python

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/microsoft/playwright-python)

> Python version of the Playwright testing and automation library.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 📄 Documents, OCR & web data |
| **Project** | — |
| **Why it's worth a look** | Browser automation for Python (scraping, testing, agents) |
| **Added** | 2026-11-11 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 15.2k |
| 🍴 **Forks** | 1.3k |
| 🐞 **Open issues + PRs** | [2](https://github.com/microsoft/playwright-python/issues) |
| 💻 **Languages** | Python 92% · HTML 4% · JavaScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `playwright` `chromium` `firefox` `webkit` |
| 🕒 **Last activity** | 2027-01-01 (today) |
| 📅 **Created** | 2020-07-01 |
| 📦 **Latest release** | [v1.66.1](https://github.com/microsoft/playwright-python/releases/tag/v1.66.1) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 17.1 MB |
| 🌐 **Website** | https://playwright.dev/python/ |

## 📦 Recent releases

### [v1.66.1](https://github.com/microsoft/playwright-python/releases/tag/v1.66.1)
<sub>2026-12-18 · 14d ago</sub>

> **Highlights**
> The bundled Node.js of the Python driver is updated from 26.15.0 to 26.15.1.
> **Browser Versions**
> - Chromium 161.0.8219.4
> - Mozilla Firefox 162.0.1

### [v1.66.0](https://github.com/microsoft/playwright-python/releases/tag/v1.66.0)
<sub>2026-12-10 · 22d ago</sub>

> **🔌 Connect to a browser profile**
> [`browser_type.connect_over_cdp()`](https://playwright.dev/python/docs/api/class-browsertype#browser-type-connect-over-cdp) now accepts `extension://` URLs to connect through the [Playwright Extension](https://chromewebstore.google.com/detail/playwright-extension/mmlmfjhmonkocbjadbfplnigmagldckm). The browser opens the extension's connect page, where you select the tabs to share:
> ```python
> browser = playwright.chromium.connect_over_cdp("extension://chrome", timeout=120_000)
> context = browser.contexts[0]
> print([page.url for page in context.pages])
> …

### [v1.65.3](https://github.com/microsoft/playwright-python/releases/tag/v1.65.3)
<sub>2026-12-01 · 1mo ago</sub>

> **Highlights**
> https://github.com/microsoft/playwright/pull/44468 - chore(deps): bump dependencies with advisories
> Updated the driver's bundled `cross-spawn` dependency from `7.0.6` to `7.1.0` to address a security advisory.
> Updated bundled Node.js from `26.13.1` to `26.14.0`.

### [v1.65.2](https://github.com/microsoft/playwright-python/releases/tag/v1.65.2)
<sub>2026-11-14 · 1mo ago</sub>

> **Highlights**
> https://github.com/microsoft/playwright/pull/44098 - browser(chromium): roll to r1255, v159.0.8154.6
> **Browser Versions**
> - Chromium 159.0.8154.6

### [v1.65.1](https://github.com/microsoft/playwright-python/releases/tag/v1.65.1)
<sub>2026-11-11 · 1mo ago</sub>

> **Highlights**
> https://github.com/microsoft/playwright-python/pull/3337 - chore: roll Node.js to 26.13.1
> https://github.com/microsoft/playwright-python/pull/3331 - devops(docker): install libatomic1 for the Node.js binary of the driver
> https://github.com/microsoft/playwright-python/pull/3336 - fix(docker): upgrade base image packages during the build
> The bundled Node.js 26.13.1 is a [security release](https://github.com/nodejs/node/releases/tag/v26.13.1) with fixes in `tls`, `http`, `https` and `http2`. The driver uses Node.js for its own network connections, for example `connect_over_cdp` to a `wss://` endpoint.
> The Docker images now include `libatomic1`, which the Node.js binary of the driver needs, and the latest security updates of the Ubuntu packages.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2027-01-01 | [fix(tests): honor launch options in CDP session close test (#3462)](https://github.com/microsoft/playwright-python/commit/1c7c04882fd97b936fa8ca831a378e526204dc87) | microsoft-playwright-automation[bot] |
| 2027-01-01 | [chore: roll Playwright to 1.67.0-next (caf60ae7e9) (#3460)](https://github.com/microsoft/playwright-python/commit/2a4e440f4b30183ab04e4c85ed29d72e2f9e1086) | microsoft-playwright-automation[bot] |
| 2026-12-31 | [build(deps): bump the actions group with 2 updates (#3458)](https://github.com/microsoft/playwright-python/commit/3c0185426a1892c06dd6c9b2b7235f0bf173656a) | dependabot[bot] |
| 2026-12-31 | [build(deps): bump types-pyyaml from 6.0.12.20261217 to 6.0.12.2026122…](https://github.com/microsoft/playwright-python/commit/db3c7cb1de95b8003ecf8b6cf1c62369c7438bda) | dependabot[bot] |
| 2026-12-30 | [fix(asyncio): bound task-boundary waits on busy event loops (#3453)](https://github.com/microsoft/playwright-python/commit/2656b936674aa8cf0dfbd81efab33d64811cf620) | microsoft-playwright-automation[bot] |
| 2026-12-29 | [fix(driver): preserve the cause of driver crashes (#3454)](https://github.com/microsoft/playwright-python/commit/d14aecd679f55a2534c04566fbd982194084d428) | microsoft-playwright-automation[bot] |
| 2026-12-29 | [fix(route): cache resolved glob patterns (#3455)](https://github.com/microsoft/playwright-python/commit/4520f426b0de4420cdaeec6074b1fd85fd3631e4) | microsoft-playwright-automation[bot] |
| 2026-12-28 | [chore: roll Playwright to 1.67.0-next (854ed01775) (#3446)](https://github.com/microsoft/playwright-python/commit/293a36f84b56230a461fac18b9dd124ef2dbada1) | microsoft-playwright-automation[bot] |
| 2026-12-26 | [chore: roll Playwright to 1.67.0-next (d1e04e6a12) (#3445)](https://github.com/microsoft/playwright-python/commit/6990114dc5b88fb0968d8f5b2743a241d22ce34d) | microsoft-playwright-automation[bot] |
| 2026-12-24 | [build(deps): bump types-pyyaml from 6.0.12.20261206 to 6.0.12.2026121…](https://github.com/microsoft/playwright-python/commit/cea79a3a9c87bbdb2e71936fdae3d73921375ecb) | dependabot[bot] |

[See all commits ↗](https://github.com/microsoft/playwright-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/microsoft/playwright-python.git
```
