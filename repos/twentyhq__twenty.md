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
| ⭐ **Stars** | 61.6k |
| 🍴 **Forks** | 10.2k |
| 🐞 **Open issues + PRs** | [163](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 16% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-11-28 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [twenty/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.65.0) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3323.4 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [twenty/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.65.0)
<sub>2026-11-27 · today</sub>

> **✨ New features**
> - feat(ai-chat): cancel a pending tool approval when the user sends a new message ([#31466](https://github.com/twentyhq/twenty/pull/31466)) by @etiennejouan
> - feat(ai-chat): show attachments inside the composer ([#31478](https://github.com/twentyhq/twenty/pull/31478)) by @etiennejouan
> - feat(inbox): allow attachments in direct messages ([#31605](https://github.com/twentyhq/twenty/pull/31605)) by @etiennejouan
> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> …

### [sdk/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.65.0)
<sub>2026-11-27 · today</sub>

> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> - Formula fields: store the formula in its own column, and let the AI chat and MCP create formulas and rollups ([#31456](https://github.com/twentyhq/twenty/pull/31456)) by @FelixMalfait
> - Add a pinned field setting to list views ([#31470](https://github.com/twentyhq/twenty/pull/31470)) by @bosiraphael
> - Remove the IS_CALENDAR_RECURRING_EVENT_HORIZON_ENABLED feature flag ([#31578](https://github.com/twentyhq/twenty/pull/31578)) by @neo773
> - Remove the IS_CALENDAR_INTERNAL_EVENTS_FILTER_ENABLED feature flag ([#31579](https://github.com/twentyhq/twenty/pull/31579)) by @neo773
> …

### [sdk/v2.64.1](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.64.1)
<sub>2026-11-27 · yesterday</sub>

> Two breaking changes complete the view-privacy migration. The `visibility` field is removed from the view schema on a 2.64 server. Queries that select or send it will fail; switch to `isPrivate`. App manifests are affected too: `defineView()` no longer accepts `visibility`, and `ViewVisibility` is no longer exported from `twenty-sdk/define`.
> Views and their child entities are now hard-deleted. Any query filtering on `deletedAt` for view types needs to be removed.
> Installing `twenty-client-sdk` no longer pulls `@genql/runtime` or the 15+ packages it depended on. AI-generated record-page widgets can now read the viewed record via `useSelectedRecordIds()` and `useSelectedObjectMetadata()`.
> **⚠️ Breaking changes**
> - Views and their child entities are hard-deleted from this release; remove any `deletedAt` filters or field selections on `view`, `viewField`, `viewFilter`, `viewFilterGroup`, `viewGroup`, and `viewSort` types. ([#31323](https://github.com/twentyhq/twenty/pull/31323)) by @Weiko
> - `visibility` is removed from the view schema on a 2.64 server; any GraphQL, REST, or `twenty-client-sdk` query that selects `visibility` or sends it on create/update will fail — use `isPrivate` instead, including when `__scalar: true` is used. ([#31460](https://github.com/twentyhq/twenty/pull/31460)) by @Weiko
> …

### [twenty/v2.64.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.64.1)
<sub>2026-11-27 · yesterday</sub>

> **⚠️ Breaking changes**
> - [BREAKING_CHANGE] Stop reading deletedAt on views and their children ([#31323](https://github.com/twentyhq/twenty/pull/31323)) by @Weiko
> - Enforce the privatable creator rule in the workspace migration builder ([#31438](https://github.com/twentyhq/twenty/pull/31438)) by @Weiko
> - [BREAKING_CHANGE] Remove the deprecated view visibility API and relax its column ([#31460](https://github.com/twentyhq/twenty/pull/31460)) by @Weiko
> - [BREAKING_CHANGE] Remove view visibility from app manifests ([#31548](https://github.com/twentyhq/twenty/pull/31548)) by @Weiko
> **✨ New features**
> …

### [twenty/v2.63.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.63.0)
<sub>2026-11-24 · 3d ago</sub>

> Table columns get three new shapes. A filtered one-to-many column shows related records narrowed by filter, sort, and limit. Summary columns aggregate those records per row: count, sum, or average. Columns can be renamed, and filtered columns can show a single field of their records instead of chips.
> WhatsApp arrives as a connected app. Members link by QR code, pick which conversations to import, and see messages sync to People. The call recorder gains per-member preferences: record all meetings, only internal, only external, or none — set from a new Recording page in settings.
> Two breaking changes: the workflow API drops `visibility` and `updateCoreWorkflowVisibility` — use `isPrivate` on `createCoreWorkflow` and `updateCoreWorkflow` instead. Inbox presence tracking replaces `updateFocusedTab` with `updateTabPresence`.
> **⚠️ Breaking changes**
> - Workflow triggers no longer read legacy workspaceWorkflowVersionId or lastPublishedVersionId. Integrations referencing those fields must switch to core IDs. ([#30744](https://github.com/twentyhq/twenty/pull/30744)) by @thomtrp
> - Inbox members now show as online while they have a Twenty tab open. The updateFocusedTab mutation is replaced by updateTabPresence. ([#30952](https://github.com/twentyhq/twenty/pull/30952)) by @etiennejouan
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-11-28 | [Resync access groups in permission spec teardowns instead of wiping t…](https://github.com/twentyhq/twenty/commit/3bd6fc773ae8c40c18d82be0db62a73cd01f0d91) | FelixMalfait |
| 2026-11-28 | [i18n - translations (#31803)](https://github.com/twentyhq/twenty/commit/752694e68107688b412cb681acdff45feeb76cd3) | twenty-pr[bot] |
| 2026-11-28 | [Mark the workspace cache stale instead of evicting it in access-group…](https://github.com/twentyhq/twenty/commit/d706d001c155cf3018a34f72220efed9f4bbe705) | charlesBochet |
| 2026-11-28 | [[2.66] Drop validationRule.expression and validationRule.bindings (#3…](https://github.com/twentyhq/twenty/commit/4ea0218d7f27b9e5bd0ef98b1cdc5e67dfdadc7f) | FelixMalfait |
| 2026-11-28 | [Check timeline activity diffs against the record they describe (#31708)](https://github.com/twentyhq/twenty/commit/2de76202a8c3f473e8412c178d37734266076975) | charlesBochet |
| 2026-11-28 | [i18n - translations (#31801)](https://github.com/twentyhq/twenty/commit/9516b4426632d834a95a2267767a5dbcc2645b78) | twenty-pr[bot] |
| 2026-11-28 | [[2.66] Give rich text fields a files sub-field handled like a Files f…](https://github.com/twentyhq/twenty/commit/039e1b14ad48ce04d2f4a6440754a1e2db2842fb) | FelixMalfait |
| 2026-11-28 | [Add GitHub app with GitHub's remote MCP server (#31781)](https://github.com/twentyhq/twenty/commit/73eef2c452ec871dfa237de8d15e15a596832795) | FelixMalfait |
| 2026-11-28 | [Document the per-workspace cost of upgrade commands (#31780)](https://github.com/twentyhq/twenty/commit/395fdf65bc4845985af7bc5aa0e9539ca3755916) | FelixMalfait |
| 2026-11-28 | [i18n - docs translations (#31787)](https://github.com/twentyhq/twenty/commit/037adf06b6d4e2051fc6a4ebedc22193efbe0df9) | twenty-pr[bot] |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
