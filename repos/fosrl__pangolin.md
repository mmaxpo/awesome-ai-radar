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
| 🐞 **Open issues + PRs** | [138](https://github.com/fosrl/pangolin/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `reverse-proxy` `wireguard` `single-sign-on` `self-hosted` `oidc` `vpn` `zero-trust` `zero-trust-network-access` `ztna` `pam` `remote-access` `ssh` `tunneling` `nat-traversal` `sase` `sso` `wireguard-vpn` `pangolin` `ai-gateway` `gateway` |
| 🕒 **Last activity** | 2026-12-18 (today) |
| 📅 **Created** | 2024-09-27 |
| 📦 **Latest release** | [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 108.3 MB |
| 🌐 **Website** | https://pangolin.net |

## 📦 Recent releases

### [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3)
<sub>2026-12-09 · 8d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Add remote node adopt, list, get and delete on integration API
> * Improve share link UI by reseting the create form and hiding disabled resources
> * Fix blueprint apply if failed due to DB error by retrying
> …

### [1.28.2](https://github.com/fosrl/pangolin/releases/tag/1.28.2)
<sub>2026-12-08 · 9d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Fix IdP device refresh on new users and roles and user deletion cleanup
> **Full Changelog**: https://github.com/fosrl/pangolin/compare/1.28.1...1.28.2
> **How to Update**
> …

### [1.28.1](https://github.com/fosrl/pangolin/releases/tag/1.28.1)
<sub>2026-12-08 · 9d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Default allow_local_site_internal_targets to true on self hosted
> **How to Update**
> > [!IMPORTANT]
> …

### [1.28.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0)
<sub>2026-12-07 · 10d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> - Add DNS-based internet traffic filtering for clients with managed block lists (Ads, Social Media, Adult Content, etc) and custom block and allow lists
> - Add a placeholder page that blocked DNS queries are redirected to (EE)
> - Add DNS query logging and analytics for clients (EE)
> …

### [1.28.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0-rc.0) _(pre-release)_
<sub>2026-12-03 · 14d ago</sub>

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
| 2026-12-17 | [Merge pull request #4359 from fosrl/dev](https://github.com/fosrl/pangolin/commit/482ccc33c6a4791d9087fb6156da03c967754101) | oschwartz10612 |
| 2026-12-17 | [Merge pull request #4350 from maximberezin97/fix/ai-gateway-machine-c…](https://github.com/fosrl/pangolin/commit/43e2eac27ba4079ef91d8603136b978a8d8e250c) | oschwartz10612 |
| 2026-12-17 | [Restrict fixed nodes](https://github.com/fosrl/pangolin/commit/ade075f8a85d08b1a4b2e8bd09286decd48abdc0) | oschwartz10612 |
| 2026-12-17 | [Merge branch 'main' into dev](https://github.com/fosrl/pangolin/commit/b729b41179010e819f40bca3c6824932328e313b) | oschwartz10612 |
| 2026-12-17 | [Merge pull request #4357 from fosrl/traefik-cert-info-first](https://github.com/fosrl/pangolin/commit/28dd0eca13d4835f2a5ed2ebbd6f6e6a13e562e1) | oschwartz10612 |
| 2026-12-17 | [Fetch certificate PEMs only for certificates that changed](https://github.com/fosrl/pangolin/commit/b02caa70ed91b3bca3d95aed77d41b406cb23333) | oschwartz10612 |
| 2026-12-17 | [Check machine client grants like canUserAccessSiteResource](https://github.com/fosrl/pangolin/commit/7ba965577b1633994c82cff8b592d253c2cf8e34) | maximberezin97 |
| 2026-12-17 | [Let granted machine clients use the private AI gateway](https://github.com/fosrl/pangolin/commit/49047815dbdb462fa36b94f231892768168915a0) | maximberezin97 |
| 2026-12-17 | [Scope status history reads to the org in the URL](https://github.com/fosrl/pangolin/commit/dac96a29374a1033ff0c0b23f8c9242c5933084a) | oschwartz10612 |
| 2026-12-17 | [Cap the array index in Docker label paths](https://github.com/fosrl/pangolin/commit/c23b6ff20ba64decbe7d405d3ccafba54791eaad) | oschwartz10612 |

[See all commits ↗](https://github.com/fosrl/pangolin/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fosrl/pangolin.git
```
