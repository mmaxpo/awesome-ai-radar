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
| ⭐ **Stars** | 24.2k |
| 🍴 **Forks** | 905 |
| 🐞 **Open issues + PRs** | [139](https://github.com/fosrl/pangolin/issues) |
| 💻 **Languages** | TypeScript 99% |
| 📜 **License** | Other |
| 🏷 **Topics** | `reverse-proxy` `wireguard` `single-sign-on` `self-hosted` `oidc` `vpn` `zero-trust` `zero-trust-network-access` `ztna` `pam` `remote-access` `ssh` `tunneling` `nat-traversal` `sase` `sso` `wireguard-vpn` `pangolin` `ai-gateway` `gateway` |
| 🕒 **Last activity** | 2026-12-14 (today) |
| 📅 **Created** | 2024-09-27 |
| 📦 **Latest release** | [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 105.7 MB |
| 🌐 **Website** | https://pangolin.net |

## 📦 Recent releases

### [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3)
<sub>2026-12-09 · 5d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Add remote node adopt, list, get and delete on integration API
> * Improve share link UI by reseting the create form and hiding disabled resources
> * Fix blueprint apply if failed due to DB error by retrying
> …

### [1.28.2](https://github.com/fosrl/pangolin/releases/tag/1.28.2)
<sub>2026-12-08 · 6d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Fix IdP device refresh on new users and roles and user deletion cleanup
> **Full Changelog**: https://github.com/fosrl/pangolin/compare/1.28.1...1.28.2
> **How to Update**
> …

### [1.28.1](https://github.com/fosrl/pangolin/releases/tag/1.28.1)
<sub>2026-12-08 · 6d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Default allow_local_site_internal_targets to true on self hosted
> **How to Update**
> > [!IMPORTANT]
> …

### [1.28.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0)
<sub>2026-12-07 · 7d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> - Add DNS-based internet traffic filtering for clients with managed block lists (Ads, Social Media, Adult Content, etc) and custom block and allow lists
> - Add a placeholder page that blocked DNS queries are redirected to (EE)
> - Add DNS query logging and analytics for clients (EE)
> …

### [1.28.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.28.0-rc.0) _(pre-release)_
<sub>2026-12-03 · 11d ago</sub>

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
| 2026-12-14 | [Merge pull request #4333 from fosrl/dev](https://github.com/fosrl/pangolin/commit/e0603603ff4b090cc084022337eb17cf412b64d6) | oschwartz10612 |
| 2026-12-14 | [Chunk traefik config](https://github.com/fosrl/pangolin/commit/affb827c660d9d749d874573bf59ee31b3b0155a) | oschwartz10612 |
| 2026-12-14 | [Merge pull request #4328 from MiirzaBaig/fix/wildcard-exit-node-lookup](https://github.com/fosrl/pangolin/commit/a94131fddebebb18cb1455054da49a1597e25e5d) | oschwartz10612 |
| 2026-12-14 | [Merge pull request #4322 from The-Peacemaker/fix/3925-admin-credentia…](https://github.com/fosrl/pangolin/commit/f8b446f6fc62180f14f217da3623289ead69a4f4) | oschwartz10612 |
| 2026-12-14 | [fix(exit-nodes): resolve wildcard resources on every exit node](https://github.com/fosrl/pangolin/commit/90ff7592f5e9e2ea4dc2e447e0c989c4e3ced28d) | MiirzaBaig |
| 2026-12-12 | [fix(cli): make set-admin-credentials transactional and deterministic](https://github.com/fosrl/pangolin/commit/5890e45e5f0eea70c50a9711951b5d1d997d20a7) | The-Peacemaker |
| 2026-12-11 | [Time-based cert cleanup grace, drop dead certs and quiet monitor logs](https://github.com/fosrl/pangolin/commit/1829a584fc2db315b165eab728f1c89d635cbfe6) | oschwartz10612 |
| 2026-12-11 | [Merge pull request #4316 from fosrl/dev](https://github.com/fosrl/pangolin/commit/4993475b236d572854dd6f38dce45477ef256802) | oschwartz10612 |
| 2026-12-11 | [Merge branch 'translations/2026-12-11' into dev](https://github.com/fosrl/pangolin/commit/d0ce2aac7f60de932317458a19269742be49e622) | oschwartz10612 |
| 2026-12-11 | [Translate 11 new strings in all locales](https://github.com/fosrl/pangolin/commit/f335450e142d39b7a23a5a90cec3a1335fd715c9) | oschwartz10612 |

[See all commits ↗](https://github.com/fosrl/pangolin/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fosrl/pangolin.git
```
