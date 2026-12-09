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
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2020-07-01 |
| 📦 **Latest release** | [v1.65.3](https://github.com/microsoft/playwright-python/releases/tag/v1.65.3) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 16.5 MB |
| 🌐 **Website** | https://playwright.dev/python/ |

## 📦 Recent releases

### [v1.65.3](https://github.com/microsoft/playwright-python/releases/tag/v1.65.3)
<sub>2026-12-01 · 7d ago</sub>

> **Highlights**
> https://github.com/microsoft/playwright/pull/44468 - chore(deps): bump dependencies with advisories
> Updated the driver's bundled `cross-spawn` dependency from `7.0.6` to `7.1.0` to address a security advisory.
> Updated bundled Node.js from `26.13.1` to `26.14.0`.

### [v1.65.2](https://github.com/microsoft/playwright-python/releases/tag/v1.65.2)
<sub>2026-11-14 · 25d ago</sub>

> **Highlights**
> https://github.com/microsoft/playwright/pull/44098 - browser(chromium): roll to r1255, v159.0.8154.6
> **Browser Versions**
> - Chromium 159.0.8154.6

### [v1.65.1](https://github.com/microsoft/playwright-python/releases/tag/v1.65.1)
<sub>2026-11-11 · 27d ago</sub>

> **Highlights**
> https://github.com/microsoft/playwright-python/pull/3337 - chore: roll Node.js to 26.13.1
> https://github.com/microsoft/playwright-python/pull/3331 - devops(docker): install libatomic1 for the Node.js binary of the driver
> https://github.com/microsoft/playwright-python/pull/3336 - fix(docker): upgrade base image packages during the build
> The bundled Node.js 26.13.1 is a [security release](https://github.com/nodejs/node/releases/tag/v26.13.1) with fixes in `tls`, `http`, `https` and `http2`. The driver uses Node.js for its own network connections, for example `connect_over_cdp` to a `wss://` endpoint.
> The Docker images now include `libatomic1`, which the Node.js binary of the driver needs, and the latest security updates of the Ubuntu packages.
> …

### [v1.65.0](https://github.com/microsoft/playwright-python/releases/tag/v1.65.0)
<sub>2026-11-09 · 29d ago</sub>

> **🧾 Locator code in Python**
> A locator from [locator.normalize()](https://playwright.dev/python/docs/api/class-locator#locator-normalize) now converts to a string as Python code. Use it with [page.get_by_ref()](https://playwright.dev/python/docs/api/class-page#page-get-by-ref) to turn an element that an agent picks from a [page.aria_snapshot()](https://playwright.dev/python/docs/api/class-page#page-aria-snapshot) in the `"ai"` mode into code for your test:
> ```python
> normalized = page.get_by_ref("e2").normalize()
> print(str(normalized))
> **get_by_role("button", name="Submit")**
> …

### [v1.64.1](https://github.com/microsoft/playwright-python/releases/tag/v1.64.1)
<sub>2026-10-22 · 1mo ago</sub>

> **Highlights**
> https://github.com/microsoft/playwright-python/pull/3283 - chore: roll Node.js to 24.22.1
> The bundled Node.js 24.22.1 is a security release that distrusts the compromised eMudhra intermediate CAs. The driver uses Node's CA store for its own TLS connections, for example `connect_over_cdp` to a `wss://` endpoint.
> **Browser Versions**
> - Chromium 156.0.8078.4
> - Mozilla Firefox 157.0
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-09 | [devops(ci): remove unused PWTEST_NO_WINDOW_MANAGER from test jobs (#3…](https://github.com/microsoft/playwright-python/commit/98c285acb15305e69bf75243daf7597fb4a3d124) | pavelfeldman |
| 2026-12-09 | [chore: roll Playwright to 1.66.0-next (01d957d001) (#3409)](https://github.com/microsoft/playwright-python/commit/38b2a03f94fe835adff2682bc8e167f20c041f8e) | microsoft-playwright-automation[bot] |
| 2026-12-08 | [fix(url): preserve IDNA joiners in route globs (#3404)](https://github.com/microsoft/playwright-python/commit/e3d4ecf9c3ebee05acc902f9fef56f98c197ae0e) | microsoft-playwright-automation[bot] |
| 2026-12-08 | [fix(regex): reject Python-only syntax before serialization (#3405)](https://github.com/microsoft/playwright-python/commit/c9861b7351b6bf42de48f60e9748f4f9b05189a0) | microsoft-playwright-automation[bot] |
| 2026-12-07 | [devops(ci): name workflows by their trigger (#3406)](https://github.com/microsoft/playwright-python/commit/dc292008b9c5b2dbff85fa4d45ab534d65803757) | pavelfeldman |
| 2026-12-07 | [chore: roll Playwright to 1.66.0-next (2cfa0bc677) (#3401)](https://github.com/microsoft/playwright-python/commit/237299e8c76a1f381b85d9b99b2911bc5b247b31) | microsoft-playwright-automation[bot] |
| 2026-12-04 | [chore: roll Playwright to 1.66.0-next (2b9f878491) (#3398)](https://github.com/microsoft/playwright-python/commit/49986f676bc7a3c4b81ac7fb6a627921154e2bad) | microsoft-playwright-automation[bot] |
| 2026-12-04 | [devops(ci): skip native maximize tests under bare Xvfb (#3400)](https://github.com/microsoft/playwright-python/commit/e8fff3a5070f17ef0d4c7bfc9b8cc1d1dce338bd) | dcrousso |
| 2026-12-04 | [chore: roll Playwright to 1.66.0-next (469ba81b64) (#3394)](https://github.com/microsoft/playwright-python/commit/24c92c3a401d432e146bd68488790e20412bdd88) | microsoft-playwright-automation[bot] |
| 2026-12-04 | [build(deps): bump types-pyyaml from 6.0.12.20261111 to 6.0.12.2026112…](https://github.com/microsoft/playwright-python/commit/d8638252c978ac2fd66cbd0ee1c81fca724c77ca) | dependabot[bot] |

[See all commits ↗](https://github.com/microsoft/playwright-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/microsoft/playwright-python.git
```
