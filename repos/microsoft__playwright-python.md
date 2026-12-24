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
| 🐞 **Open issues + PRs** | [4](https://github.com/microsoft/playwright-python/issues) |
| 💻 **Languages** | Python 92% · HTML 4% · JavaScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `playwright` `chromium` `firefox` `webkit` |
| 🕒 **Last activity** | 2026-12-24 (today) |
| 📅 **Created** | 2020-07-01 |
| 📦 **Latest release** | [v1.66.1](https://github.com/microsoft/playwright-python/releases/tag/v1.66.1) — 2026-12-18 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 16.1 MB |
| 🌐 **Website** | https://playwright.dev/python/ |

## 📦 Recent releases

### [v1.66.1](https://github.com/microsoft/playwright-python/releases/tag/v1.66.1)
<sub>2026-12-18 · 5d ago</sub>

> **Highlights**
> The bundled Node.js of the Python driver is updated from 26.15.0 to 26.15.1.
> **Browser Versions**
> - Chromium 161.0.8219.4
> - Mozilla Firefox 162.0.1

### [v1.66.0](https://github.com/microsoft/playwright-python/releases/tag/v1.66.0)
<sub>2026-12-10 · 13d ago</sub>

> **🔌 Connect to a browser profile**
> [`browser_type.connect_over_cdp()`](https://playwright.dev/python/docs/api/class-browsertype#browser-type-connect-over-cdp) now accepts `extension://` URLs to connect through the [Playwright Extension](https://chromewebstore.google.com/detail/playwright-extension/mmlmfjhmonkocbjadbfplnigmagldckm). The browser opens the extension's connect page, where you select the tabs to share:
> ```python
> browser = playwright.chromium.connect_over_cdp("extension://chrome", timeout=120_000)
> context = browser.contexts[0]
> print([page.url for page in context.pages])
> …

### [v1.65.3](https://github.com/microsoft/playwright-python/releases/tag/v1.65.3)
<sub>2026-12-01 · 22d ago</sub>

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
| 2026-12-24 | [chore: roll Playwright to 1.67.0-next (fc76d16676) (#3438)](https://github.com/microsoft/playwright-python/commit/143f9542b9c42c72944b62b91cfb726247c2d4d8) | microsoft-playwright-automation[bot] |
| 2026-12-21 | [chore: roll Playwright to 1.67.0-next (f0397b3733) (#3437)](https://github.com/microsoft/playwright-python/commit/8c29501ba6a16364189f8e0148eeef1e7aa443d8) | microsoft-playwright-automation[bot] |
| 2026-12-20 | [docs(contributing): document macOS test commands (#3436)](https://github.com/microsoft/playwright-python/commit/aed036309e6c43aba1c5312cf7c9694e1c1eda50) | microsoft-playwright-automation[bot] |
| 2026-12-19 | [fix(tests): check connection refusal portably on Windows (#3434)](https://github.com/microsoft/playwright-python/commit/a57627af87f3632c9bafdcd90df160b332a1822b) | microsoft-playwright-automation[bot] |
| 2026-12-18 | [chore: roll Playwright to 1.67.0-next (41a99d723a) (#3432)](https://github.com/microsoft/playwright-python/commit/9b0b5b15cff05f5926decff8185e38cbaa69d5fe) | microsoft-playwright-automation[bot] |
| 2026-12-17 | [devops(ci): use 6 pytest workers on 12-core macos-15-large runner (#3…](https://github.com/microsoft/playwright-python/commit/5c918c04b8ddef247f33442850200c1fc545401e) | JaviCKP |
| 2026-12-17 | [build(deps): bump types-pyyaml from 6.0.12.20261122 to 6.0.12.2026120…](https://github.com/microsoft/playwright-python/commit/f14d0f15a52f71e596403ddf8fefd06fab88a7ce) | dependabot[bot] |
| 2026-12-16 | [chore: roll Playwright to 1.67.0-next (bc164873ac) (#3427)](https://github.com/microsoft/playwright-python/commit/d972ba18895533dc67e59fc271ab653a17dbfb73) | microsoft-playwright-automation[bot] |
| 2026-12-14 | [chore: roll Playwright to 1.67.0-next (dcbcc87049) (#3426)](https://github.com/microsoft/playwright-python/commit/8473978e6b031c94b8b969933c1ad61a1cb42f39) | microsoft-playwright-automation[bot] |
| 2026-12-11 | [chore: roll Playwright to 1.67.0-next (38e4388dba) (#3424)](https://github.com/microsoft/playwright-python/commit/dc81b559473a5157c396b8490d3ab92b301cdc1d) | microsoft-playwright-automation[bot] |

[See all commits ↗](https://github.com/microsoft/playwright-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/microsoft/playwright-python.git
```
