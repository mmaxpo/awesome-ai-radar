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
| 🐞 **Open issues + PRs** | [151](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 15% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-12-04 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [sdk/v2.66.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.66.0) — 2026-12-03 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3527.0 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [sdk/v2.66.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.66.0)
<sub>2026-12-03 · today</sub>

> Three breaking changes ship here. `runConnectionChecks(applicationId)` is replaced by `connectionChecks(connectionProviderId)` — update callers and drop any front-end result atoms you managed. `FeatureFlagKey.IS_GETTING_STARTED_ENABLED` is removed. OAuth client secrets are no longer in logic function `process.env`.
> The main new capability is an app events system. `defineEvent()` declares typed events in your manifest; logic functions emit them, and `eventTriggerSetting` on `defineLogicFunction` subscribes to them. Agents and workflows can subscribe too.
> `defineApplication` gains `allowedOutboundHosts` to restrict where logic functions connect. Connection providers can now declare a per-connection health check logic function. Route pages on application custom domains now carry a real origin, unblocking Stripe.js and similar browser SDKs.
> **⚠️ Breaking changes**
> - `FeatureFlagKey.IS_GETTING_STARTED_ENABLED` is removed; delete any references to it — the getting-started flow is now always on. ([#31570](https://github.com/twentyhq/twenty/pull/31570)) by @etiennejouan
> - OAuth client secrets are no longer injected into logic function `process.env`; any code reading them there will find `undefined` — this is a breaking security fix. ([#31818](https://github.com/twentyhq/twenty/pull/31818)) by @FelixMalfait
> …

### [twenty/v2.66.2](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.66.2)
<sub>2026-12-03 · today</sub>

> **⚠️ Breaking changes**
> - chore(onboarding): remove the IS_GETTING_STARTED_ENABLED flag and the book-call onboarding step [BREAKING_CHANGE] ([#31570](https://github.com/twentyhq/twenty/pull/31570)) by @etiennejouan
> - [BREAKING_CHANGE] Rename the agent chat objects to the inbox prefix ([#31764](https://github.com/twentyhq/twenty/pull/31764)) by @bosiraphael
> - Keep OAuth client secrets out of logic function environments ([#31818](https://github.com/twentyhq/twenty/pull/31818)) by @FelixMalfait
> - [BREAKING_CHANGE] Check a provider's connections in one query and show one banner per provider ([#31936](https://github.com/twentyhq/twenty/pull/31936)) by @FelixMalfait
> - Correct import guide: empty cells keep existing values ([#32019](https://github.com/twentyhq/twenty/pull/32019)) by @thomtrp
> …

### [twenty/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.65.0)
<sub>2026-11-27 · 6d ago</sub>

> **✨ New features**
> - feat(ai-chat): cancel a pending tool approval when the user sends a new message ([#31466](https://github.com/twentyhq/twenty/pull/31466)) by @etiennejouan
> - feat(ai-chat): show attachments inside the composer ([#31478](https://github.com/twentyhq/twenty/pull/31478)) by @etiennejouan
> - feat(inbox): allow attachments in direct messages ([#31605](https://github.com/twentyhq/twenty/pull/31605)) by @etiennejouan
> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> …

### [sdk/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.65.0)
<sub>2026-11-27 · 6d ago</sub>

> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> - Formula fields: store the formula in its own column, and let the AI chat and MCP create formulas and rollups ([#31456](https://github.com/twentyhq/twenty/pull/31456)) by @FelixMalfait
> - Add a pinned field setting to list views ([#31470](https://github.com/twentyhq/twenty/pull/31470)) by @bosiraphael
> - Remove the IS_CALENDAR_RECURRING_EVENT_HORIZON_ENABLED feature flag ([#31578](https://github.com/twentyhq/twenty/pull/31578)) by @neo773
> - Remove the IS_CALENDAR_INTERNAL_EVENTS_FILTER_ENABLED feature flag ([#31579](https://github.com/twentyhq/twenty/pull/31579)) by @neo773
> …

### [sdk/v2.64.1](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.64.1)
<sub>2026-11-27 · 6d ago</sub>

> Two breaking changes complete the view-privacy migration. The `visibility` field is removed from the view schema on a 2.64 server. Queries that select or send it will fail; switch to `isPrivate`. App manifests are affected too: `defineView()` no longer accepts `visibility`, and `ViewVisibility` is no longer exported from `twenty-sdk/define`.
> Views and their child entities are now hard-deleted. Any query filtering on `deletedAt` for view types needs to be removed.
> Installing `twenty-client-sdk` no longer pulls `@genql/runtime` or the 15+ packages it depended on. AI-generated record-page widgets can now read the viewed record via `useSelectedRecordIds()` and `useSelectedObjectMetadata()`.
> **⚠️ Breaking changes**
> - Views and their child entities are hard-deleted from this release; remove any `deletedAt` filters or field selections on `view`, `viewField`, `viewFilter`, `viewFilterGroup`, `viewGroup`, and `viewSort` types. ([#31323](https://github.com/twentyhq/twenty/pull/31323)) by @Weiko
> - `visibility` is removed from the view schema on a 2.64 server; any GraphQL, REST, or `twenty-client-sdk` query that selects `visibility` or sends it on create/update will fail — use `isPrivate` instead, including when `__scalar: true` is used. ([#31460](https://github.com/twentyhq/twenty/pull/31460)) by @Weiko
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-04 | [Bump glob 13 to 13.0.7 (#32178)](https://github.com/twentyhq/twenty/commit/f83e0c59856759efb692dfb59da39eec6aa2ede0) | BOHEUS |
| 2026-12-04 | [Bump socket.io-adapter to 2.5.9 (#32179)](https://github.com/twentyhq/twenty/commit/72b46508904822943bd89833ccd5570dd64ebdbc) | BOHEUS |
| 2026-12-03 | [i18n - docs translations (#32327)](https://github.com/twentyhq/twenty/commit/8a36930cc9a92f2841be09ffcf188df219142c32) | twenty-pr[bot] |
| 2026-12-03 | [i18n - translations (#32326)](https://github.com/twentyhq/twenty/commit/40c7948da623adee9facf4212c8cc9a9ab1bf8fa) | twenty-pr[bot] |
| 2026-12-03 | [i18n - translations (#32325)](https://github.com/twentyhq/twenty/commit/ae59687bb669ac556e8f484391f9fd4b415eb9ce) | twenty-pr[bot] |
| 2026-12-03 | [Fix OAuth iss after a workspace custom-domain redirect (server-side a…](https://github.com/twentyhq/twenty/commit/bda8a735fad6dc1d25e452780164126539049c66) | FelixMalfait |
| 2026-12-03 | [Add formula fields to the Lab (#32319)](https://github.com/twentyhq/twenty/commit/5048a04fae82e7712ab502877711b22061d34999) | FelixMalfait |
| 2026-12-03 | [Let applications define inbox channels (#32294)](https://github.com/twentyhq/twenty/commit/553f074ee497e1788cc9b229194283be551f230f) | FelixMalfait |
| 2026-12-03 | [Let the AI manage inbox channels through tools (#32285)](https://github.com/twentyhq/twenty/commit/a591acc231ae590c8601f99d61f38219a369b6a2) | FelixMalfait |
| 2026-12-03 | [Show connected accounts with one component, with the provider logo (#…](https://github.com/twentyhq/twenty/commit/647508d7d2a8be804ccbcc908c87797930650a1d) | martmull |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
