# morluto/rea

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/morluto/rea)

> Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/GkcryMnJDM

## 📝 Notes

| | |
|---|---|
| **Status** | study |
| **Category** | 🔌 MCP & SDKs |
| **Project** | — |
| **Why it's worth a look** | Reverse Engineer Anything: MCP server |
| **Added** | 2026-11-14 |

🆕 **Active this week**

## 📊 At a glance

| | |
|---|---|
| ⭐ **Stars** | 490.1k |
| 🍴 **Forks** | 118.4k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/morluto/rea/issues) |
| 💻 **Languages** | TypeScript 92% · JavaScript 5% · HTML 1% · Python 1% · Java 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `cli` `mcp` `agent-skills` `dsh-plugin` `claude-code` `rea` `touhou` `android` `javascript` `python` `typescript` `nodejs` `linux` `ai` `security` `java` `cpp` `rust` `react` `html` |
| 🕒 **Last activity** | 2026-12-05 (today) |
| 📅 **Created** | 2026-04-14 |
| 📦 **Latest release** | [rea-agents-7.0.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.0.0) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 262.5 MB |
| 🌐 **Website** | https://rea.tools |

## 📦 Recent releases

### [rea-agents-7.0.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.0.0) — rea-agents: v7.0.0
<sub>2026-11-30 · 5d ago</sub>

