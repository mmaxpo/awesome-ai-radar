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
| ⭐ **Stars** | 62.2k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [141](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 15% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [twenty/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3760.8 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [twenty/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0)
<sub>2026-12-07 · 6d ago</sub>

> **✨ New features**
> - feat(getting-started): pin snooze and hide actions in the header ([#32426](https://github.com/twentyhq/twenty/pull/32426)) by @etiennejouan
> - feat(ai): treat a reply to Ada as a mention ([#32562](https://github.com/twentyhq/twenty/pull/32562)) by @etiennejouan
> - feat(inbox): add attention reasons, need and decision ([#32566](https://github.com/twentyhq/twenty/pull/32566)) by @etiennejouan
> **💅 Improvements & UX**
> - [agent-chat 1/3] Agent activity in chat ([#31966](https://github.com/twentyhq/twenty/pull/31966)) by @Bonapara
> …

### [sdk/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.70.0)
<sub>2026-12-07 · 6d ago</sub>

> **✨ New features**
> - feat(ai): treat a reply to Ada as a mention ([#32562](https://github.com/twentyhq/twenty/pull/32562)) by @etiennejouan
> **💅 Improvements & UX**
> - [agent-chat 1/3] Agent activity in chat ([#31966](https://github.com/twentyhq/twenty/pull/31966)) by @Bonapara
> - Retire the inbox naming flag key ([#32115](https://github.com/twentyhq/twenty/pull/32115)) by @bosiraphael
> - Raise soft Banner text contrast with step 11 colors ([#32208](https://github.com/twentyhq/twenty/pull/32208)) by @jocelyncaron
> …

### [sdk/v2.69.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.69.0)
<sub>2026-12-07 · 6d ago</sub>

> **💅 Improvements & UX**
> - Bump glob to 14.0.7 in twenty-shared and twenty-ui ([#32475](https://github.com/twentyhq/twenty/pull/32475)) by @BOHEUS
> - Run front components in a sandboxed iframe, shared with the MCP App runtime ([#32482](https://github.com/twentyhq/twenty/pull/32482)) by @FelixMalfait
> - Move field value displays into twenty-ui ([#32484](https://github.com/twentyhq/twenty/pull/32484)) by @FelixMalfait
> - Serve front components to MCP App hosts through a cached shell and signed module URLs ([#32487](https://github.com/twentyhq/twenty/pull/32487)) by @FelixMalfait
> - Move charts into twenty-ui ([#32495](https://github.com/twentyhq/twenty/pull/32495)) by @FelixMalfait
> …

### [twenty/v2.69.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.69.0)
<sub>2026-12-07 · 6d ago</sub>

> **💅 Improvements & UX**
> - Roll back a new membership when its setup fails ([#30996](https://github.com/twentyhq/twenty/pull/30996)) by @BOHEUS
> - Bump tar to 8.0.5 ([#32181](https://github.com/twentyhq/twenty/pull/32181)) by @BOHEUS
> - DMs UX improvements ([#32261](https://github.com/twentyhq/twenty/pull/32261)) by @Bonapara
> - Build the RLS workspace member predicates once per request ([#32372](https://github.com/twentyhq/twenty/pull/32372)) by @charlesBochet
> - Add suggested replies to the Send Teams Message action ([#32411](https://github.com/twentyhq/twenty/pull/32411)) by @abdulrahmancodes
> …

### [twenty/v2.68.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.68.1)
<sub>2026-12-05 · 8d ago</sub>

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
| 2026-12-13 | [Refuse member-held application tokens on app billing (#33212)](https://github.com/twentyhq/twenty/commit/3d5f7ec4d152213c028925dc6a1c8a56971ab417) | charlesBochet |
| 2026-12-13 | [i18n - docs translations (#33227)](https://github.com/twentyhq/twenty/commit/781724162647181776be6f4c0cea8d6b1d2f18fd) | twenty-pr[bot] |
| 2026-12-13 | [Clarify which app dev syncs skip permission approval (#33224)](https://github.com/twentyhq/twenty/commit/efc9e8672c8358f7074889e6ae19b6a9e3ae4edb) | prastoin |
| 2026-12-13 | [Let logic function Lambdas run inside a VPC (#33128)](https://github.com/twentyhq/twenty/commit/42abf1aa106264c41b2c00bda48a00b8334b1b4d) | prastoin |
| 2026-12-12 | [i18n - translations (#33219)](https://github.com/twentyhq/twenty/commit/9eaf59b93b770d999bfb4e65e68791ef22ac349f) | twenty-pr[bot] |
| 2026-12-12 | [Remove the chat direct message and access rule feature flags (#33169)](https://github.com/twentyhq/twenty/commit/2d077959b424944884170a07a156c1a3979dba8f) | charlesBochet |
| 2026-12-12 | [Link records through junction fields in workflow Create/Update Record…](https://github.com/twentyhq/twenty/commit/b83e68bc584ee3931b8da2827bb98a9eb8dd32c6) | FelixMalfait |
| 2026-12-12 | [Fix small MCP tool gaps: view column position, clearing overrides, hi…](https://github.com/twentyhq/twenty/commit/4f299072b8f3b688ba90f55429d93e7f02caaef7) | FelixMalfait |
| 2026-12-12 | [Fetch only identifier fields for records loaded just to be displayed …](https://github.com/twentyhq/twenty/commit/1123157328040b6b12eb7814cdea945a77bedec0) | FelixMalfait |
| 2026-12-12 | [Rename full-set role tools to set_ (set_object_permissions, set_row_l…](https://github.com/twentyhq/twenty/commit/5fad1214e99772690093cc942e4e220bd1a92c29) | FelixMalfait |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
