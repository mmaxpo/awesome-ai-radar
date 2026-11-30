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
| ⭐ **Stars** | 61.7k |
| 🍴 **Forks** | 10.2k |
| 🐞 **Open issues + PRs** | [177](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 16% · JavaScript 2% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-11-30 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [twenty/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.65.0) — 2026-11-27 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3379.2 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [twenty/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.65.0)
<sub>2026-11-27 · 3d ago</sub>

> **✨ New features**
> - feat(ai-chat): cancel a pending tool approval when the user sends a new message ([#31466](https://github.com/twentyhq/twenty/pull/31466)) by @etiennejouan
> - feat(ai-chat): show attachments inside the composer ([#31478](https://github.com/twentyhq/twenty/pull/31478)) by @etiennejouan
> - feat(inbox): allow attachments in direct messages ([#31605](https://github.com/twentyhq/twenty/pull/31605)) by @etiennejouan
> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> …

### [sdk/v2.65.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.65.0)
<sub>2026-11-27 · 3d ago</sub>

> **💅 Improvements & UX**
> - Restrict marketplace app roles to their requested and agent roles ([#30783](https://github.com/twentyhq/twenty/pull/30783)) by @prastoin
> - Formula fields: store the formula in its own column, and let the AI chat and MCP create formulas and rollups ([#31456](https://github.com/twentyhq/twenty/pull/31456)) by @FelixMalfait
> - Add a pinned field setting to list views ([#31470](https://github.com/twentyhq/twenty/pull/31470)) by @bosiraphael
> - Remove the IS_CALENDAR_RECURRING_EVENT_HORIZON_ENABLED feature flag ([#31578](https://github.com/twentyhq/twenty/pull/31578)) by @neo773
> - Remove the IS_CALENDAR_INTERNAL_EVENTS_FILTER_ENABLED feature flag ([#31579](https://github.com/twentyhq/twenty/pull/31579)) by @neo773
> …

### [sdk/v2.64.1](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.64.1)
<sub>2026-11-27 · 3d ago</sub>

> Two breaking changes complete the view-privacy migration. The `visibility` field is removed from the view schema on a 2.64 server. Queries that select or send it will fail; switch to `isPrivate`. App manifests are affected too: `defineView()` no longer accepts `visibility`, and `ViewVisibility` is no longer exported from `twenty-sdk/define`.
> Views and their child entities are now hard-deleted. Any query filtering on `deletedAt` for view types needs to be removed.
> Installing `twenty-client-sdk` no longer pulls `@genql/runtime` or the 15+ packages it depended on. AI-generated record-page widgets can now read the viewed record via `useSelectedRecordIds()` and `useSelectedObjectMetadata()`.
> **⚠️ Breaking changes**
> - Views and their child entities are hard-deleted from this release; remove any `deletedAt` filters or field selections on `view`, `viewField`, `viewFilter`, `viewFilterGroup`, `viewGroup`, and `viewSort` types. ([#31323](https://github.com/twentyhq/twenty/pull/31323)) by @Weiko
> - `visibility` is removed from the view schema on a 2.64 server; any GraphQL, REST, or `twenty-client-sdk` query that selects `visibility` or sends it on create/update will fail — use `isPrivate` instead, including when `__scalar: true` is used. ([#31460](https://github.com/twentyhq/twenty/pull/31460)) by @Weiko
> …

### [twenty/v2.64.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.64.1)
<sub>2026-11-27 · 3d ago</sub>

> **⚠️ Breaking changes**
> - [BREAKING_CHANGE] Stop reading deletedAt on views and their children ([#31323](https://github.com/twentyhq/twenty/pull/31323)) by @Weiko
> - Enforce the privatable creator rule in the workspace migration builder ([#31438](https://github.com/twentyhq/twenty/pull/31438)) by @Weiko
> - [BREAKING_CHANGE] Remove the deprecated view visibility API and relax its column ([#31460](https://github.com/twentyhq/twenty/pull/31460)) by @Weiko
> - [BREAKING_CHANGE] Remove view visibility from app manifests ([#31548](https://github.com/twentyhq/twenty/pull/31548)) by @Weiko
> **✨ New features**
> …

### [twenty/v2.63.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.63.0)
<sub>2026-11-24 · 5d ago</sub>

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
| 2026-11-30 | [Keep the front component renderer out of the boot bundle (#31892)](https://github.com/twentyhq/twenty/commit/0c304b5a89e70c837c6896c008a0971bfeabdb37) | bosiraphael |
| 2026-11-30 | [docs(api): fix API key, playground, permissions and limits info (#31919)](https://github.com/twentyhq/twenty/commit/4e6e1f8ead541a191d09bcb85303e217f6f6d64d) | FelixMalfait |
| 2026-11-30 | [Do not audit log formula fields by default (#31900)](https://github.com/twentyhq/twenty/commit/d21d7dbb07a0e1c84c9c0d75b2f2d6f04b596807) | FelixMalfait |
| 2026-11-30 | [i18n - docs translations (#31913)](https://github.com/twentyhq/twenty/commit/d8642ecc86185698ec8d1fb700af0437773a9720) | twenty-pr[bot] |
| 2026-11-30 | [Add split view as a way to open records (#31887)](https://github.com/twentyhq/twenty/commit/7363e0b240fc78e0b5f4c3e02f120d9e35515f1d) | bosiraphael |
| 2026-11-30 | [[ask-cards 2/4] Show question options as numbered list items (#31843)](https://github.com/twentyhq/twenty/commit/bf61131326be905bad62b88db77b320606282f87) | Bonapara |
| 2026-11-30 | [i18n - translations (#31903)](https://github.com/twentyhq/twenty/commit/73e581d678f9c28f8313ecbe5202cd0f0a21f3e8) | twenty-pr[bot] |
| 2026-11-30 | [Fix broken pipe false failure in cross-version upgrade status check (…](https://github.com/twentyhq/twenty/commit/784a0c6c575e6250e8527b303fba9e689ddb39ea) | prastoin |
| 2026-11-30 | [Let the rule builder write rules on record fields (#31861)](https://github.com/twentyhq/twenty/commit/e45f702f60298b2f8bdf0de4c86a71ef5d1fe96d) | neo773 |
| 2026-11-30 | [i18n - translations (#31897)](https://github.com/twentyhq/twenty/commit/8086842b084984d455edd0188ef345f7eab5459b) | twenty-pr[bot] |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
