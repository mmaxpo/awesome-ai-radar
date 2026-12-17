# fosrl/pangolin

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/fosrl/pangolin)

> Open-source reverse proxy and VPN replacement built on WireGuard®. Identity-aware, zero-trust access to private apps, servers, and AI models from anywhere, without opening ports.

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🧰 Open-source utilities |
| **Project** | — |
| **Why it's worth a look** | Self-hosted zero-trust VPN and reverse proxy (WireGuard) |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 24.3k |
| 🍴 **Forks** | 918 |
| 🐞 **Open issues + PRs** | [140](https://github.com/fosrl/pangolin/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `reverse-proxy` `wireguard` `single-sign-on` `self-hosted` `oidc` `vpn` `zero-trust` `zero-trust-network-access` `ztna` `pam` `remote-access` `ssh` `tunneling` `nat-traversal` `sase` `sso` `wireguard-vpn` `pangolin` `ai-gateway` `gateway` |
| 🕒 **Last activity** | 2026-12-17 (today) |
| 📅 **Created** | 2024-09-27 |
| 📦 **Latest release** | [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 108.1 MB |
| 🌐 **Website** | https://pangolin.net |

## 📦 Recent releases

### [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3)
<sub>2026-12-09 · 7d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Add remote node adopt, list, get and delete on integration API
> * Improve share link UI by reseting the create form and hiding disabled resources
> * Fix blueprint apply if failed due to DB error by retrying
> …

### [1.28.2](https://github.com/fosrl/pangolin/releases/tag/1.28.2)
<sub>2026-12-08 · 8d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Fix IdP device refresh on new users and roles and user deletion cleanup
> **Full Changelog**: https://github.com/fosrl/pangolin/compare/1.28.1...1.28.2
> **How to Update**
> …

### [1.28.1](https://github.com/fosrl/pangolin/releases/tag/1.28.1)
<sub>2026-12-08 · 8d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Default allow_local_site_internal_targets to true on self hosted
> **How to Update**
> > [!IMPORTANT]
> …

### [1.28.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0)
<sub>2026-12-07 · 9d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> - Add DNS-based internet traffic filtering for clients with managed block lists (Ads, Social Media, Adult Content, etc) and custom block and allow lists
> - Add a placeholder page that blocked DNS queries are redirected to (EE)
> - Add DNS query logging and analytics for clients (EE)
> …

### [1.28.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0-rc.0) _(pre-release)_
<sub>2026-12-03 · 13d ago</sub>

> **RC**
> A Release Candidate (RC) is a near-final software version, stable but undergoing last tests before official release. It has all features and no known bugs.
> * Users: Use cautiously due to potential undiscovered bugs. Not for critical systems unless prepared for issues. Report bugs.
> * Developers/Testers: Perform crucial final validation and thorough testing, especially of recent changes, to catch last-minute major issues.
> * Backup: Always back up data before installing an RC to allow rollback if problems arise.
> * Feedback: Provide feedback; it's vital for a robust final release.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-16 | [Merge pull request #4348 from fosrl/dev](https://github.com/fosrl/pangolin/commit/502d269057526de98f31e4e6a5a073fffe9f9bb8) | oschwartz10612 |
| 2026-12-16 | [Update lock](https://github.com/fosrl/pangolin/commit/392019009e4b1365ede507d7422f20a57babe64f) | oschwartz10612 |
| 2026-12-16 | [translations: run translation pass for all locales](https://github.com/fosrl/pangolin/commit/126baed91828b96616d366702a19f5283e1ef96a) | oschwartz10612 |
| 2026-12-16 | [Merge pull request #4347 from fosrl/dev](https://github.com/fosrl/pangolin/commit/a0534e14cc7c470fcfba4eb1667cf2c2753f5f5e) | oschwartz10612 |
| 2026-12-16 | [add env var support for assistant api key](https://github.com/fosrl/pangolin/commit/8c1e47c89e8dc405301b04a35ff8ad859226f036) | miloschwartz |
| 2026-12-16 | [Merge pull request #4346 from fosrl/cloud-assistant](https://github.com/fosrl/pangolin/commit/821cf22b590560b85c4c12570b550ae55dd8d427) | miloschwartz |
| 2026-12-16 | [use sidepanel and add analytics](https://github.com/fosrl/pangolin/commit/83714a505dd6ed7e4206c4e84f7e72fede04998d) | miloschwartz |
| 2026-12-16 | [feat: postgres.pool.primary_session_settings to stop SETs pinning RDS…](https://github.com/fosrl/pangolin/commit/fcd450957b61b1b2ecd049fca7af727497f21edf) | oschwartz10612 |
| 2026-12-16 | [Merge branch 'fix/set-admin-credentials-keep-sso-admins' into dev](https://github.com/fosrl/pangolin/commit/9e06a8357c56f40879174f5dffbb4d46878a5976) | oschwartz10612 |
| 2026-12-16 | [docs assistant added](https://github.com/fosrl/pangolin/commit/ddea3d93f7dee226d316c1474538001a65efc199) | miloschwartz |

[See all commits ↗](https://github.com/fosrl/pangolin/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fosrl/pangolin.git
```
