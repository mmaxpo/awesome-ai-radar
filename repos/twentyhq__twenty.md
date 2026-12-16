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
| ⭐ **Stars** | 62.3k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [186](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 15% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-12-16 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [twenty/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3919.8 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [twenty/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0)
<sub>2026-12-07 · 8d ago</sub>

> **✨ New features**
> - feat(getting-started): pin snooze and hide actions in the header ([#32426](https://github.com/twentyhq/twenty/pull/32426)) by @etiennejouan
> - feat(ai): treat a reply to Ada as a mention ([#32562](https://github.com/twentyhq/twenty/pull/32562)) by @etiennejouan
> - feat(inbox): add attention reasons, need and decision ([#32566](https://github.com/twentyhq/twenty/pull/32566)) by @etiennejouan
> **💅 Improvements & UX**
> - [agent-chat 1/3] Agent activity in chat ([#31966](https://github.com/twentyhq/twenty/pull/31966)) by @Bonapara
> …

### [sdk/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.70.0)
<sub>2026-12-07 · 8d ago</sub>

> **✨ New features**
> - feat(ai): treat a reply to Ada as a mention ([#32562](https://github.com/twentyhq/twenty/pull/32562)) by @etiennejouan
> **💅 Improvements & UX**
> - [agent-chat 1/3] Agent activity in chat ([#31966](https://github.com/twentyhq/twenty/pull/31966)) by @Bonapara
> - Retire the inbox naming flag key ([#32115](https://github.com/twentyhq/twenty/pull/32115)) by @bosiraphael
> - Raise soft Banner text contrast with step 11 colors ([#32208](https://github.com/twentyhq/twenty/pull/32208)) by @jocelyncaron
> …

### [sdk/v2.69.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.69.0)
<sub>2026-12-07 · 8d ago</sub>

> **💅 Improvements & UX**
> - Bump glob to 14.0.7 in twenty-shared and twenty-ui ([#32475](https://github.com/twentyhq/twenty/pull/32475)) by @BOHEUS
> - Run front components in a sandboxed iframe, shared with the MCP App runtime ([#32482](https://github.com/twentyhq/twenty/pull/32482)) by @FelixMalfait
> - Move field value displays into twenty-ui ([#32484](https://github.com/twentyhq/twenty/pull/32484)) by @FelixMalfait
> - Serve front components to MCP App hosts through a cached shell and signed module URLs ([#32487](https://github.com/twentyhq/twenty/pull/32487)) by @FelixMalfait
> - Move charts into twenty-ui ([#32495](https://github.com/twentyhq/twenty/pull/32495)) by @FelixMalfait
> …

### [twenty/v2.69.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.69.0)
<sub>2026-12-07 · 8d ago</sub>

> **💅 Improvements & UX**
> - Roll back a new membership when its setup fails ([#30996](https://github.com/twentyhq/twenty/pull/30996)) by @BOHEUS
> - Bump tar to 8.0.5 ([#32181](https://github.com/twentyhq/twenty/pull/32181)) by @BOHEUS
> - DMs UX improvements ([#32261](https://github.com/twentyhq/twenty/pull/32261)) by @Bonapara
> - Build the RLS workspace member predicates once per request ([#32372](https://github.com/twentyhq/twenty/pull/32372)) by @charlesBochet
> - Add suggested replies to the Send Teams Message action ([#32411](https://github.com/twentyhq/twenty/pull/32411)) by @abdulrahmancodes
> …

### [twenty/v2.68.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.68.1)
<sub>2026-12-05 · 10d ago</sub>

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
| 2026-12-15 | [i18n - translations (#33525)](https://github.com/twentyhq/twenty/commit/55b8be0aa5b01b8c3316087232a900f5b0c88558) | twenty-pr[bot] |
| 2026-12-15 | [Stop self-hosted startup from flushing mail and calendar import queue…](https://github.com/twentyhq/twenty/commit/5eb92d50e8d520e56e6871da5283c00054c10659) | FelixMalfait |
| 2026-12-15 | [i18n - translations (#33520)](https://github.com/twentyhq/twenty/commit/a288ab1b731f5022293a49913d4cd6b4ae9acf46) | twenty-pr[bot] |
| 2026-12-15 | [Unify removing connected chart filter rules (#33510)](https://github.com/twentyhq/twenty/commit/3dac307060a41a2343f70314dc2f168e0e1d23f4) | ehconitin |
| 2026-12-15 | [i18n - translations (#33519)](https://github.com/twentyhq/twenty/commit/8d0e9f31bd89b5b84a3d893a43a36cca0626b659) | twenty-pr[bot] |
| 2026-12-15 | [Use standard side panel list for dashboard filter Used by (#33512)](https://github.com/twentyhq/twenty/commit/4d9de25380a01065fd208aca70e985e77a212f96) | ehconitin |
| 2026-12-15 | [i18n - translations (#33513)](https://github.com/twentyhq/twenty/commit/e921f21c5713ecf89e0bdddddef7161cca395ac3) | twenty-pr[bot] |
| 2026-12-15 | [Add the Google Chat events resolver with its tests (#33460)](https://github.com/twentyhq/twenty/commit/6760cbc5604b532939c5f1821c34755bdcd3b6ac) | abdulrahmancodes |
| 2026-12-15 | [Declare tier1 channel support in the Teams app manifest (#33515)](https://github.com/twentyhq/twenty/commit/eb1154a1668bc39e91f6ee2a033498a8a6e38cc1) | abdulrahmancodes |
| 2026-12-15 | [Add Boolean dashboard filter UI (#33507)](https://github.com/twentyhq/twenty/commit/8bf1bce8369a4997e6db4e6644332a2fc721b7f6) | ehconitin |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
