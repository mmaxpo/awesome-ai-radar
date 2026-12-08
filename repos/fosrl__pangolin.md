# fosrl/pangolin

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/fosrl/pangolin)

> Open-source reverse proxy and VPN replacement built on WireGuard®. Give users access to private apps, servers, and AI models from anywhere, by role, without opening ports.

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
| ⭐ **Stars** | 24.2k |
| 🍴 **Forks** | 894 |
| 🐞 **Open issues + PRs** | [150](https://github.com/fosrl/pangolin/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `reverse-proxy` `wireguard` `single-sign-on` `self-hosted` `oidc` `vpn` `zero-trust` `zero-trust-network-access` `ztna` `pam` `remote-access` `ssh` `tunneling` `nat-traversal` `sase` `sso` `wireguard-vpn` `pangolin` `ai-gateway` `gateway` |
| 🕒 **Last activity** | 2026-12-08 (today) |
| 📅 **Created** | 2024-09-27 |
| 📦 **Latest release** | [1.28.1](https://github.com/fosrl/pangolin/releases/tag/1.28.1) — 2026-12-08 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 105.1 MB |
| 🌐 **Website** | https://pangolin.net |

## 📦 Recent releases

### [1.28.1](https://github.com/fosrl/pangolin/releases/tag/1.28.1)
<sub>2026-12-08 · today</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Default allow_local_site_internal_targets to true on self hosted
> **How to Update**
> > [!IMPORTANT]
> …

### [1.28.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0)
<sub>2026-12-07 · today</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> - Add DNS-based internet traffic filtering for clients with managed block lists (Ads, Social Media, Adult Content, etc) and custom block and allow lists
> - Add a placeholder page that blocked DNS queries are redirected to (EE)
> - Add DNS query logging and analytics for clients (EE)
> …

### [1.28.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0-rc.0) _(pre-release)_
<sub>2026-12-03 · 4d ago</sub>

> **RC**
> A Release Candidate (RC) is a near-final software version, stable but undergoing last tests before official release. It has all features and no known bugs.
> * Users: Use cautiously due to potential undiscovered bugs. Not for critical systems unless prepared for issues. Report bugs.
> * Developers/Testers: Perform crucial final validation and thorough testing, especially of recent changes, to catch last-minute major issues.
> * Backup: Always back up data before installing an RC to allow rollback if problems arise.
> * Feedback: Provide feedback; it's vital for a robust final release.
> …

### [1.27.2](https://github.com/fosrl/pangolin/releases/tag/1.27.2)
<sub>2026-11-30 · 7d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.27: Managed Client Settings, Per-Org Client Settings](https://pangolin.net/news/1-27-release)
> **What's Changed**
> - Add `MIGRATION_BACKUP_RETENTION` to limit how many SQLite migration backups are kept
> - Add individual event fields like {{orgId}} to HTTP log streaming templates
> - Add `traefikdisable_http_config` to turn off the Traefik HTTP config endpoint
> …

### [1.27.1](https://github.com/fosrl/pangolin/releases/tag/1.27.1)
<sub>2026-11-20 · 17d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.27: Managed Client Settings, Per-Org Client Settings](https://pangolin.net/news/1-27-release)
> **What' Changed**
> * Fix change CSS input not appearing in UI
> * Fix IDP across multiple orgs breaking wildcard resources with custom auth pages
> **Full Changelog**: https://github.com/fosrl/pangolin/compare/1.27.0...1.27.1
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-08 | [Merge pull request #4279 from fosrl/dev](https://github.com/fosrl/pangolin/commit/5cf2441b585aa85a90f9d7564acd099c0e209a15) | oschwartz10612 |
| 2026-12-08 | [Support disabling jit mode](https://github.com/fosrl/pangolin/commit/a6d6d663f671a7f835512d44d6cd779832949720) | oschwartz10612 |
| 2026-12-08 | [Merge pull request #4278 from fosrl/dev](https://github.com/fosrl/pangolin/commit/1e1a3ed799f353bebc4b9c89d971690a0d741d1c) | oschwartz10612 |
| 2026-12-08 | [Default allow_local_site_internal_targets to true on self hosted](https://github.com/fosrl/pangolin/commit/68d4576caf05a9fc1a7520248886d57461200e27) | oschwartz10612 |
| 2026-12-07 | [Merge pull request #4268 from fosrl/dev](https://github.com/fosrl/pangolin/commit/8d109690f73e254c2a14525010d328f806d70853) | oschwartz10612 |
| 2026-12-07 | [Merge branch 'main' into dev](https://github.com/fosrl/pangolin/commit/6b7a23360d3a7b2db3338aed1d3fd00d50f885af) | oschwartz10612 |
| 2026-12-07 | [Merge pull request #4269 from fosrl/translations/2026-12-07](https://github.com/fosrl/pangolin/commit/2ebecabbfa3e529ad318ef517dfe93799424e110) | oschwartz10612 |
| 2026-12-07 | [Translate 176 new dashboard strings across all locales](https://github.com/fosrl/pangolin/commit/a176d18d8783e7d9376ce01381b44ab446935949) | oschwartz10612 |
| 2026-12-07 | [Check local site targets by resolved address](https://github.com/fosrl/pangolin/commit/8913cbef97054e8e555e15d4291aa17f38eb66d8) | oschwartz10612 |
| 2026-12-07 | [update readme](https://github.com/fosrl/pangolin/commit/fd8d77f7527a55dc884f3e37a9306d5a22da76e7) | miloschwartz |

[See all commits ↗](https://github.com/fosrl/pangolin/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fosrl/pangolin.git
```
