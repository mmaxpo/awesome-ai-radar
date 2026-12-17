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
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2020-07-01 |
| 📦 **Latest release** | [v1.66.0](https://github.com/microsoft/playwright-python/releases/tag/v1.66.0) — 2026-12-10 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 17.3 MB |
| 🌐 **Website** | https://playwright.dev/python/ |

## 📦 Recent releases

### [v1.66.0](https://github.com/microsoft/playwright-python/releases/tag/v1.66.0)
<sub>2026-12-10 · 6d ago</sub>

> **🔌 Connect to a browser profile**
> [`browser_type.connect_over_cdp()`](https://playwright.dev/python/docs/api/class-browsertype#browser-type-connect-over-cdp) now accepts `extension://` URLs to connect through the [Playwright Extension](https://chromewebstore.google.com/detail/playwright-extension/mmlmfjhmonkocbjadbfplnigmagldckm). The browser opens the extension's connect page, where you select the tabs to share:
> ```python
> browser = playwright.chromium.connect_over_cdp("extension://chrome", timeout=120_000)
> context = browser.contexts[0]
> print([page.url for page in context.pages])
> …

### [v1.65.3](https://github.com/microsoft/playwright-python/releases/tag/v1.65.3)
<sub>2026-12-01 · 15d ago</sub>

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

### [v1.65.0](https://github.com/microsoft/playwright-python/releases/tag/v1.65.0)
<sub>2026-11-09 · 1mo ago</sub>

> **🧾 Locator code in Python**
> A locator from [locator.normalize()](https://playwright.dev/python/docs/api/class-locator#locator-normalize) now converts to a string as Python code. Use it with [page.get_by_ref()](https://playwright.dev/python/docs/api/class-page#page-get-by-ref) to turn an element that an agent picks from a [page.aria_snapshot()](https://playwright.dev/python/docs/api/class-page#page-aria-snapshot) in the `"ai"` mode into code for your test:
> ```python
> normalized = page.get_by_ref("e2").normalize()
> print(str(normalized))
> **get_by_role("button", name="Submit")**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [chore: roll Playwright to 1.67.0-next (bc164873ac) (#3427)](https://github.com/microsoft/playwright-python/commit/d972ba18895533dc67e59fc271ab653a17dbfb73) | microsoft-playwright-automation[bot] |
| 2026-12-14 | [chore: roll Playwright to 1.67.0-next (dcbcc87049) (#3426)](https://github.com/microsoft/playwright-python/commit/8473978e6b031c94b8b969933c1ad61a1cb42f39) | microsoft-playwright-automation[bot] |
| 2026-12-11 | [chore: roll Playwright to 1.67.0-next (38e4388dba) (#3424)](https://github.com/microsoft/playwright-python/commit/dc81b559473a5157c396b8490d3ab92b301cdc1d) | microsoft-playwright-automation[bot] |
| 2026-12-10 | [devops(ci): add the "Manual: prepare release draft" workflow (#3422)](https://github.com/microsoft/playwright-python/commit/2b433da89f67bbf3bf2ace91978cc887ef37ff0e) | pavelfeldman |
| 2026-12-10 | [chore: roll Playwright to 1.66.0-next (29b1028174) (#3420)](https://github.com/microsoft/playwright-python/commit/a2785d8bf38de62982b122d597319b078bfce0d7) | microsoft-playwright-automation[bot] |
| 2026-12-10 | [Revert "fix(fetch): send float params, form values and headers as Jav…](https://github.com/microsoft/playwright-python/commit/de92c327648acb34814f7df6332a503d520e65af) | pavelfeldman |
| 2026-12-10 | [build(deps): bump pyopenssl from 26.0.0 to 26.5.1 (#3417)](https://github.com/microsoft/playwright-python/commit/fb823e4bac250f2e3ce77c510db4a10e0716cb6a) | dependabot[bot] |
| 2026-12-10 | [build(deps): bump the actions group with 2 updates (#3418)](https://github.com/microsoft/playwright-python/commit/610d69a07781bc3d5abbd478b6a2a57731fbd6c3) | dependabot[bot] |
| 2026-12-10 | [fix(fetch): send float params, form values and headers as JavaScript …](https://github.com/microsoft/playwright-python/commit/f81ec669175ff0ca371ae3bf7fd2311a0cfea1ab) | jaduichirag |
| 2026-12-10 | [fix(gc): free the locals of the caller without the cyclic collector (…](https://github.com/microsoft/playwright-python/commit/7c141b8409216222ecf2fd02105e24e5dd8fa459) | pavelfeldman |

[See all commits ↗](https://github.com/microsoft/playwright-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/microsoft/playwright-python.git
```
