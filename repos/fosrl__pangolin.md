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
| ⭐ **Stars** | 24.5k |
| 🍴 **Forks** | 933 |
| 🐞 **Open issues + PRs** | [159](https://github.com/fosrl/pangolin/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | Other |
| 🏷 **Topics** | `reverse-proxy` `wireguard` `single-sign-on` `self-hosted` `oidc` `vpn` `zero-trust` `zero-trust-network-access` `ztna` `pam` `remote-access` `ssh` `tunneling` `nat-traversal` `sase` `sso` `wireguard-vpn` `pangolin` `ai-gateway` `gateway` |
| 🕒 **Last activity** | 2026-12-30 (today) |
| 📅 **Created** | 2024-09-27 |
| 📦 **Latest release** | [1.29.1](https://github.com/fosrl/pangolin/releases/tag/1.29.1) — 2026-12-29 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 90.0 MB |
| 🌐 **Website** | https://pangolin.net |

## 📦 Recent releases

### [1.29.1](https://github.com/fosrl/pangolin/releases/tag/1.29.1)
<sub>2026-12-29 · yesterday</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.29: Error Pages, Okta and JumpCloud, MCP Server, and AI App Governance](https://pangolin.net/news/1-29-release)
> **What's Changed**
> - Add AI governance logs to event streaming destinations (EE)
> - Add `dns_blocklists.max_list_domains` config option to set the maximum number of domains in a custom DNS list, and raise the default from 500,000 to 550,000 (EE)
> - Improve error pages for unavailable resources by returning JSON, XML, or plain text when the client asks for it
> …

### [1.29.0](https://github.com/fosrl/pangolin/releases/tag/1.29.0)
<sub>2026-12-28 · 2d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.29: Error Pages, Okta and JumpCloud, MCP Server, and AI App Governance](https://pangolin.net/news/1-29-release)
> **What's Changed**
> - Add Okta as an identity provider, with user provisioning, directory and group sync, and logout (EE)
> - Add JumpCloud as an identity provider, with user provisioning, directory and group sync, and logout (EE)
> - Add RP-initiated logout support for identity providers
> …

### [1.29.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.29.0-rc.0) _(pre-release)_
<sub>2026-12-19 · 11d ago</sub>

> **RC**
> A Release Candidate (RC) is a near-final software version, stable but undergoing last tests before official release. It has all features and no known bugs.
> * Users: Use cautiously due to potential undiscovered bugs. Not for critical systems unless prepared for issues. Report bugs.
> * Developers/Testers: Perform crucial final validation and thorough testing, especially of recent changes, to catch last-minute major issues.
> * Backup: Always back up data before installing an RC to allow rollback if problems arise.
> * Feedback: Provide feedback; it's vital for a robust final release.
> …

### [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3)
<sub>2026-12-09 · 21d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Add remote node adopt, list, get and delete on integration API
> * Improve share link UI by reseting the create form and hiding disabled resources
> * Fix blueprint apply if failed due to DB error by retrying
> …

### [1.28.2](https://github.com/fosrl/pangolin/releases/tag/1.28.2)
<sub>2026-12-08 · 22d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Fix IdP device refresh on new users and roles and user deletion cleanup
> **Full Changelog**: https://github.com/fosrl/pangolin/compare/1.28.1...1.28.2
> **How to Update**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-29 | [Merge pull request #4260 from fosrl/dependabot/npm_and_yarn/minimatch…](https://github.com/fosrl/pangolin/commit/782e4d48e5f15c1895cb28078ea06137e62dc4c4) | oschwartz10612 |
| 2026-12-29 | [Merge pull request #4414 from fosrl/dependabot/npm_and_yarn/node-forg…](https://github.com/fosrl/pangolin/commit/ac23f5f5668dc6b4c26c546f7c8a191276504917) | oschwartz10612 |
| 2026-12-29 | [Merge pull request #4326 from fosrl/dependabot/go_modules/install/go-…](https://github.com/fosrl/pangolin/commit/b17d69764788af65e7b69447f714512111219c78) | oschwartz10612 |
| 2026-12-29 | [Bump actions/setup-node (#4261)](https://github.com/fosrl/pangolin/commit/2a6694c4dcce2d34ee7d0e38e470dbc024b6381b) | dependabot[bot] |
| 2026-12-29 | [Bump es-toolkit from 1.52.0 to 1.54.0 (#4398)](https://github.com/fosrl/pangolin/commit/c11b0a88a2c832f51814d0e7197a49bec5c28784) | dependabot[bot] |
| 2026-12-29 | [Bump axios from 1.21.1 to 1.23.0 (#4402)](https://github.com/fosrl/pangolin/commit/09c1063951503081d4d3977790b83494e86baf69) | dependabot[bot] |
| 2026-12-29 | [Merge pull request #4422 from fosrl/dev](https://github.com/fosrl/pangolin/commit/6d4671745a969d28d266f0430afdc86abd6db2e2) | oschwartz10612 |
| 2026-12-29 | [New translations](https://github.com/fosrl/pangolin/commit/1870db1a285e3cded32f4acacf434f84cbb2e1da) | oschwartz10612 |
| 2026-12-29 | [Merge pull request #4421 from fosrl/dev](https://github.com/fosrl/pangolin/commit/75820331d801a5835f17cc68cdb89c7667cf70cc) | oschwartz10612 |
| 2026-12-29 | [Fix status history timeout for resources with many events](https://github.com/fosrl/pangolin/commit/4fc92740316e992897765ee75074020b9927b2e1) | oschwartz10612 |

[See all commits ↗](https://github.com/fosrl/pangolin/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fosrl/pangolin.git
```
