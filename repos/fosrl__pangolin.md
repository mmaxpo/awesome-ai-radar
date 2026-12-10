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
| 🍴 **Forks** | 899 |
| 🐞 **Open issues + PRs** | [137](https://github.com/fosrl/pangolin/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `reverse-proxy` `wireguard` `single-sign-on` `self-hosted` `oidc` `vpn` `zero-trust` `zero-trust-network-access` `ztna` `pam` `remote-access` `ssh` `tunneling` `nat-traversal` `sase` `sso` `wireguard-vpn` `pangolin` `ai-gateway` `gateway` |
| 🕒 **Last activity** | 2026-12-10 (today) |
| 📅 **Created** | 2024-09-27 |
| 📦 **Latest release** | [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 105.2 MB |
| 🌐 **Website** | https://pangolin.net |

## 📦 Recent releases

### [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3)
<sub>2026-12-09 · yesterday</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Add remote node adopt, list, get and delete on integration API
> * Improve share link UI by reseting the create form and hiding disabled resources
> * Fix blueprint apply if failed due to DB error by retrying
> …

### [1.28.2](https://github.com/fosrl/pangolin/releases/tag/1.28.2)
<sub>2026-12-08 · yesterday</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Fix IdP device refresh on new users and roles and user deletion cleanup
> **Full Changelog**: https://github.com/fosrl/pangolin/compare/1.28.1...1.28.2
> **How to Update**
> …

### [1.28.1](https://github.com/fosrl/pangolin/releases/tag/1.28.1)
<sub>2026-12-08 · 2d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Default allow_local_site_internal_targets to true on self hosted
> **How to Update**
> > [!IMPORTANT]
> …

### [1.28.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0)
<sub>2026-12-07 · 2d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> - Add DNS-based internet traffic filtering for clients with managed block lists (Ads, Social Media, Adult Content, etc) and custom block and allow lists
> - Add a placeholder page that blocked DNS queries are redirected to (EE)
> - Add DNS query logging and analytics for clients (EE)
> …

### [1.28.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0-rc.0) _(pre-release)_
<sub>2026-12-03 · 6d ago</sub>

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
| 2026-12-10 | [Merge pull request #4251 from NginxL/fix/config-dir-permissions](https://github.com/fosrl/pangolin/commit/9b1ae329c4578342315902b9d5101382eccacf90) | oschwartz10612 |
| 2026-12-10 | [Only set the config directory's mode when creating it](https://github.com/fosrl/pangolin/commit/fa120297f74850670cef1b446ad89c5c81027a52) | oschwartz10612 |
| 2026-12-09 | [Merge pull request #4300 from fosrl/dev](https://github.com/fosrl/pangolin/commit/86d76bdc56fb1798adc145b2836b7fe428e91f61) | oschwartz10612 |
| 2026-12-09 | [Send newt's public key with proxy mapping updates](https://github.com/fosrl/pangolin/commit/dd40034c7a0599f5e88c067f3bec65bee07949de) | oschwartz10612 |
| 2026-12-09 | [Skip association writes when a hole punch changes nothing](https://github.com/fosrl/pangolin/commit/834e920034c574271a5491f687fead1279acf50f) | oschwartz10612 |
| 2026-12-09 | [Send site public keys with relay destinations](https://github.com/fosrl/pangolin/commit/fc88bbcb2dfab49991a51fa83b7cb6490df35bbd) | oschwartz10612 |
| 2026-12-09 | [Merge pull request #4294 from fosrl/dev](https://github.com/fosrl/pangolin/commit/3c07287f6c4e83177189ea9ff51facbaaf11220e) | oschwartz10612 |
| 2026-12-09 | [Translate remote node action labels](https://github.com/fosrl/pangolin/commit/7cdb5fd301b950068793761a727a7f9b3fe6f6ec) | oschwartz10612 |
| 2026-12-09 | [Merge branch 'main' into dev](https://github.com/fosrl/pangolin/commit/dea4aad4d2cb83e0022329e80548e06d473ba451) | oschwartz10612 |
| 2026-12-09 | [Isolate bad rows in connection log flush and retry blueprint apply](https://github.com/fosrl/pangolin/commit/b2fe001f1e3dfc8be4eda7303c9a47ab04459198) | oschwartz10612 |

[See all commits ↗](https://github.com/fosrl/pangolin/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fosrl/pangolin.git
```
