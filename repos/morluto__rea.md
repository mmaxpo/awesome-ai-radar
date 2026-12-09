# morluto/rea

[← Back to the radar](../README.md) · [Open on GitHub ↗](https://github.com/morluto/rea)

> Reverse engineer anything, Reimagine everything. RE anything from app behavior down to native binaries.   Discord:                  https://discord.gg/reatools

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
| ⭐ **Stars** | 494.6k |
| 🍴 **Forks** | 119.1k |
| 🐞 **Open issues + PRs** | [1.3k](https://github.com/morluto/rea/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 5% · HTML 1% · Python 1% · Java 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `cli` `mcp` `agent-skills` `dsh-plugin` `claude-code` `rea` `touhou` `android` `javascript` `python` `typescript` `nodejs` `linux` `ai` `security` `java` `cpp` `rust` `react` `html` |
| 🕒 **Last activity** | 2026-12-09 (today) |
| 📅 **Created** | 2026-04-14 |
| 📦 **Latest release** | [rea-agents-7.0.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.0.0) — 2026-11-30 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 291.2 MB |
| 🌐 **Website** | https://rea.tools |

## 📦 Recent releases

### [rea-agents-7.0.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.0.0) — rea-agents: v7.0.0
<sub>2026-11-30 · 9d ago</sub>

> **[7.0.0](https://github.com/morluto/rea/compare/rea-agents-6.10.1...rea-agents-7.0.0) (2026-11-30)**
> **Highlights**
> - Large analyses stay usable in agent sessions. REA can return a compact answer and keep the complete Evidence available to page, including partial observations from failed calls.
> - Focused CLI commands and MCP sessions load less at startup. Native readers use bounded file reads, and JavaScript analysis reuses indexing work across passes.
> - Inspect more shipped software and acquired data offline, including macOS installers, Debian packages, VS Code extensions, OCI image layouts, console ROMs, and system audit logs.
> - Inspect firmware offline. Read Apple Image4 and Qualcomm MBN images, extract UBI volumes and Android DTBO blobs, and decode ARM M-profile and RISC-V interrupt vectors, ESP-IDF NVS partitions, and EDK2 UEFI variable stores.
> …

### [rea-agents-6.10.1](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.1) — rea-agents: v6.10.1
<sub>2026-11-20 · 19d ago</sub>

> **[6.10.1](https://github.com/morluto/rea/compare/rea-agents-6.10.0...rea-agents-6.10.1) (2026-11-20)**
> This is the first 6.10 release published to npm. It includes the changes, migration notes, and contributor credits from 6.10.0 below, plus the patch fix.
> **Bug Fixes**
> * **kuna:** use one constant for the serial job count ([#12735](https://github.com/morluto/rea/issues/12735)) ([3e3faf2](https://github.com/morluto/rea/commit/3e3faf2fc32dbadc96a45f51f4361eb64ce6ed32))
> ---
> **[6.10.0](https://github.com/morluto/rea/compare/rea-agents-6.9.0...rea-agents-6.10.0) (2026-11-20)**
> …

### [rea-agents-6.10.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.0) — rea-agents: v6.10.0
<sub>2026-11-20 · 19d ago</sub>

> **[6.10.0](https://github.com/morluto/rea/compare/rea-agents-6.9.0...rea-agents-6.10.0) (2026-11-20)**
> **Highlights**
> - Inspect and extract UEFI firmware volumes, files, and AMI NVRAM with three offline CLI and MCP tools. [#12342](https://github.com/morluto/rea/pull/12342). Thanks @bartman081523.
> - Inspect Android boot images and OTA payloads, NES 2.0 containers, and Maven, Gradle, and NuGet package metadata. [a88c0a5](https://github.com/morluto/rea/commit/a88c0a55544e16a710ddaad2feb5a2c6e7011f4e) [#9487](https://github.com/morluto/rea/pull/9487) [#11378](https://github.com/morluto/rea/pull/11378) [#10674](https://github.com/morluto/rea/pull/10674) [05be423](https://github.com/morluto/rea/commit/05be423acbdf3a56673bdbd3004e4b500c0f5217) [#10353](https://github.com/morluto/rea/pull/10353) [43b9fa8](https://github.com/morluto/rea/commit/43b9fa87fbbaa74224731a1fe3a8e67a2d336ae3) [#10351](https://github.com/morluto/rea/pull/10351) [#8144](https://github.com/morluto/rea/issues/8144). Thanks @Davmunrey, @gensokyo-dev, @jayykernel, @mvanhorn.
> - Evidence revision 2 gives file, process, debugger, and browser observations explicit subject identities. See the migration details below.
> - The verified Ghidra 12.2 lane opens recognized DOS COM files and supports more RISC-V, MIPS32, and PowerPC64 ELF targets. [#4811](https://github.com/morluto/rea/pull/4811) [#4487](https://github.com/morluto/rea/issues/4487) [#2362](https://github.com/morluto/rea/pull/2362) [#2338](https://github.com/morluto/rea/issues/2338) [#12517](https://github.com/morluto/rea/pull/12517) [#12085](https://github.com/morluto/rea/issues/12085). Thanks @abhay-2108, @AurelioB, @Davmunrey, @kaoru0822-kitauji, @Rinkia.
> …

### [rea-agents-6.9.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.9.0) — rea-agents: v6.9.0
<sub>2026-11-12 · 27d ago</sub>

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
| 2026-12-09 | [fix(ghidra): state the launch's JVM heap in startup-timeout guidance …](https://github.com/morluto/rea/commit/033cf5b6945c5837bdf6ca861e0c817036f09801) | N0zoM1z0 |
| 2026-12-09 | [fix(cli): accept kebab-case flags on nine commands (#18186)](https://github.com/morluto/rea/commit/8d41f7944866cbb400bf745f7c6def0d4ed7f323) | ShuaixinHuang01 |
| 2026-12-09 | [refactor: share Image4 constructed value note (#18425)](https://github.com/morluto/rea/commit/c63f69998f8429c397e01d5ff165ac4ab4e09e2e) | vincentkoc |
| 2026-12-09 | [refactor: reuse historical clock formatting (#18424)](https://github.com/morluto/rea/commit/6d4a522a06b511d34c8d42095cca2f5e6e68b3d0) | vincentkoc |
| 2026-12-09 | [refactor: share artifact root occurrence lookup (#18426)](https://github.com/morluto/rea/commit/7045bb55a2a5df875cb394ab7d92b7b618e5be8d) | vincentkoc |
| 2026-12-09 | [refactor: share webpack getter shape check (#18422)](https://github.com/morluto/rea/commit/88587b1abec197ef4f99d5e8e8fdbe8b5e68ff13) | vincentkoc |
| 2026-12-09 | [refactor: reuse native value trace row grouping (#18421)](https://github.com/morluto/rea/commit/88175a97f152d561a94df5465d566f56532e7dc7) | vincentkoc |
| 2026-12-09 | [refactor: share desktop DOCTYPE scan (#18423)](https://github.com/morluto/rea/commit/00ca7dac62fb21fc36dc48c3af1b0051f9a2c6ee) | vincentkoc |
| 2026-12-09 | [docs(kuna): document WSL2 for Windows users (#18346)](https://github.com/morluto/rea/commit/e99ed6fb8e5947ef905011e54fa4cab584dba71a) | Zhong-fan |
| 2026-12-09 | [fix(ghidra): report a selected project owned by another user as a con…](https://github.com/morluto/rea/commit/11e27e6bb6cf19cced8885db4e9c144176960df5) | Anurag-5ingh |

[See all commits ↗](https://github.com/morluto/rea/commits)

## ⬇️ Get it

```bash
git clone https://github.com/morluto/rea.git
```
