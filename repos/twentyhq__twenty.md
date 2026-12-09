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
| ⭐ **Stars** | 62.1k |
| 🍴 **Forks** | 10.4k |
| 🐞 **Open issues + PRs** | [153](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 15% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [twenty/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3745.3 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [twenty/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0)
<sub>2026-12-07 · 2d ago</sub>

> **✨ New features**
> - feat(getting-started): pin snooze and hide actions in the header ([#32426](https://github.com/twentyhq/twenty/pull/32426)) by @etiennejouan
> - feat(ai): treat a reply to Ada as a mention ([#32562](https://github.com/twentyhq/twenty/pull/32562)) by @etiennejouan
> - feat(inbox): add attention reasons, need and decision ([#32566](https://github.com/twentyhq/twenty/pull/32566)) by @etiennejouan
> **💅 Improvements & UX**
> - [agent-chat 1/3] Agent activity in chat ([#31966](https://github.com/twentyhq/twenty/pull/31966)) by @Bonapara
> …

### [sdk/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.70.0)
<sub>2026-12-07 · 2d ago</sub>

> **✨ New features**
> - feat(ai): treat a reply to Ada as a mention ([#32562](https://github.com/twentyhq/twenty/pull/32562)) by @etiennejouan
> **💅 Improvements & UX**
> - [agent-chat 1/3] Agent activity in chat ([#31966](https://github.com/twentyhq/twenty/pull/31966)) by @Bonapara
> - Retire the inbox naming flag key ([#32115](https://github.com/twentyhq/twenty/pull/32115)) by @bosiraphael
> - Raise soft Banner text contrast with step 11 colors ([#32208](https://github.com/twentyhq/twenty/pull/32208)) by @jocelyncaron
> …

### [sdk/v2.69.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.69.0)
<sub>2026-12-07 · 2d ago</sub>

> **💅 Improvements & UX**
> - Bump glob to 14.0.7 in twenty-shared and twenty-ui ([#32475](https://github.com/twentyhq/twenty/pull/32475)) by @BOHEUS
> - Run front components in a sandboxed iframe, shared with the MCP App runtime ([#32482](https://github.com/twentyhq/twenty/pull/32482)) by @FelixMalfait
> - Move field value displays into twenty-ui ([#32484](https://github.com/twentyhq/twenty/pull/32484)) by @FelixMalfait
> - Serve front components to MCP App hosts through a cached shell and signed module URLs ([#32487](https://github.com/twentyhq/twenty/pull/32487)) by @FelixMalfait
> - Move charts into twenty-ui ([#32495](https://github.com/twentyhq/twenty/pull/32495)) by @FelixMalfait
> …

### [twenty/v2.69.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.69.0)
<sub>2026-12-07 · 2d ago</sub>

> **💅 Improvements & UX**
> - Roll back a new membership when its setup fails ([#30996](https://github.com/twentyhq/twenty/pull/30996)) by @BOHEUS
> - Bump tar to 8.0.5 ([#32181](https://github.com/twentyhq/twenty/pull/32181)) by @BOHEUS
> - DMs UX improvements ([#32261](https://github.com/twentyhq/twenty/pull/32261)) by @Bonapara
> - Build the RLS workspace member predicates once per request ([#32372](https://github.com/twentyhq/twenty/pull/32372)) by @charlesBochet
> - Add suggested replies to the Send Teams Message action ([#32411](https://github.com/twentyhq/twenty/pull/32411)) by @abdulrahmancodes
> …

### [twenty/v2.68.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.68.1)
<sub>2026-12-05 · 4d ago</sub>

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
| 2026-12-09 | [Bump whatsapp version (#32916)](https://github.com/twentyhq/twenty/commit/69a0aeb83ca843b56db4f6a856948c2f199f505c) | martmull |
| 2026-12-09 | [i18n - docs translations (#32917)](https://github.com/twentyhq/twenty/commit/3d8a93a7fe862272ee984ed81b3216682d3fcc5c) | twenty-pr[bot] |
| 2026-12-09 | [Skip unchanged files when applying an app (#32784)](https://github.com/twentyhq/twenty/commit/d808593e5db8481f480358f5eed4b9b82736f901) | martmull |
| 2026-12-09 | [i18n - translations (#32915)](https://github.com/twentyhq/twenty/commit/e43ddda4758260c405e6476d0b7d9a1dd7aeae07) | twenty-pr[bot] |
| 2026-12-09 | [fix(ai): let Ada reply without Jev when the message is clearly for it…](https://github.com/twentyhq/twenty/commit/7f45533ba806a1d8c73b504a3e41c643d72ea114) | etiennejouan |
| 2026-12-09 | [i18n - translations (#32905)](https://github.com/twentyhq/twenty/commit/319bbc63b9dd774bf27605627c2c9894550720f5) | twenty-pr[bot] |
| 2026-12-09 | [Mask the WhatsApp account phone number in settings (#32907)](https://github.com/twentyhq/twenty/commit/5aae711e39e7ec21f0300b1b099c4afaccd3708a) | martmull |
| 2026-12-09 | [feat(inbox): add per-key notification settings [BREAKING_CHANGE] (#32…](https://github.com/twentyhq/twenty/commit/fd4380696ea215e2e360cd1e30f3621ab90cad83) | etiennejouan |
| 2026-12-09 | [Switch or create the dashboard date filter of a connected chart rule …](https://github.com/twentyhq/twenty/commit/e51f6592709e001da66d75c233a0471af1fd6af0) | ehconitin |
| 2026-12-09 | [Let app workflow actions take files as input (#32894)](https://github.com/twentyhq/twenty/commit/678d81ed629411820e1f96402996af1248f3f6ae) | martmull |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
