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
| 🐞 **Open issues + PRs** | [137](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 15% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-12-06 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [twenty/v2.68.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.68.1) — 2026-12-05 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3587.1 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [twenty/v2.68.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.68.1)
<sub>2026-12-05 · today</sub>

> Four new formula aggregates — join(), countUnique(), first(), and last() — let stored formulas pull values from related records. Settings search now covers every page, tab, and section: type '2FA' or 'blocklist' and land there directly. Links in AI answers open Twenty pages in place as record chips; external URLs appear as clickable links.
> CalDAV event creation was silently writing to read-only calendars and reporting success. It now picks the first writable calendar. Email filters on additional addresses were case-sensitive while primary email was not, causing workflows to create duplicate records. Both are fixed.
> Workspace activation runs faster — most metadata INSERTs now batch, cutting roughly 1,300 serial writes to under 300. AI chat tool catalog rebuilds are faster too: permission checks run once per metadata snapshot.
> **🌟 Highlights**
> - Links in AI chat answers open Twenty pages in place as record chips with avatars; external URLs appear as clickable links instead of raw text. ([#32073](https://github.com/twentyhq/twenty/pull/32073))
> - Four new formula aggregates — join(), countUnique(), first(), and last() — let formulas summarize and extract values from related records. ([#32356](https://github.com/twentyhq/twenty/pull/32356))
> …

### [sdk/v2.68.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.68.0)
<sub>2026-12-05 · today</sub>

> Formula fields gain `first()` and `last()` aggregates. Pass a relation field and an optional condition to get the value from the oldest or newest matching related record. Null and empty values are skipped automatically. Order follows `join()`: `createdAt` then `id`.
> App manifests can now fully specify row-level permission predicates. New `workspaceMemberRelation` and `workspaceMemberRelationFilter` properties on predicate objects complete what the metadata API already accepted. App sync also stops exporting private views, workflows, and agents from the manifest.
> `workspace.accentColor` and `workspace.uiScale` are now unconditionally available. The `IS_WORKSPACE_APPEARANCE_ENABLED` flag from 2.67 has been removed. The GraphQL schema is unchanged — remove any flag checks in your code.
> **🌟 Highlights**
> - New `first(relation.field, condition?)` and `last(relation.field, condition?)` formula aggregates return the value from the oldest or newest related record matching an optional condition. ([#32362](https://github.com/twentyhq/twenty/pull/32362))
> - App manifests now accept `workspaceMemberRelation` and `workspaceMemberRelationFilter` on `rowLevelRecordPermissions` predicates, completing what the metadata API already supported at runtime. ([#32443](https://github.com/twentyhq/twenty/pull/32443))
> …

### [sdk/v2.67.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.67.0)
<sub>2026-12-04 · 2d ago</sub>

> Four things break. `ViewType.INBOX` is gone — use `'LIST'`. `ValidationRule*` expression types are renamed to `Expression*` — update all imports with that prefix. `AiChatToolCallApprovalCardLayout` is removed; `AiChatToolFrontComponent` now owns `onToolCallApprovalAnswer`. The three legacy export command keys are removed.
> `ThemeProvider` gains `accentColor` for workspace-scoped theming. Apps can declare inbox channels and address them in `sendInboxMessage`. `definePageLayout` now accepts `conditionalAvailability` on tabs and widgets, and `twenty app pull` round-trips those rules. `twenty-ui` ships a new `ApprovalCard` for custom AI tool shells.
> `twenty data export` flags and output are unchanged; it uses `exportQueryResults` internally now.
> **⚠️ Breaking changes**
> - `ViewType.INBOX` is removed — replace any `'INBOX'` string literals or type references with `'LIST'`. ([#32133](https://github.com/twentyhq/twenty/pull/32133)) by @bosiraphael
> - `ValidationRuleFieldDescriptor` → `ExpressionFieldDescriptor`, `ValidationRuleExpressionToken` → `ExpressionToken`, and the matching compilation-result, bindings, error-code, error-params, and function-name types are all renamed — update every import that uses the `ValidationRule*` prefix. ([#32157](https://github.com/twentyhq/twenty/pull/32157)) by @FelixMalfait
> …

### [twenty/v2.67.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.67.0)
<sub>2026-12-04 · 2d ago</sub>

> **⚠️ Breaking changes**
> - [BREAKING_CHANGE] Drop the inbox view type ([#32133](https://github.com/twentyhq/twenty/pull/32133)) by @bosiraphael
> - feat(ai): let app front components draw their whole approval card [BREAKING_CHANGE] ([#32167](https://github.com/twentyhq/twenty/pull/32167)) by @etiennejouan
> - [BREAKING_CHANGE] Remove the record page export and its legacy engine keys ([#32201](https://github.com/twentyhq/twenty/pull/32201)) by @FelixMalfait
> - Bump the Teams app to 1.3.0 ([#32214](https://github.com/twentyhq/twenty/pull/32214)) by @abdulrahmancodes
> **✨ New features**
> …

### [sdk/v2.66.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.66.0)
<sub>2026-12-03 · 3d ago</sub>

> Three breaking changes ship here. `runConnectionChecks(applicationId)` is replaced by `connectionChecks(connectionProviderId)` — update callers and drop any front-end result atoms you managed. `FeatureFlagKey.IS_GETTING_STARTED_ENABLED` is removed. OAuth client secrets are no longer in logic function `process.env`.
> The main new capability is an app events system. `defineEvent()` declares typed events in your manifest; logic functions emit them, and `eventTriggerSetting` on `defineLogicFunction` subscribes to them. Agents and workflows can subscribe too.
> `defineApplication` gains `allowedOutboundHosts` to restrict where logic functions connect. Connection providers can now declare a per-connection health check logic function. Route pages on application custom domains now carry a real origin, unblocking Stripe.js and similar browser SDKs.
> **⚠️ Breaking changes**
> - `FeatureFlagKey.IS_GETTING_STARTED_ENABLED` is removed; delete any references to it — the getting-started flow is now always on. ([#31570](https://github.com/twentyhq/twenty/pull/31570)) by @etiennejouan
> - OAuth client secrets are no longer injected into logic function `process.env`; any code reading them there will find `undefined` — this is a breaking security fix. ([#31818](https://github.com/twentyhq/twenty/pull/31818)) by @FelixMalfait
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-06 | [Let front components import twenty-ui/components/data-display (#32492)](https://github.com/twentyhq/twenty/commit/c0cf243b7c9ba05ac6c6f271f22b2c3a602c75e9) | FelixMalfait |
| 2026-12-06 | [Refresh node-gyp to 13.1.0 in app and dependency-template lockfiles (…](https://github.com/twentyhq/twenty/commit/7c91083e90da6371c976adfeff026c6dd9ef6de2) | mabdullahabaid |
| 2026-12-06 | [Move field value displays into twenty-ui (#32484)](https://github.com/twentyhq/twenty/commit/f0b78292ef3c2b636c9a26969d42c734748d081c) | FelixMalfait |
| 2026-12-06 | [Bump glob to 14.0.7 in twenty-shared and twenty-ui (#32475)](https://github.com/twentyhq/twenty/commit/a14dc87a051b3c02eabf591712f623d618e398d8) | BOHEUS |
| 2026-12-06 | [Refresh tar and ws in app and dependency-template lockfiles (#32474)](https://github.com/twentyhq/twenty/commit/22d81f5ab3a6453b6b2b0c71ed15e522a67a5d67) | BOHEUS |
| 2026-12-06 | [Bump nx to 24.0.7 and @nestjs/cli to 12.0.15 (#32473)](https://github.com/twentyhq/twenty/commit/027c5c3266a24985221e7392a0ebe4a0509acda2) | BOHEUS |
| 2026-12-06 | [Refresh ws to 8.23.1 (#32472)](https://github.com/twentyhq/twenty/commit/b83846076db9ca69dc58d0acbfd6f1a239da9882) | BOHEUS |
| 2026-12-05 | [Narrow view filter inputs and fix time zone restore in view test (#32…](https://github.com/twentyhq/twenty/commit/9828b7fbdcf4d14c4cd2e4d795c7dcec9468392e) | FelixMalfait |
| 2026-12-05 | [i18n - translations (#32480)](https://github.com/twentyhq/twenty/commit/f353f27cbef1130fa77758d2910e68aa7f42a488) | twenty-pr[bot] |
| 2026-12-05 | [i18n - translations (#32479)](https://github.com/twentyhq/twenty/commit/cea9926adf597bd0252266893f6d8379d5f6f93b) | twenty-pr[bot] |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
