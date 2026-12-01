# fosrl/pangolin

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/fosrl/pangolin)

> Modern networking and security platform providing secure access and connectivity to apps, infrastructure, and AI workloads. Connect and protect your users.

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
| ⭐ **Stars** | 24.1k |
| 🍴 **Forks** | 876 |
| 🐞 **Open issues + PRs** | [137](https://github.com/fosrl/pangolin/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `reverse-proxy` `wireguard` `single-sign-on` `self-hosted` `oidc` `vpn` `zero-trust` `zero-trust-network-access` `ztna` `pam` `remote-access` `ssh` `tunneling` `nat-traversal` `sase` `sso` `wireguard-vpn` `pangolin` `ai-gateway` `gateway` |
| 🕒 **Last activity** | 2026-12-01 (today) |
| 📅 **Created** | 2024-09-27 |
| 📦 **Latest release** | [1.27.2](https://github.com/fosrl/pangolin/releases/tag/1.27.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 104.3 MB |
| 🌐 **Website** | https://pangolin.net |

## 📦 Recent releases

### [1.27.2](https://github.com/fosrl/pangolin/releases/tag/1.27.2)
<sub>2026-11-30 · yesterday</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.27: Managed Client Settings, Per-Org Client Settings](https://pangolin.net/news/1-27-release)
> **What's Changed**
> - Add `MIGRATION_BACKUP_RETENTION` to limit how many SQLite migration backups are kept
> - Add individual event fields like {{orgId}} to HTTP log streaming templates
> - Add `traefikdisable_http_config` to turn off the Traefik HTTP config endpoint
> …

### [1.27.1](https://github.com/fosrl/pangolin/releases/tag/1.27.1)
<sub>2026-11-20 · 11d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.27: Managed Client Settings, Per-Org Client Settings](https://pangolin.net/news/1-27-release)
> **What' Changed**
> * Fix change CSS input not appearing in UI
> * Fix IDP across multiple orgs breaking wildcard resources with custom auth pages
> **Full Changelog**: https://github.com/fosrl/pangolin/compare/1.27.0...1.27.1
> …

### [1.27.0](https://github.com/fosrl/pangolin/releases/tag/1.27.0)
<sub>2026-11-19 · 12d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.27: Managed Client Settings, Per-Org Client Settings](https://pangolin.net/news/1-27-release)
> **What’s Changed**
> - Add ability to enforce client (user device) settings on a per-role basis (EE)
> - Add support for selecting labels for alert rules
> - Add custom css to branding
> …

### [1.27.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.27.0-rc.0) _(pre-release)_
<sub>2026-11-18 · 13d ago</sub>

> **RC**
> A Release Candidate (RC) is a near-final software version, stable but undergoing last tests before official release. It has all features and no known bugs.
> * Users: Use cautiously due to potential undiscovered bugs. Not for critical systems unless prepared for issues. Report bugs.
> * Developers/Testers: Perform crucial final validation and thorough testing, especially of recent changes, to catch last-minute major issues.
> * Backup: Always back up data before installing an RC to allow rollback if problems arise.
> * Feedback: Provide feedback; it's vital for a robust final release.
> …

### [1.26.0](https://github.com/fosrl/pangolin/releases/tag/1.26.0)
<sub>2026-11-04 · 27d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.26: Session Management, SSH Logs, and Auto Windows Updates](https://pangolin.net/news/1-26-release)
> **What’s Changed**
> * Add option to add additional DNS records on delegated domains with Pangolin DNS (EE)
> * Add optional match on base wildcard domains
> * Add continuous session revalidation for OIDC IdPs using refresh tokens (EE)
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-01 | [Merge pull request #4113 from MauryaQbit/fix/4110-ai-gateway-relay-he…](https://github.com/fosrl/pangolin/commit/9853187dc2839fa1dd34012c6d4dea2f295c2de7) | oschwartz10612 |
| 2026-11-30 | [Merge pull request #4205 from fosrl/dev](https://github.com/fosrl/pangolin/commit/1a4296fc2b3681a168f2f96a5774ada2c220951f) | oschwartz10612 |
| 2026-11-30 | [Fix test](https://github.com/fosrl/pangolin/commit/6143adb48724003b2a7beeee44129d7a4a613f7c) | oschwartz10612 |
| 2026-11-30 | [Sanitize hook link](https://github.com/fosrl/pangolin/commit/35acc6a7d98527a6c52ef24d671b3647ac04d7c2) | oschwartz10612 |
| 2026-11-30 | [Merge pull request #4177 from vaibhavdabas16/fix/installer-crowdsec-k…](https://github.com/fosrl/pangolin/commit/cbbfb130e7253f0d2ef107fe2ce85b8497d0a3e1) | oschwartz10612 |
| 2026-11-30 | [Merge pull request #4184 from vaibhavdabas16/fix/log-streaming-templa…](https://github.com/fosrl/pangolin/commit/fa0f9449f51872bea78bbb6f0086b69ba09e49bd) | oschwartz10612 |
| 2026-11-30 | [Merge pull request #4203 from fosrl/dependabot/github_actions/github-…](https://github.com/fosrl/pangolin/commit/3971cf50f42dce1cf8292147b67b5aebcf9a6b79) | oschwartz10612 |
| 2026-11-30 | [Merge pull request #4204 from fosrl/dependabot/npm_and_yarn/npm-depen…](https://github.com/fosrl/pangolin/commit/52f7987d4424792fe4598967e6a92b98008824bc) | oschwartz10612 |
| 2026-11-30 | [Merge pull request #4173 from vaibhavdabas16/fix/log-streaming-partia…](https://github.com/fosrl/pangolin/commit/242ceff8ba6eeaa07f1a5a02c63bcb0b012e9500) | oschwartz10612 |
| 2026-11-30 | [Merge pull request #4198 from Tosko4/feat/migration-backup-retention](https://github.com/fosrl/pangolin/commit/17a094b08c77e55494c97d9a038cef2a9fed25d1) | oschwartz10612 |

[See all commits ↗](https://github.com/fosrl/pangolin/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fosrl/pangolin.git
```
