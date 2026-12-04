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
| 🐞 **Open issues + PRs** | [1](https://github.com/microsoft/playwright-python/issues) |
| 💻 **Languages** | Python 92% · HTML 4% · JavaScript 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `playwright` `chromium` `firefox` `webkit` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2020-07-01 |
| 📦 **Latest release** | [v1.65.3](https://github.com/microsoft/playwright-python/releases/tag/v1.65.3) — 2026-12-01 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 17.1 MB |
| 🌐 **Website** | https://playwright.dev/python/ |

## 📦 Recent releases

### [v1.65.3](https://github.com/microsoft/playwright-python/releases/tag/v1.65.3)
<sub>2026-12-01 · 2d ago</sub>

> **Highlights**
> https://github.com/microsoft/playwright/pull/44468 - chore(deps): bump dependencies with advisories
> Updated the driver's bundled `cross-spawn` dependency from `7.0.6` to `7.1.0` to address a security advisory.
> Updated bundled Node.js from `26.13.1` to `26.14.0`.

### [v1.65.2](https://github.com/microsoft/playwright-python/releases/tag/v1.65.2)
<sub>2026-11-14 · 20d ago</sub>

> **Highlights**
> https://github.com/microsoft/playwright/pull/44098 - browser(chromium): roll to r1255, v159.0.8154.6
> **Browser Versions**
> - Chromium 159.0.8154.6

### [v1.65.1](https://github.com/microsoft/playwright-python/releases/tag/v1.65.1)
<sub>2026-11-11 · 22d ago</sub>

> **Highlights**
> https://github.com/microsoft/playwright-python/pull/3337 - chore: roll Node.js to 26.13.1
> https://github.com/microsoft/playwright-python/pull/3331 - devops(docker): install libatomic1 for the Node.js binary of the driver
> https://github.com/microsoft/playwright-python/pull/3336 - fix(docker): upgrade base image packages during the build
> The bundled Node.js 26.13.1 is a [security release](https://github.com/nodejs/node/releases/tag/v26.13.1) with fixes in `tls`, `http`, `https` and `http2`. The driver uses Node.js for its own network connections, for example `connect_over_cdp` to a `wss://` endpoint.
> The Docker images now include `libatomic1`, which the Node.js binary of the driver needs, and the latest security updates of the Ubuntu packages.
> …

### [v1.65.0](https://github.com/microsoft/playwright-python/releases/tag/v1.65.0)
<sub>2026-11-09 · 24d ago</sub>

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
| 2026-12-04 | [chore: roll Playwright to 1.66.0-next (469ba81b64) (#3394)](https://github.com/microsoft/playwright-python/commit/24c92c3a401d432e146bd68488790e20412bdd88) | microsoft-playwright-automation[bot] |
| 2026-12-04 | [build(deps): bump types-pyyaml from 6.0.12.20261111 to 6.0.12.2026112…](https://github.com/microsoft/playwright-python/commit/d8638252c978ac2fd66cbd0ee1c81fca724c77ca) | dependabot[bot] |
| 2026-12-04 | [build(deps): bump pyyaml from 6.0.3 to 6.0.4 (#3396)](https://github.com/microsoft/playwright-python/commit/ab309b9b083efc68eaf97654a8b62ab00a51af93) | dependabot[bot] |
| 2026-11-30 | [fix(serialization): explain unrepresentable JavaScript dates (#3386)](https://github.com/microsoft/playwright-python/commit/dac790d8533c819a6fba44438999c4e067aea32d) | microsoft-playwright-automation[bot] |
| 2026-11-30 | [chore: roll Playwright to 1.66.0-next (a804c19356) (#3387)](https://github.com/microsoft/playwright-python/commit/88b6b1fc6daee7ad5fad17e38c090933ecc12bc9) | microsoft-playwright-automation[bot] |
| 2026-11-27 | [build(deps): bump the actions group with 2 updates (#3383)](https://github.com/microsoft/playwright-python/commit/d0d2bce89c2ac5d4578b4de6631f0e3707b3e866) | dependabot[bot] |
| 2026-11-27 | [fix(waiter): propagate async predicate cancellation (#3381)](https://github.com/microsoft/playwright-python/commit/412f2b2d736c46d0702014e11dedfa203c1e8a75) | microsoft-playwright-automation[bot] |
| 2026-11-25 | [chore: roll Playwright to 1.66.0-next (b0e0b7b555) (#3373)](https://github.com/microsoft/playwright-python/commit/f31e7025d36bebc4b55c2e94f97f26ac92e13067) | microsoft-playwright-automation[bot] |
| 2026-11-24 | [fix(events): preserve pytest outcomes without closing the connection …](https://github.com/microsoft/playwright-python/commit/8b452510884008b70c099a32089d4501c90c721f) | microsoft-playwright-automation[bot] |
| 2026-11-23 | [chore: roll Playwright to 1.66.0-next (049226728d) (#3365)](https://github.com/microsoft/playwright-python/commit/c830b5f852afd4a0c036b69443544875c7249fa7) | microsoft-playwright-automation[bot] |

[See all commits ↗](https://github.com/microsoft/playwright-python/commits)

## ⬇️ Get it

```bash
git clone https://github.com/microsoft/playwright-python.git
```