> **[7.0.0](https://github.com/morluto/rea/compare/rea-agents-6.10.1...rea-agents-7.0.0) (2026-11-30)**
> **Highlights**
> - Large analyses stay usable in agent sessions. REA can return a compact answer and keep the complete Evidence available to page, including partial observations from failed calls.
> - Focused CLI commands and MCP sessions load less at startup. Native readers use bounded file reads, and JavaScript analysis reuses indexing work across passes.
> - Inspect more shipped software and acquired data offline, including macOS installers, Debian packages, VS Code extensions, OCI image layouts, console ROMs, and system audit logs.
> - Inspect firmware offline. Read Apple Image4 and Qualcomm MBN images, extract UBI volumes and Android DTBO blobs, and decode ARM M-profile and RISC-V interrupt vectors, ESP-IDF NVS partitions, and EDK2 UEFI variable stores.
> …

### [rea-agents-6.10.1](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.1) — rea-agents: v6.10.1
<sub>2026-11-20 · 15d ago</sub>

> **[6.10.1](https://github.com/morluto/rea/compare/rea-agents-6.10.0...rea-agents-6.10.1) (2026-11-20)**
> This is the first 6.10 release published to npm. It includes the changes, migration notes, and contributor credits from 6.10.0 below, plus the patch fix.
> **Bug Fixes**
> * **kuna:** use one constant for the serial job count ([#12735](https://github.com/morluto/rea/issues/12735)) ([3e3faf2](https://github.com/morluto/rea/commit/3e3faf2fc32dbadc96a45f51f4361eb64ce6ed32))
> ---
> **[6.10.0](https://github.com/morluto/rea/compare/rea-agents-6.9.0...rea-agents-6.10.0) (2026-11-20)**
> …

### [rea-agents-6.10.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.0) — rea-agents: v6.10.0
<sub>2026-11-20 · 15d ago</sub>

> **[6.10.0](https://github.com/morluto/rea/compare/rea-agents-6.9.0...rea-agents-6.10.0) (2026-11-20)**
> **Highlights**
> - Inspect and extract UEFI firmware volumes, files, and AMI NVRAM with three offline CLI and MCP tools. [#12342](https://github.com/morluto/rea/pull/12342). Thanks @bartman081523.
> - Inspect Android boot images and OTA payloads, NES 2.0 containers, and Maven, Gradle, and NuGet package metadata. [a88c0a5](https://github.com/morluto/rea/commit/a88c0a55544e16a710ddaad2feb5a2c6e7011f4e) [#9487](https://github.com/morluto/rea/pull/9487) [#11378](https://github.com/morluto/rea/pull/11378) [#10674](https://github.com/morluto/rea/pull/10674) [05be423](https://github.com/morluto/rea/commit/05be423acbdf3a56673bdbd3004e4b500c0f5217) [#10353](https://github.com/morluto/rea/pull/10353) [43b9fa8](https://github.com/morluto/rea/commit/43b9fa87fbbaa74224731a1fe3a8e67a2d336ae3) [#10351](https://github.com/morluto/rea/pull/10351) [#8144](https://github.com/morluto/rea/issues/8144). Thanks @Davmunrey, @gensokyo-dev, @jayykernel, @mvanhorn.
> - Evidence revision 2 gives file, process, debugger, and browser observations explicit subject identities. See the migration details below.
> - The verified Ghidra 12.2 lane opens recognized DOS COM files and supports more RISC-V, MIPS32, and PowerPC64 ELF targets. [#4811](https://github.com/morluto/rea/pull/4811) [#4487](https://github.com/morluto/rea/issues/4487) [#2362](https://github.com/morluto/rea/pull/2362) [#2338](https://github.com/morluto/rea/issues/2338) [#12517](https://github.com/morluto/rea/pull/12517) [#12085](https://github.com/morluto/rea/issues/12085). Thanks @abhay-2108, @AurelioB, @Davmunrey, @kaoru0822-kitauji, @Rinkia.
> …

### [rea-agents-6.9.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.9.0) — rea-agents: v6.9.0
<sub>2026-11-12 · 23d ago</sub>

> **[6.9.0](https://github.com/morluto/rea/compare/rea-agents-6.8.0...rea-agents-6.9.0) (2026-11-11)**
> **Highlights**
> - Build and test desktop tasks from recorded application state, including downloaded Linux apps, reusable build computers and multiple tasks per capture.
> - Inspect more shipped artifacts offline: standalone application bundles, embedded firmware, NTFS acquisitions, API contracts and V8 code-cache containers.
> - Keep native and runtime investigations grounded in retained Evidence, with paged results, explicit coverage and recoverable resource limits.
> **Changes**
> …

### [rea-agents-6.8.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.8.0) — rea-agents: v6.8.0
<sub>2026-10-25 · 1mo ago</sub>

> **[6.8.0](https://github.com/morluto/rea/compare/rea-agents-6.7.0...rea-agents-6.8.0) (2026-10-25)**
> **Highlights**
> - Build local agent environments from network captures, browser scenarios, or a prompt, then serve derived reads and evidence-gated writes and compare them with fresh application captures.
> - Inspect more shipped formats, including GPU code objects, BEAM, Python bytecode, Unity IL2CPP metadata, Godot PCK, PyInstaller, Node.js SEA, devicetree, and additional PE/ELF tables.
> - Keep large investigations focused with retained summaries, selected fact queries, configurable recovery limits, and row-oriented CLI exports. Complete Evidence remains available.
> **⚠ BREAKING CHANGES**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-05 | [refactor(electron): reuse AST edge input fields (#17092)](https://github.com/morluto/rea/commit/1212407b96bb2a68606a9cd08916772dd7285310) | vincentkoc |
| 2026-12-05 | [feat(artifacts): inventory and extract .NET resource sets (#17072)](https://github.com/morluto/rea/commit/c07901b9c9fce33cce65c6baf2fe5a2a93059986) | N0zoM1z0 |
| 2026-12-05 | [refactor(image4): reuse manifest contents state (#17093)](https://github.com/morluto/rea/commit/1ad61b1441026803a41ccc0efe1eddce0bca699c) | vincentkoc |
| 2026-12-05 | [refactor(session): reuse port lifecycle option types (#17090)](https://github.com/morluto/rea/commit/ce6a324eeee04b8ea1f69d9a59f9e19bdc3f2c38) | vincentkoc |
| 2026-12-05 | [test(adb): share package user ID issue fixtures (#17091)](https://github.com/morluto/rea/commit/856981118c11fcf5d6eb17a949468d6da0be4f20) | vincentkoc |
| 2026-12-05 | [refactor(firmware): share compressed RISC-V access observations (#17086)](https://github.com/morluto/rea/commit/3543aeec776b12f17c6827914cc584ded7b15364) | vincentkoc |
| 2026-12-05 | [refactor(png): reuse IHDR facts in pixel comparison (#17089)](https://github.com/morluto/rea/commit/f8415b168d38344784052048aa8a039706f56667) | vincentkoc |
| 2026-12-05 | [refactor(iso9660): share primary volume descriptor fields (#17087)](https://github.com/morluto/rea/commit/fc1d3d38647fda98cb18edf538603e58fec1c890) | vincentkoc |
| 2026-12-05 | [test(macho): share analysis view page fixtures (#17088)](https://github.com/morluto/rea/commit/8a58154f6ae47edb96ecbed01d744cb2ae12e02a) | vincentkoc |
| 2026-12-05 | [test(desktop): share command output fixtures (#17085)](https://github.com/morluto/rea/commit/1b0b5a6e8ffc38272750079329fc210293535508) | vincentkoc |

[See all commits ↗](https://github.com/morluto/rea/commits)

## ⬇️ Get it

```bash
git clone https://github.com/morluto/rea.git
```
