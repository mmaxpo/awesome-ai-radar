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
| 🐞 **Open issues + PRs** | [169](https://github.com/twentyhq/twenty/issues) |
| 💻 **Languages** | TypeScript 83% · MDX 15% · JavaScript 1% |
| 📜 **License** | Other |
| 🏷 **Topics** | `crm` `customer` `graphql` `marketing` `react` `sales` `typescript` `crm-system` `nestjs` `reactjs` `web` `monorepo` `open-source` `postgresql` `good-first-issue` `hacktoberfest` `javascript` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2022-12-01 |
| 📦 **Latest release** | [twenty/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0) — 2026-12-07 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 3858.4 MB |
| 🌐 **Website** | https://twenty.com |

## 📦 Recent releases

### [twenty/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.70.0)
<sub>2026-12-07 · 7d ago</sub>

> **✨ New features**
> - feat(getting-started): pin snooze and hide actions in the header ([#32426](https://github.com/twentyhq/twenty/pull/32426)) by @etiennejouan
> - feat(ai): treat a reply to Ada as a mention ([#32562](https://github.com/twentyhq/twenty/pull/32562)) by @etiennejouan
> - feat(inbox): add attention reasons, need and decision ([#32566](https://github.com/twentyhq/twenty/pull/32566)) by @etiennejouan
> **💅 Improvements & UX**
> - [agent-chat 1/3] Agent activity in chat ([#31966](https://github.com/twentyhq/twenty/pull/31966)) by @Bonapara
> …

### [sdk/v2.70.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.70.0)
<sub>2026-12-07 · 7d ago</sub>

> **✨ New features**
> - feat(ai): treat a reply to Ada as a mention ([#32562](https://github.com/twentyhq/twenty/pull/32562)) by @etiennejouan
> **💅 Improvements & UX**
> - [agent-chat 1/3] Agent activity in chat ([#31966](https://github.com/twentyhq/twenty/pull/31966)) by @Bonapara
> - Retire the inbox naming flag key ([#32115](https://github.com/twentyhq/twenty/pull/32115)) by @bosiraphael
> - Raise soft Banner text contrast with step 11 colors ([#32208](https://github.com/twentyhq/twenty/pull/32208)) by @jocelyncaron
> …

### [sdk/v2.69.0](https://github.com/twentyhq/twenty/releases/tag/sdk/v2.69.0)
<sub>2026-12-07 · 7d ago</sub>

> **💅 Improvements & UX**
> - Bump glob to 14.0.7 in twenty-shared and twenty-ui ([#32475](https://github.com/twentyhq/twenty/pull/32475)) by @BOHEUS
> - Run front components in a sandboxed iframe, shared with the MCP App runtime ([#32482](https://github.com/twentyhq/twenty/pull/32482)) by @FelixMalfait
> - Move field value displays into twenty-ui ([#32484](https://github.com/twentyhq/twenty/pull/32484)) by @FelixMalfait
> - Serve front components to MCP App hosts through a cached shell and signed module URLs ([#32487](https://github.com/twentyhq/twenty/pull/32487)) by @FelixMalfait
> - Move charts into twenty-ui ([#32495](https://github.com/twentyhq/twenty/pull/32495)) by @FelixMalfait
> …

### [twenty/v2.69.0](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.69.0)
<sub>2026-12-07 · 7d ago</sub>

> **💅 Improvements & UX**
> - Roll back a new membership when its setup fails ([#30996](https://github.com/twentyhq/twenty/pull/30996)) by @BOHEUS
> - Bump tar to 8.0.5 ([#32181](https://github.com/twentyhq/twenty/pull/32181)) by @BOHEUS
> - DMs UX improvements ([#32261](https://github.com/twentyhq/twenty/pull/32261)) by @Bonapara
> - Build the RLS workspace member predicates once per request ([#32372](https://github.com/twentyhq/twenty/pull/32372)) by @charlesBochet
> - Add suggested replies to the Send Teams Message action ([#32411](https://github.com/twentyhq/twenty/pull/32411)) by @abdulrahmancodes
> …

### [twenty/v2.68.1](https://github.com/twentyhq/twenty/releases/tag/twenty/v2.68.1)
<sub>2026-12-05 · 9d ago</sub>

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
| 2026-12-14 | [Settings — Show member roles and make them searchable (#32451)](https://github.com/twentyhq/twenty/commit/8f77c52463cdbba53083e5497785623cf61e4853) | jocelyncaron |
| 2026-12-14 | [Make jotai family keys independent of property order (#33334)](https://github.com/twentyhq/twenty/commit/6842a72fafd8626547daf5e18df0755515c74a18) | bosiraphael |
| 2026-12-14 | [Remove UNIPILE_SERVICE_API_KEY from the LinkedIn and WhatsApp apps (#…](https://github.com/twentyhq/twenty/commit/ff546f5d4dec36aae26f672d844951c55a6ebb3e) | martmull |
| 2026-12-14 | [Validate the generate-text REST body (#33332)](https://github.com/twentyhq/twenty/commit/bfc3976e879a67bb2f125b9181a4849a59fb279b) | thomtrp |
| 2026-12-14 | [Fix keyboard navigation on Kanban boards (#33330)](https://github.com/twentyhq/twenty/commit/e7fb7104c9fbfae7ed40710e1017aa9664eb6119) | bosiraphael |
| 2026-12-14 | [Let the new field form AI set up relations (#33323)](https://github.com/twentyhq/twenty/commit/1c45a1bbe75e958d6e5e9a7372717de111e5668c) | thomtrp |
| 2026-12-14 | [Load rows only for the active group tab in tables and lists (#33326)](https://github.com/twentyhq/twenty/commit/a635aa04ddee649ef3793cadc4ff482959a66a72) | Weiko |
| 2026-12-14 | [Skip unused totalCount on ungrouped list pages (#33329)](https://github.com/twentyhq/twenty/commit/342a3e5d8dd719cb77d61de9e179c9999c3c180d) | Weiko |
| 2026-12-14 | [LinkedIn and WhatsApp apps: drop the app name from workflow action la…](https://github.com/twentyhq/twenty/commit/dbe414ebaf26c6275ff86baa170e7edd1630290f) | martmull |
| 2026-12-14 | [Stop rendering markdown images in AI chat (#33331)](https://github.com/twentyhq/twenty/commit/f914fe8eaedc9b36bca2b316847b96e77c5cba2f) | thomtrp |

[See all commits ↗](https://github.com/twentyhq/twenty/commits)

## ⬇️ Get it

```bash
git clone https://github.com/twentyhq/twenty.git
```
