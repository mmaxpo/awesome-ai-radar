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
| ⭐ **Stars** | 24.4k |
| 🍴 **Forks** | 931 |
| 🐞 **Open issues + PRs** | [166](https://github.com/fosrl/pangolin/issues) |
| 💻 **Languages** | TypeScript 98% |
| 📜 **License** | Other |
| 🏷 **Topics** | `reverse-proxy` `wireguard` `single-sign-on` `self-hosted` `oidc` `vpn` `zero-trust` `zero-trust-network-access` `ztna` `pam` `remote-access` `ssh` `tunneling` `nat-traversal` `sase` `sso` `wireguard-vpn` `pangolin` `ai-gateway` `gateway` |
| 🕒 **Last activity** | 2026-12-29 (today) |
| 📅 **Created** | 2024-09-27 |
| 📦 **Latest release** | [1.29.0](https://github.com/fosrl/pangolin/releases/tag/1.29.0) — 2026-12-28 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 107.8 MB |
| 🌐 **Website** | https://pangolin.net |

## 📦 Recent releases

### [1.29.0](https://github.com/fosrl/pangolin/releases/tag/1.29.0)
<sub>2026-12-28 · today</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.29: Error Pages, Okta and JumpCloud, MCP Server, and AI App Governance](https://pangolin.net/news/1-29-release)
> **What's Changed**
> - Add Okta as an identity provider, with user provisioning, directory and group sync, and logout (EE)
> - Add JumpCloud as an identity provider, with user provisioning, directory and group sync, and logout (EE)
> - Add RP-initiated logout support for identity providers
> …

### [1.29.0-rc.0](https://github.com/fosrl/pangolin/releases/tag/1.29.0-rc.0) _(pre-release)_
<sub>2026-12-19 · 9d ago</sub>

> **RC**
> A Release Candidate (RC) is a near-final software version, stable but undergoing last tests before official release. It has all features and no known bugs.
> * Users: Use cautiously due to potential undiscovered bugs. Not for critical systems unless prepared for issues. Report bugs.
> * Developers/Testers: Perform crucial final validation and thorough testing, especially of recent changes, to catch last-minute major issues.
> * Backup: Always back up data before installing an RC to allow rollback if problems arise.
> * Feedback: Provide feedback; it's vital for a robust final release.
> …

### [1.28.3](https://github.com/fosrl/pangolin/releases/tag/1.28.3)
<sub>2026-12-09 · 19d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Add remote node adopt, list, get and delete on integration API
> * Improve share link UI by reseting the create form and hiding disabled resources
> * Fix blueprint apply if failed due to DB error by retrying
> …

### [1.28.2](https://github.com/fosrl/pangolin/releases/tag/1.28.2)
<sub>2026-12-08 · 20d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Fix IdP device refresh on new users and roles and user deletion cleanup
> **Full Changelog**: https://github.com/fosrl/pangolin/compare/1.28.1...1.28.2
> **How to Update**
> …

### [1.28.1](https://github.com/fosrl/pangolin/releases/tag/1.28.1)
<sub>2026-12-08 · 20d ago</sub>

> **Read the Announcement**
> Read the full announcement with discussion of new features: [Pangolin 1.28: DNS Filtering, Directory Sync, and Resources in the Client](https://pangolin.net/news/1-28-release)
> **What's Changed**
> * Default allow_local_site_internal_targets to true on self hosted
> **How to Update**
> > [!IMPORTANT]
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-28 | [Merge pull request #4411 from fosrl/dev](https://github.com/fosrl/pangolin/commit/25d49322d75e7c23e25f466fbd8923412fe08d9a) | oschwartz10612 |
| 2026-12-28 | [Translate 176 new strings and 14 changed strings](https://github.com/fosrl/pangolin/commit/7c0d00a405100b29c00dc94b94d1f5b984c1a7cc) | oschwartz10612 |
| 2026-12-28 | [add mcp migrations to 1-29](https://github.com/fosrl/pangolin/commit/29914fd7af3aa2dc0088e30ea15b3e5a00b5d75f) | miloschwartz |
| 2026-12-28 | [Add new bandwidthLimit to migration](https://github.com/fosrl/pangolin/commit/b59c4be8db7c50ca9ca765e5ff556b52eed6445c) | oschwartz10612 |
| 2026-12-28 | [Update paths](https://github.com/fosrl/pangolin/commit/ed2d72b92aa0a4440cfdad13fc4aff6b6e7f1df2) | oschwartz10612 |
| 2026-12-28 | [Retry health check status writes](https://github.com/fosrl/pangolin/commit/5ff6c44555a87c9c8063620efa14a214ce44288c) | oschwartz10612 |
| 2026-12-28 | [Merge commit from fork](https://github.com/fosrl/pangolin/commit/a0f990f12ddf751c220f7fe64b8fc3810f2b4fc4) | oschwartz10612 |
| 2026-12-27 | [test(ssh): cover the sign-key response to a malformed key](https://github.com/fosrl/pangolin/commit/f39b5674707c23df39f111186c04126d40bf9aec) | dephekt |
| 2026-12-27 | [refactor(ssh): derive the certificate type from the key type](https://github.com/fosrl/pangolin/commit/36b30b8d64f86f40eb8ffa421f92c27011e69427) | dephekt |
| 2026-12-22 | [improve governance hint](https://github.com/fosrl/pangolin/commit/ff9aa28fddc6b1d07d7b5155cd21719cfae131e1) | miloschwartz |

[See all commits ↗](https://github.com/fosrl/pangolin/commits)

## ⬇️ Get it

```bash
git clone https://github.com/fosrl/pangolin.git
```
