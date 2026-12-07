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
| ⭐ **Stars** | 62.0k |
| 🍴 **Forks** | 10.3k |
| 🐞 **Open issues + PRs** | [166](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 15% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [twenty/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3661.1 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [twenty/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0)
<sub>2026-12-07 · today</sub>

> **✨ New features**
> - feat(getting-started): pin snooze and hide actions in the header ([#32426](https://github.com/twentyhq/twenty/pull/32426)) by @etiennejouan
> - feat(ai): treat a reply to Ada as a mention ([#32562](https://github.com/twentyhq/twenty/pull/32562)) by @etiennejouan
> - feat(inbox): add attention reasons, need and decision ([#32566](https://github.com/twentyhq/twenty/pull/32566)) by @etiennejouan
> **💅 Improvements & UX**
> - [agent-chat 1/3] Agent activity in chat ([#31966](https://github.com/twentyhq/twenty/pull/31966)) by @Bonapara
> …

### [sdk/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.70.0)
<sub>2026-12-07 · today</sub>

> **✨ New features**
> - feat(ai): treat a reply to Ada as a mention ([#32562](https://github.com/twentyhq/twenty/pull/32562)) by @etiennejouan
> **💅 Improvements & UX**
> - [agent-chat 1/3] Agent activity in chat ([#31966](https://github.com/twentyhq/twenty/pull/31966)) by @Bonapara
> - Retire the inbox naming flag key ([#32115](https://github.com/twentyhq/twenty/pull/32115)) by @bosiraphael
> - Raise soft Banner text contrast with step 11 colors ([#32208](https://github.com/twentyhq/twenty/pull/32208)) by @jocelyncaron
> …

### [sdk/v2.69.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.69.0)
<sub>2026-12-07 · today</sub>

> **💅 Improvements & UX**
> - Bump glob to 14.0.7 in twenty-shared and twenty-ui ([#32475](https://github.com/twentyhq/twenty/pull/32475)) by @BOHEUS
> - Run front components in a sandboxed iframe, shared with the MCP App runtime ([#32482](https://github.com/twentyhq/twenty/pull/32482)) by @FelixMalfait
> - Move field value displays into twenty-ui ([#32484](https://github.com/twentyhq/twenty/pull/32484)) by @FelixMalfait
> - Serve front components to MCP App hosts through a cached shell and signed module URLs ([#32487](https://github.com/twentyhq/twenty/pull/32487)) by @FelixMalfait
> - Move charts into twenty-ui ([#32495](https://github.com/twentyhq/twenty/pull/32495)) by @FelixMalfait
> …

### [twenty/v2.69.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.69.0)
<sub>2026-12-07 · today</sub>

> **💅 Improvements & UX**
> - Roll back a new membership when its setup fails ([#30996](https://github.com/twentyhq/twenty/pull/30996)) by @BOHEUS
> - Bump tar to 8.0.5 ([#32181](https://github.com/twentyhq/twenty/pull/32181)) by @BOHEUS
> - DMs UX improvements ([#32261](https://github.com/twentyhq/twenty/pull/32261)) by @Bonapara
> - Build the RLS workspace member predicates once per request ([#32372](https://github.com/twentyhq/twenty/pull/32372)) by @charlesBochet
> - Add suggested replies to the Send Teams Message action ([#32411](https://github.com/twentyhq/twenty/pull/32411)) by @abdulrahmancodes
> …

### [twenty/v2.68.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.68.1)
<sub>2026-12-05 · yesterday</sub>

> Four new formula aggregates — join(), countUnique(), first(), and last() — let stored formulas pull values from related records. Settings search now covers every page, tab, and section: type '2FA' or 'blocklist' and land there directly. Links in AI answers open Twenty pages in place as record chips; external URLs appear as clickable links.
> CalDAV event creation was silently writing to read-only calendars and reporting success. It now picks the first writable calendar. Email filters on additional addresses were case-sensitive while primary email was not, causing workflows to create duplicate records. Both are fixed.
> Workspace activation runs faster — most metadata INSERTs now batch, cutting roughly 1,300 serial writes to under 300. AI chat tool catalog rebuilds are faster too: permission checks run once per metadata snapshot.
> **🌟 Highlights**
> - Links in AI chat answers open Twenty pages in place as record chips with avatars; external URLs appear as clickable links instead of raw text. ([#32073](https://github.com/twentyhq/twenty/pull/32073))
> - Four new formula aggregates — join(), countUnique(), first(), and last() — let formulas summarize and extract values from related records. ([#32356](https://github.com/twentyhq/twenty/pull/32356))
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-07 | [Agent message header spacing (#32640)](https://github.com/twentyhq/twenty/commit/a589f23f922504084a263f02b583623e810fa22f) | Bonapara |
| 2026-12-07 | [Deny an application without a grant role instead of using its request…](https://github.com/twentyhq/twenty/commit/d43900eed6a21fbbab8222d15ff6b9b50472ac73) | prastoin |
| 2026-12-07 | [Name Meet connections after the connected Google account (#32637)](https://github.com/twentyhq/twenty/commit/98aac3537df8b8a294b86075f9ac479862cb7165) | martmull |
| 2026-12-07 | [Rank search results by object priority before text relevance (#32594)](https://github.com/twentyhq/twenty/commit/ea8dcda8aaa7c307f9c64b62e299a103798d9d28) | thomtrp |
| 2026-12-07 | [i18n - docs translations (#32638)](https://github.com/twentyhq/twenty/commit/3af41a0c878465e094ce8bdd561fb4b50b4c0dbb) | twenty-pr[bot] |
| 2026-12-07 | [Direct messages plus on hover (#32624)](https://github.com/twentyhq/twenty/commit/4ae24a8840e57a2e064cdf770f257636f90889fd) | Bonapara |
| 2026-12-07 | [i18n - translations (#32636)](https://github.com/twentyhq/twenty/commit/3f28b1095130bfb771de054afebf8349ce9f52e5) | twenty-pr[bot] |
| 2026-12-07 | [Fix “Workflow not found” after creation and avoid redundant draft cac…](https://github.com/twentyhq/twenty/commit/c6a92557cdbf04e241b77f07875e6bcf00c47631) | Weiko |
| 2026-12-07 | [Show Meet's connection as Google with the Google logo (#32632)](https://github.com/twentyhq/twenty/commit/cbc8099123e2b45973877b9a0526667411e5c2f1) | martmull |
| 2026-12-07 | [Skip local-protocol dependencies in logic function layer install (#32…](https://github.com/twentyhq/twenty/commit/a29c199888d81d6e479fb8b4cdff9fdc5186ec3a) | charlesBochet |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
