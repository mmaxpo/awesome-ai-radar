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
| ⭐ **Stars** | 24.2k |
| 🍴 **Forks** | 893 |
| 🐞 **Open issues + PRs** | [148](https://github.com/fosrl/pangolin/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `reverse-proxy` `wireguard` `single-sign-on` `self-hosted` `oidc` `vpn` `zero-trust` `zero-trust-network-access` `ztna` `pam` `remote-access` `ssh` `tunneling` `nat-traversal` `sase` `sso` `wireguard-vpn` `pangolin` `ai-gateway` `gateway` |
| 🕒 **Last activity** | 2026-12-07 (today) |
| 📅 **Created** | 2024-09-27 |
| 📦 **Latest release** | [1.27.2](https://github.com/fosrl/pangolin/releases/tag/1.27.2) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 103.2 MB |
| 🌐 **Website** | https://pangolin.net |

## 📦 Recent releases

### [1.28.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0-rc.0) _(pre-release)_
<sub>2026-12-03 · 3d ago</sub>

> **RC**
> A Release Candidate (RC) is a near-final software version, stable but undergoing last tests before official release. It has all features and no known bugs.
> * Users: Use cautiously due to potential undiscovered bugs. Not for critical systems unless prepared for issues. Report bugs.
> * Developers/Testers: Perform crucial final validation and thorough testing, especially of recent changes, to catch last-minute major issues.
> * Backup: Always back up data before installing an RC to allow rollback if problems arise.
> * Feedback: Provide feedback; it's vital for a robust final release.
> …

### [1.27.2](https://github.com/fosrl/pangolin/releases/tag/1.27.2)
<sub>2026-11-30 · 6d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.27: Managed Client Settings, Per-Org Client Settings](https://pangolin.net/news/1-27-release)
> **What's Changed**
> - Add `MIGRATION_BACKUP_RETENTION` to limit how many SQLite migration backups are kept
> - Add individual event fields like {{orgId}} to HTTP log streaming templates
> - Add `traefikdisable_http_config` to turn off the Traefik HTTP config endpoint
> …

### [1.27.1](https://github.com/fosrl/pangolin/releases/tag/1.27.1)
<sub>2026-11-20 · 16d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.27: Managed Client Settings, Per-Org Client Settings](https://pangolin.net/news/1-27-release)
> **What' Changed**
> * Fix change CSS input not appearing in UI
> * Fix IDP across multiple orgs breaking wildcard resources with custom auth pages
> **Full Changelog**: https://github.com/fosrl/pangolin/compare/1.27.0...1.27.1
> …

### [1.27.0](https://github.com/fosrl/pangolin/releases/tag/1.27.0)
<sub>2026-11-19 · 17d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.27: Managed Client Settings, Per-Org Client Settings](https://pangolin.net/news/1-27-release)
> **What’s Changed**
> - Add ability to enforce client (user device) settings on a per-role basis (EE)
> - Add support for selecting labels for alert rules
> - Add custom css to branding
> …

### [1.27.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.27.0-rc.0) _(pre-release)_
<sub>2026-11-18 · 19d ago</sub>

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
| 2026-12-07 | [Merge pull request #4266 from gl-guoliang/fix/pangctl-version-4257](https://github.com/fosrl/pangolin/commit/4b314f65690300f88709ef65507fce911046b5d9) | oschwartz10612 |
| 2026-12-07 | [fix(cli): report build-injected version in pangctl --version (#4257)](https://github.com/fosrl/pangolin/commit/445230bc6d54537b48bba7f5ea947c08cdd77a9d) | gl-guoliang |
| 2026-12-04 | [Merge pull request #4241 from fosrl/dependabot/npm_and_yarn/cross-spa…](https://github.com/fosrl/pangolin/commit/0bdb7cfcbfd963f5bdc14ab3c9f6f38144e1a37d) | oschwartz10612 |
| 2026-12-03 | [Bump cross-spawn from 7.0.6 to 7.1.2](https://github.com/fosrl/pangolin/commit/bca1e28441ad195715e2412dc194900eb39612fd) | dependabot[bot] |
| 2026-12-03 | [Merge pull request #4240 from fosrl/dev](https://github.com/fosrl/pangolin/commit/f2bbe989cda7efc05113439c7035df8386d75d6e) | oschwartz10612 |
| 2026-12-03 | [Update translations](https://github.com/fosrl/pangolin/commit/943d0c09c35f98eb79710c259ce51d666be57377) | oschwartz10612 |
| 2026-12-03 | [Add translation scripts](https://github.com/fosrl/pangolin/commit/b12a3f296b1857917eade74457b7ccb4ebc5029d) | oschwartz10612 |
| 2026-12-03 | [Fix build errors](https://github.com/fosrl/pangolin/commit/6bfc6651bf4b2c92d0ba96b59bebadabe974838b) | oschwartz10612 |
| 2026-12-03 | [Guard url inputs](https://github.com/fosrl/pangolin/commit/7211f7e3abec7a82a7b0dc0611def33c234b4306) | oschwartz10612 |
| 2026-12-03 | [Remove unused keys](https://github.com/fosrl/pangolin/commit/d86a8f2aa46a200ae4fc15ba15468340dd02a497) | oschwartz10612 |

[See all commits ↗](https://github.com/fosrl/pangolin/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fosrl/pangolin.git
```
