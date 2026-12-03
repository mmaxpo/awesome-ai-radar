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
| 🐞 **Open issues + PRs** | [164](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 15% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-12-03 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [twenty/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.65.0) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3487.2 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [twenty/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.65.0)
<sub>2026-11-27 · 5d ago</sub>

> **✨ New features**
> - feat(ai-chat): cancel a pending tool approval when the user sends a new message ([#31466](https://github.com/twentyhq/twenty/pull/31466)) by @etiennejouan
> - feat(ai-chat): show attachments inside the composer ([#31478](https://github.com/twentyhq/twenty/pull/31478)) by @etiennejouan
> - feat(inbox): allow attachments in direct messages ([#31605](https://github.com/twentyhq/twenty/pull/31605)) by @etiennejouan
> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> …

### [sdk/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.65.0)
<sub>2026-11-27 · 5d ago</sub>

> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> - Formula fields: store the formula in its own column, and let the AI chat and MCP create formulas and rollups ([#31456](https://github.com/twentyhq/twenty/pull/31456)) by @FelixMalfait
> - Add a pinned field setting to list views ([#31470](https://github.com/twentyhq/twenty/pull/31470)) by @bosiraphael
> - Remove the IS_CALENDAR_RECURRING_EVENT_HORIZON_ENABLED feature flag ([#31578](https://github.com/twentyhq/twenty/pull/31578)) by @neo773
> - Remove the IS_CALENDAR_INTERNAL_EVENTS_FILTER_ENABLED feature flag ([#31579](https://github.com/twentyhq/twenty/pull/31579)) by @neo773
> …

### [sdk/v2.64.1](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.64.1)
<sub>2026-11-27 · 5d ago</sub>

> Two breaking changes complete the view-privacy migration. The `visibility` field is removed from the view schema on a 2.64 server. Queries that select or send it will fail; switch to `isPrivate`. App manifests are affected too: `defineView()` no longer accepts `visibility`, and `ViewVisibility` is no longer exported from `twenty-sdk/define`.
> Views and their child entities are now hard-deleted. Any query filtering on `deletedAt` for view types needs to be removed.
> Installing `twenty-client-sdk` no longer pulls `@genql/runtime` or the 15+ packages it depended on. AI-generated record-page widgets can now read the viewed record via `useSelectedRecordIds()` and `useSelectedObjectMetadata()`.
> **⚠️ Breaking changes**
> - Views and their child entities are hard-deleted from this release; remove any `deletedAt` filters or field selections on `view`, `viewField`, `viewFilter`, `viewFilterGroup`, `viewGroup`, and `viewSort` types. ([#31323](https://github.com/twentyhq/twenty/pull/31323)) by @Weiko
> - `visibility` is removed from the view schema on a 2.64 server; any GraphQL, REST, or `twenty-client-sdk` query that selects `visibility` or sends it on create/update will fail — use `isPrivate` instead, including when `__scalar: true` is used. ([#31460](https://github.com/twentyhq/twenty/pull/31460)) by @Weiko
> …

### [twenty/v2.64.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.64.1)
<sub>2026-11-27 · 5d ago</sub>

> **⚠️ Breaking changes**
> - [BREAKING_CHANGE] Stop reading deletedAt on views and their children ([#31323](https://github.com/twentyhq/twenty/pull/31323)) by @Weiko
> - Enforce the privatable creator rule in the workspace migration builder ([#31438](https://github.com/twentyhq/twenty/pull/31438)) by @Weiko
> - [BREAKING_CHANGE] Remove the deprecated view visibility API and relax its column ([#31460](https://github.com/twentyhq/twenty/pull/31460)) by @Weiko
> - [BREAKING_CHANGE] Remove view visibility from app manifests ([#31548](https://github.com/twentyhq/twenty/pull/31548)) by @Weiko
> **✨ New features**
> …

### [twenty/v2.63.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.63.0)
<sub>2026-11-24 · 8d ago</sub>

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
| 2026-12-02 | [i18n - translations (#32218)](https://github.com/twentyhq/twenty/commit/e267e46f8d85793ab6e170435afd4b9985247a46) | twenty-pr[bot] |
| 2026-12-02 | [Bump the Teams app to 1.3.0 (#32214)](https://github.com/twentyhq/twenty/commit/2d4c056117e10e906835905d6910bf96eaabe204) | abdulrahmancodes |
| 2026-12-02 | [i18n - translations (#32211)](https://github.com/twentyhq/twenty/commit/176bda5e7c04a856179c76716eb15d7c4a510cfe) | twenty-pr[bot] |
| 2026-12-02 | [[BREAKING_CHANGE] Remove the record page export and its legacy engine…](https://github.com/twentyhq/twenty/commit/5a6b1742490331aa55049f617c131cbf5b2d88a5) | FelixMalfait |
| 2026-12-02 | [Remove legacy AI run paths cleared by production checks (#32205)](https://github.com/twentyhq/twenty/commit/1d6887e1f07024430729c7fea1184ebb46a24978) | FelixMalfait |
| 2026-12-02 | [i18n - translations (#32210)](https://github.com/twentyhq/twenty/commit/8356a6e740e68e12aaff2056ae4c754bbff3bb19) | twenty-pr[bot] |
| 2026-12-02 | [i18n - translations (#32209)](https://github.com/twentyhq/twenty/commit/6d547aa468e59f09aec4662212ce9f3e6d6ab2bc) | twenty-pr[bot] |
| 2026-12-02 | [Add the page layout filter API (#32007)](https://github.com/twentyhq/twenty/commit/7a5fb1f98beb9a514de0c0f17b297e451ae6b7ce) | ehconitin |
| 2026-12-02 | [Add the page layout filter table (#32005)](https://github.com/twentyhq/twenty/commit/03def8f38305983cb63bef76014415d7fc6cf1fd) | ehconitin |
| 2026-12-02 | [Partner directory: rank by directory priority, then completeness (#32…](https://github.com/twentyhq/twenty/commit/9a7339cfbeed6cfa8632cd857ab534d7ff32bb04) | StephanieJoly4 |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
