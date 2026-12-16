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
| 🍴 **Forks** | 911 |
| 🐞 **Open issues + PRs** | [143](https://github.com/fosrl/pangolin/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `reverse-proxy` `wireguard` `single-sign-on` `self-hosted` `oidc` `vpn` `zero-trust` `zero-trust-network-access` `ztna` `pam` `remote-access` `ssh` `tunneling` `nat-traversal` `sase` `sso` `wireguard-vpn` `pangolin` `ai-gateway` `gateway` |
| 🕒 **Last activity** | 2026-12-15 (today) |
| 📅 **Created** | 2024-09-27 |
| 📦 **Latest release** | [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 107.3 MB |
| 🌐 **Website** | https://pangolin.net |

## 📦 Recent releases

### [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3)
<sub>2026-12-09 · 6d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Add remote node adopt, list, get and delete on integration API
> * Improve share link UI by reseting the create form and hiding disabled resources
> * Fix blueprint apply if failed due to DB error by retrying
> …

### [1.28.2](https://github.com/fosrl/pangolin/releases/tag/1.28.2)
<sub>2026-12-08 · 7d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Fix IdP device refresh on new users and roles and user deletion cleanup
> **Full Changelog**: https://github.com/fosrl/pangolin/compare/1.28.1...1.28.2
> **How to Update**
> …

### [1.28.1](https://github.com/fosrl/pangolin/releases/tag/1.28.1)
<sub>2026-12-08 · 7d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Default allow_local_site_internal_targets to true on self hosted
> **How to Update**
> > [!IMPORTANT]
> …

### [1.28.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0)
<sub>2026-12-07 · 8d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> - Add DNS-based internet traffic filtering for clients with managed block lists (Ads, Social Media, Adult Content, etc) and custom block and allow lists
> - Add a placeholder page that blocked DNS queries are redirected to (EE)
> - Add DNS query logging and analytics for clients (EE)
> …

### [1.28.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0-rc.0) _(pre-release)_
<sub>2026-12-03 · 12d ago</sub>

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
| 2026-12-15 | [Merge pull request #4342 from fosrl/dev](https://github.com/fosrl/pangolin/commit/621598624a70c110fb7543cb81b85600db38e59f) | oschwartz10612 |
| 2026-12-15 | [Delete old peers](https://github.com/fosrl/pangolin/commit/49a4dc22376447df87f9389fa31a05abf9b1f001) | oschwartz10612 |
| 2026-12-15 | [Merge pull request #4340 from fosrl/dev](https://github.com/fosrl/pangolin/commit/75c6f4b741e76f3223716edb173a28cb42eef21c) | oschwartz10612 |
| 2026-12-15 | [More granular control over cross pop routing](https://github.com/fosrl/pangolin/commit/cd95ab5e2ef641f8132cbe1d1b705f0863bdc695) | oschwartz10612 |
| 2026-12-15 | [Use custom auth header](https://github.com/fosrl/pangolin/commit/937b5c17d30275cac7fc31dbfeca09c41881aaa2) | oschwartz10612 |
| 2026-12-15 | [Cross pop ai relay](https://github.com/fosrl/pangolin/commit/da83c4d117a8c08a47ac2bf560f756958987c20c) | oschwartz10612 |
| 2026-12-15 | [Merge pull request #4338 from fosrl/dev](https://github.com/fosrl/pangolin/commit/a927a913c7d130ef55e03aca9030306b1266748a) | oschwartz10612 |
| 2026-12-15 | [Disable ws server on pops](https://github.com/fosrl/pangolin/commit/99d8b8851bd211e22be35bb43fc7961f0ad54ffa) | oschwartz10612 |
| 2026-12-15 | [Send keep alives](https://github.com/fosrl/pangolin/commit/4c135639c0b89f81fac25b191c466245fa4cfc29) | oschwartz10612 |
| 2026-12-15 | [Invalidate longer cache for verify session](https://github.com/fosrl/pangolin/commit/67a8ca478df106c08097b02f02fc6b1078c84b2f) | oschwartz10612 |

[See all commits ↗](https://github.com/fosrl/pangolin/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fosrl/pangolin.git
```
