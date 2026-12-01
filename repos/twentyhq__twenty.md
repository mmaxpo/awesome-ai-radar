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
| ⭐ **Stars** | 61.8k |
| 🍴 **Forks** | 10.3k |
| 🐞 **Open issues + PRs** | [171](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 15% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [twenty/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.65.0) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3437.5 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [twenty/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.65.0)
<sub>2026-11-27 · 4d ago</sub>

> **✨ New features**
> - feat(ai-chat): cancel a pending tool approval when the user sends a new message ([#31466](https://github.com/twentyhq/twenty/pull/31466)) by @etiennejouan
> - feat(ai-chat): show attachments inside the composer ([#31478](https://github.com/twentyhq/twenty/pull/31478)) by @etiennejouan
> - feat(inbox): allow attachments in direct messages ([#31605](https://github.com/twentyhq/twenty/pull/31605)) by @etiennejouan
> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> …

### [sdk/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.65.0)
<sub>2026-11-27 · 4d ago</sub>

> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> - Formula fields: store the formula in its own column, and let the AI chat and MCP create formulas and rollups ([#31456](https://github.com/twentyhq/twenty/pull/31456)) by @FelixMalfait
> - Add a pinned field setting to list views ([#31470](https://github.com/twentyhq/twenty/pull/31470)) by @bosiraphael
> - Remove the IS_CALENDAR_RECURRING_EVENT_HORIZON_ENABLED feature flag ([#31578](https://github.com/twentyhq/twenty/pull/31578)) by @neo773
> - Remove the IS_CALENDAR_INTERNAL_EVENTS_FILTER_ENABLED feature flag ([#31579](https://github.com/twentyhq/twenty/pull/31579)) by @neo773
> …

### [sdk/v2.64.1](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.64.1)
<sub>2026-11-27 · 4d ago</sub>

> Two breaking changes complete the view-privacy migration. The `visibility` field is removed from the view schema on a 2.64 server. Queries that select or send it will fail; switch to `isPrivate`. App manifests are affected too: `defineView()` no longer accepts `visibility`, and `ViewVisibility` is no longer exported from `twenty-sdk/define`.
> Views and their child entities are now hard-deleted. Any query filtering on `deletedAt` for view types needs to be removed.
> Installing `twenty-client-sdk` no longer pulls `@genql/runtime` or the 15+ packages it depended on. AI-generated record-page widgets can now read the viewed record via `useSelectedRecordIds()` and `useSelectedObjectMetadata()`.
> **⚠️ Breaking changes**
> - Views and their child entities are hard-deleted from this release; remove any `deletedAt` filters or field selections on `view`, `viewField`, `viewFilter`, `viewFilterGroup`, `viewGroup`, and `viewSort` types. ([#31323](https://github.com/twentyhq/twenty/pull/31323)) by @Weiko
> - `visibility` is removed from the view schema on a 2.64 server; any GraphQL, REST, or `twenty-client-sdk` query that selects `visibility` or sends it on create/update will fail — use `isPrivate` instead, including when `__scalar: true` is used. ([#31460](https://github.com/twentyhq/twenty/pull/31460)) by @Weiko
> …

### [twenty/v2.64.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.64.1)
<sub>2026-11-27 · 4d ago</sub>

> **⚠️ Breaking changes**
> - [BREAKING_CHANGE] Stop reading deletedAt on views and their children ([#31323](https://github.com/twentyhq/twenty/pull/31323)) by @Weiko
> - Enforce the privatable creator rule in the workspace migration builder ([#31438](https://github.com/twentyhq/twenty/pull/31438)) by @Weiko
> - [BREAKING_CHANGE] Remove the deprecated view visibility API and relax its column ([#31460](https://github.com/twentyhq/twenty/pull/31460)) by @Weiko
> - [BREAKING_CHANGE] Remove view visibility from app manifests ([#31548](https://github.com/twentyhq/twenty/pull/31548)) by @Weiko
> **✨ New features**
> …

### [twenty/v2.63.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.63.0)
<sub>2026-11-24 · 7d ago</sub>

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
| 2026-12-01 | [Run CI gate jobs on standard runners again (#32079)](https://github.com/twentyhq/twenty/commit/1496c038ad6ebfa443a3d6f4eae8df8ba2dea166) | charlesBochet |
| 2026-12-01 | [Run async access group recomputes through the deferred plan and skip …](https://github.com/twentyhq/twenty/commit/48819f40e5731013ec9df3c57b3faa723cdb4969) | charlesBochet |
| 2026-12-01 | [Bump react-router-dom to 7.18.7 (#32074)](https://github.com/twentyhq/twenty/commit/0719776ca5a56722716bdf3fc5736ddbfd23a975) | mabdullahabaid |
| 2026-12-01 | [Move isCurrentRecordViewFilter to twenty-shared (#32067)](https://github.com/twentyhq/twenty/commit/694276517ba503173a15e4d76acd9f85b87ad8ac) | Weiko |
| 2026-12-01 | [Move normalizeRecordTableWidgetViewFields to twenty-shared (#32068)](https://github.com/twentyhq/twenty/commit/621d841cc110a9dc52f34c8b5e2f2e94b9657fb0) | Weiko |
| 2026-12-01 | [Bump engine.io to 6.6.13 (#32075)](https://github.com/twentyhq/twenty/commit/c3255dc17a413ea0e599cb97c0f22fc5bbb6d4c3) | mabdullahabaid |
| 2026-12-01 | [Keep new view sorts in the order Edit Layout sends them (#32070)](https://github.com/twentyhq/twenty/commit/cb2f13970a1b30278c049277766bb4c8800c8915) | Weiko |
| 2026-12-01 | [Move SORTABLE_FIELD_METADATA_TYPES to twenty-shared (#32069)](https://github.com/twentyhq/twenty/commit/98d02530caf77428d574272c9560a3d1218c0158) | Weiko |
| 2026-12-01 | [i18n - translations (#32063)](https://github.com/twentyhq/twenty/commit/83ac4995745435f872a24a498118136e425939d8) | twenty-pr[bot] |
| 2026-12-01 | [Backfill stored formula readers without per-record update events (#31…](https://github.com/twentyhq/twenty/commit/b3351c7bb10d2d56b9595a081300c82a9574a6ab) | Weiko |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
