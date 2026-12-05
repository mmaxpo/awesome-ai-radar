# twentyhq/twenty

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/twentyhq/twenty)

> The open alternative to Salesforce, designed for AI.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🛠 Apps & other |
| **Project** | — |
| **Why it's worth a look** | Open-source Salesforce alternative built for AI |
| **Added** | 2026-11-15 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 61.9k |
| 🍴 **Forks** | 10.3k |
| 🐞 **Open issues + PRs** | [153](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 15% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [sdk/v2.67.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.67.0) — 2026-12-04 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3591.6 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [sdk/v2.67.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.67.0)
<sub>2026-12-04 · yesterday</sub>

> Four things break. `ViewType.INBOX` is gone — use `'LIST'`. `ValidationRule*` expression types are renamed to `Expression*` — update all imports with that prefix. `AiChatToolCallApprovalCardLayout` is removed; `AiChatToolFrontComponent` now owns `onToolCallApprovalAnswer`. The three legacy export command keys are removed.
> `ThemeProvider` gains `accentColor` for workspace-scoped theming. Apps can declare inbox channels and address them in `sendInboxMessage`. `definePageLayout` now accepts `conditionalAvailability` on tabs and widgets, and `twenty app pull` round-trips those rules. `twenty-ui` ships a new `ApprovalCard` for custom AI tool shells.
> `twenty data export` flags and output are unchanged; it uses `exportQueryResults` internally now.
> **⚠️ Breaking changes**
> - `ViewType.INBOX` is removed — replace any `'INBOX'` string literals or type references with `'LIST'`. ([#32133](https://github.com/twentyhq/twenty/pull/32133)) by @bosiraphael
> - `ValidationRuleFieldDescriptor` → `ExpressionFieldDescriptor`, `ValidationRuleExpressionToken` → `ExpressionToken`, and the matching compilation-result, bindings, error-code, error-params, and function-name types are all renamed — update every import that uses the `ValidationRule*` prefix. ([#32157](https://github.com/twentyhq/twenty/pull/32157)) by @FelixMalfait
> …

### [twenty/v2.67.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.67.0)
<sub>2026-12-04 · yesterday</sub>

> **⚠️ Breaking changes**
> - [BREAKING_CHANGE] Drop the inbox view type ([#32133](https://github.com/twentyhq/twenty/pull/32133)) by @bosiraphael
> - feat(ai): let app front components draw their whole approval card [BREAKING_CHANGE] ([#32167](https://github.com/twentyhq/twenty/pull/32167)) by @etiennejouan
> - [BREAKING_CHANGE] Remove the record page export and its legacy engine keys ([#32201](https://github.com/twentyhq/twenty/pull/32201)) by @FelixMalfait
> - Bump the Teams app to 1.3.0 ([#32214](https://github.com/twentyhq/twenty/pull/32214)) by @abdulrahmancodes
> **✨ New features**
> …

### [sdk/v2.66.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.66.0)
<sub>2026-12-03 · 2d ago</sub>

> Three breaking changes ship here. `runConnectionChecks(applicationId)` is replaced by `connectionChecks(connectionProviderId)` — update callers and drop any front-end result atoms you managed. `FeatureFlagKey.IS_GETTING_STARTED_ENABLED` is removed. OAuth client secrets are no longer in logic function `process.env`.
> The main new capability is an app events system. `defineEvent()` declares typed events in your manifest; logic functions emit them, and `eventTriggerSetting` on `defineLogicFunction` subscribes to them. Agents and workflows can subscribe too.
> `defineApplication` gains `allowedOutboundHosts` to restrict where logic functions connect. Connection providers can now declare a per-connection health check logic function. Route pages on application custom domains now carry a real origin, unblocking Stripe.js and similar browser SDKs.
> **⚠️ Breaking changes**
> - `FeatureFlagKey.IS_GETTING_STARTED_ENABLED` is removed; delete any references to it — the getting-started flow is now always on. ([#31570](https://github.com/twentyhq/twenty/pull/31570)) by @etiennejouan
> - OAuth client secrets are no longer injected into logic function `process.env`; any code reading them there will find `undefined` — this is a breaking security fix. ([#31818](https://github.com/twentyhq/twenty/pull/31818)) by @FelixMalfait
> …

### [twenty/v2.66.2](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.66.2)
<sub>2026-12-03 · 2d ago</sub>

> **⚠️ Breaking changes**
> - chore(onboarding): remove the IS_GETTING_STARTED_ENABLED flag and the book-call onboarding step [BREAKING_CHANGE] ([#31570](https://github.com/twentyhq/twenty/pull/31570)) by @etiennejouan
> - [BREAKING_CHANGE] Rename the agent chat objects to the inbox prefix ([#31764](https://github.com/twentyhq/twenty/pull/31764)) by @bosiraphael
> - Keep OAuth client secrets out of logic function environments ([#31818](https://github.com/twentyhq/twenty/pull/31818)) by @FelixMalfait
> - [BREAKING_CHANGE] Check a provider's connections in one query and show one banner per provider ([#31936](https://github.com/twentyhq/twenty/pull/31936)) by @FelixMalfait
> - Correct import guide: empty cells keep existing values ([#32019](https://github.com/twentyhq/twenty/pull/32019)) by @thomtrp
> …

### [twenty/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.65.0)
<sub>2026-11-27 · 7d ago</sub>

> **✨ New features**
> - feat(ai-chat): cancel a pending tool approval when the user sends a new message ([#31466](https://github.com/twentyhq/twenty/pull/31466)) by @etiennejouan
> - feat(ai-chat): show attachments inside the composer ([#31478](https://github.com/twentyhq/twenty/pull/31478)) by @etiennejouan
> - feat(inbox): allow attachments in direct messages ([#31605](https://github.com/twentyhq/twenty/pull/31605)) by @etiennejouan
> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [Build record links from ids in the MCP skill docs (#32437)](https://github.com/twentyhq/twenty/commit/c93acbdc66b6db9bf0b262fdba9c47e8a61ff7bf) | FelixMalfait |
| 2026-12-05 | [Bump @opennextjs/cloudflare to 1.20.19 and drop the @node-minify/core…](https://github.com/twentyhq/twenty/commit/e7096a88e6c23381881c2ecd2691a27f1aeaaa35) | mabdullahabaid |
| 2026-12-05 | [Fix five flaky server integration tests (#32467)](https://github.com/twentyhq/twenty/commit/7920c301176a7b74cf71c6ea7f6074ffab32a66a) | charlesBochet |
| 2026-12-05 | [Answer not found for a deleted chat channel while its cleanup holds t…](https://github.com/twentyhq/twenty/commit/79066696553d0fcb0b5151bcb73344e56ce29984) | charlesBochet |
| 2026-12-05 | [Recompute flat entity maps before skipping a stored formula backfill …](https://github.com/twentyhq/twenty/commit/e497cc216da75305c9e7a68b11cb6c891c0649de) | charlesBochet |
| 2026-12-05 | [chore: bump version to 2.69.0 (#32446)](https://github.com/twentyhq/twenty/commit/58b6b895ddd7f5f8a84275c1ca4ef50c75b432a1) | twenty-pr[bot] |
| 2026-12-05 | [Keep SDK client type declarations in the server image (#32450)](https://github.com/twentyhq/twenty/commit/88967d4b096de369c666adc22462bd99e09de8ed) | charlesBochet |
| 2026-12-05 | [Build the RLS workspace member predicates once per request (#32372)](https://github.com/twentyhq/twenty/commit/e2d5d5ee7a5cb794ac342dedf434d5fd52d88ba7) | charlesBochet |
| 2026-12-05 | [chore: sync AI model catalog (#32458)](https://github.com/twentyhq/twenty/commit/7078437cc2f8cb3a26d3d3fe3b9ccc1009b64d2c) | twenty-pr[bot] |
| 2026-12-05 | [i18n - docs translations (#32459)](https://github.com/twentyhq/twenty/commit/c4de5978062294e7db8ee864080fd13219ca258b) | twenty-pr[bot] |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
