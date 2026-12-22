# e2e-inc/e2e

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/e2e-inc/e2e)

> e2e (e2e.com) is an open source testing framework for web, mobile and desktop. Use precise locators, plain-language steps, or mix both in one test.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 💻 Coding agents & dev tools |
| **Project** | — |
| **Why it's worth a look** | End-to-end testing for agent-written code |
| **Added** | 2026-11-14 |

↪️ **Moved** — was `tester-army/e2e` · 🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 15.3k |
| 🍴 **Forks** | 896 |
| 🐞 **Open issues + PRs** | [202](https://github.com/e2e-inc/e2e/issues) |
| 💻 **Languages** | TypeScript 95% · Rust 3% |
| 📜 **License** | Apache-2.0 |
| 🏷 **Topics** | `e2e` `e2e-testing` `end-to-end-testing` `mobile` `mobile-testing` `playwright` `web` `ai-testing` `automation-testing` `qa` `test-automation` `testing` `testing-framework` `testing-tools` `ui-testing` `agentic-testing` |
| 🕒 **Last activity** | 2026-12-22 (today) |
| 📅 **Created** | 2026-07-22 |
| 📦 **Latest release** | [@e2e-dev/core@0.26.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/core%400.26.1) — 2026-12-02 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 175.6 MB |
| 🌐 **Website** | https://e2e.com |

## 📦 Recent releases

### [@e2e-dev/core@0.26.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/core%400.26.1)
<sub>2026-12-02 · 19d ago</sub>

> **Patch Changes**
> - [#2471](https://github.com/e2e-inc/e2e/pull/2471) [`e914d16`](https://github.com/e2e-inc/e2e/commit/e914d164b5af003848d5db232711f2fa002291ba) Thanks [@michal-e2e](https://github.com/michal-e2e)! - Replay now fills a `unique()` parameter from the correct path even when the path contains pipes, closing braces, or line breaks. Steps whose marked paths contain `|` or `}}`, or end in `}`, get a new cache key. Run once in `read-write` mode to record them again. Until then, `--strict-cache` runs those steps live.
> - [#2560](https://github.com/e2e-inc/e2e/pull/2560) [`a071cfe`](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) Thanks [@okwasniewski](https://github.com/okwasniewski)! - `@e2e-dev/core/engine` exports `isE2EError`, which recognises a runner error from any copy of `@e2e-dev/core`, so an engine carries no copy of the check.
> - [#2587](https://github.com/e2e-inc/e2e/pull/2587) [`1a484a7`](https://github.com/e2e-inc/e2e/commit/1a484a706dfd1485ba5c66d8cb70ce98184fc17b) Thanks [@madhusudanpatnaik](https://github.com/madhusudanpatnaik)! - A folder whose name starts with two dots, such as `..cache` or `..reports`, counts as inside its parent when the run checks `output` and `cache.dir`. A `cache.dir` under `<output>/results/..cache` is refused instead of accepted and then deleted with the results, and an `output` of `..reports` is accepted.
> - [#2563](https://github.com/e2e-inc/e2e/pull/2563) [`d1860bf`](https://github.com/e2e-inc/e2e/commit/d1860bf6098e38fbdd5c6416593d03fabef30497) Thanks [@okwasniewski](https://github.com/okwasniewski)! - A test whose timeout arrives while a step waits on the app, a `waitFor` for example, is reported as `timed-out` with the step cancelled. The engine call under the step ends at the test deadline too, and when it ended a moment ahead of the timeout the test was reported as `failed` with `operation timed out` instead. A `beforeAll` or `afterEach` hook and a fixture teardown report their own timeout the same way.

### [@e2e-dev/limrun@0.2.9](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/limrun%400.2.9)
<sub>2026-12-02 · 19d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

### [@e2e-dev/e2b@0.0.5](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/e2b%400.0.5)
<sub>2026-12-02 · 19d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

### [@e2e-dev/mobile@0.13.1](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/mobile%400.13.1)
<sub>2026-12-02 · 19d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.
> - [#2560](https://github.com/e2e-inc/e2e/pull/2560) [`a071cfe`](https://github.com/e2e-inc/e2e/commit/a071cfe91816486021083d34a173f517a007c558) Thanks [@okwasniewski](https://github.com/okwasniewski)! - A device provider whose `acquire` or `release` throws a `ConfigurationError` now fails the run with that error's code (for example `INVALID_CONFIG`, exit code 2) instead of `ENGINE_FAILURE` (exit code 3). The message still names the provider.

### [@e2e-dev/testmu@0.0.9](https://github.com/e2e-inc/e2e/releases/tag/%40e2e-dev/testmu%400.0.9)
<sub>2026-12-02 · 19d ago</sub>

> **Patch Changes**
> - [#2576](https://github.com/e2e-inc/e2e/pull/2576) [`990e0dc`](https://github.com/e2e-inc/e2e/commit/990e0dc38eadd20d3015d58b57b48c87eab7ede9) Thanks [@okwasniewski](https://github.com/okwasniewski)! - Bump agent-device, `@agent-device/revyl`, and `@agent-device/testmu` to 0.21.45. `@e2e-dev/e2b`, `@e2e-dev/limrun`, `@e2e-dev/revyl`, and `@e2e-dev/testmu` match their agent-device to the engine's, so they now need `@e2e-dev/mobile` 0.13.1 or newer, the first release that runs 0.21.45.

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-22 | [test(web): stop adopted iframe element tests from flaking (#3936)](https://github.com/e2e-inc/e2e/commit/2a78725b9cf17b2f9a0429dc1a20c49f13a0eb5f) | satya164 |
| 2026-12-22 | [refactor(core,e2e)!: move app config to engines and add server() serv…](https://github.com/e2e-inc/e2e/commit/ab421c95e2bc9cbdc1036ebe3be78a503b3c20bb) | okwasniewski |
| 2026-12-22 | [chore(deps): bump @opentelemetry/otlp-transformer from 0.302.0 to 0.3…](https://github.com/e2e-inc/e2e/commit/295641d401985bd4458c710d65157b06694e619f) | dependabot[bot] |
| 2026-12-22 | [fix(ci): prevent Xvfb resets between Electron launches (#3509)](https://github.com/e2e-inc/e2e/commit/55f07d65736b1f8f461e732f6047561acca1d817) | michal-e2e |
| 2026-12-22 | [test(mobile-benchmark): dismiss the keyboard over an interactive-dism…](https://github.com/e2e-inc/e2e/commit/427229e7f5d6e22ac2513ebcaec0fd5efa9d60f7) | karolkulesza |
| 2026-12-22 | [chore(ci): bump changesets/action from 2.1.2 to 2.2.0 (#3767)](https://github.com/e2e-inc/e2e/commit/f337f0bad845d08852c26e66ef3445df9528ac53) | dependabot[bot] |
| 2026-12-22 | [chore(deps): bump get-tsconfig from 4.14.7 to 4.14.8 (#3772)](https://github.com/e2e-inc/e2e/commit/a14af5a3ee8ee9f7399c173295887b50fc6bdb7e) | dependabot[bot] |
| 2026-12-22 | [docs(cache): clarify 0.27.0 cache key invalidation (#3776)](https://github.com/e2e-inc/e2e/commit/2cf0f890017551f8a901478c1440f36f733bc494) | michal-e2e |
| 2026-12-22 | [fix(electron): measure buttons inside forms with a field named getRoo…](https://github.com/e2e-inc/e2e/commit/f10dc72da7bd658ff35cc2816cb8c54e989b9bfb) | michal-e2e |
| 2026-12-22 | [test(argent-cloud): run the provider tests under an agent-device nigh…](https://github.com/e2e-inc/e2e/commit/c609a9f0a713031a491266bd5fccd4adf754a210) | kdy1 |

[See all commits ↗](https://github.com/e2e-inc/e2e/commits)

## ⬇️ Get it

```bash
git clone https://github.com/e2e-inc/e2e.git
```
