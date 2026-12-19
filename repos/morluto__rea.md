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
| ⭐ **Stars** | 504.3k |
| 🍴 **Forks** | 120.6k |
| 🐞 **Open issues + PRs** | [1.1k](https://github.com/morluto/rea/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 5% · Python 2% · HTML 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `cli` `mcp` `agent-skills` `dsh-plugin` `claude-code` `rea` `touhou` `android` `javascript` `python` `typescript` `nodejs` `linux` `ai` `security` `java` `cpp` `rust` `react` `html` |
| 🕒 **Last activity** | 2026-12-19 (today) |
| 📅 **Created** | 2026-04-14 |
| 📦 **Latest release** | [rea-agents-7.2.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.2.0) — 2026-12-17 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 360.2 MB |
| 🌐 **Website** | https://rea.tools |

## 📦 Recent releases

### [rea-agents-7.2.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.2.0) — rea-agents: v7.2.0
<sub>2026-12-17 · 2d ago</sub>

> **[7.2.0](https://github.com/morluto/rea/compare/rea-agents-7.1.0...rea-agents-7.2.0) (2026-12-16)**
> **Highlights**
> - Analyze little-endian ARMv7-A EABI5 hard-float `ET_EXEC` executables and more MIPS32 o32 files with Ghidra. ARM/Thumb decoding preserves the ABI declarations, while MIPS admission can use GNU floating-point attributes when ABI flags are absent. [#1922](https://github.com/morluto/rea/pull/1922), [#18760](https://github.com/morluto/rea/pull/18760), [#19544](https://github.com/morluto/rea/pull/19544). Related [morluto/rea#1745](https://github.com/morluto/rea/issues/1745), [morluto/rea#718](https://github.com/morluto/rea/issues/718). Thanks @BaaRai, @EiNSTeiN-, @Keith-JIANG-SUSTech, @N0zoM1z0, @vincentkoc.
> - Recognize Supabase SDK endpoints and replay captured PostgREST filters. Client provenance, successful response evidence and observed value types constrain inferred endpoints and synthesized responses. [#18766](https://github.com/morluto/rea/pull/18766). Related [morluto/rea#17932](https://github.com/morluto/rea/issues/17932). Thanks @1yash0804, @mzane42, @vincentkoc.
> - Inspect Python wheels against their `RECORD` entries, inventory Amiga Hunk executables and extract code hunks, and browse or extract Linux romfs images offline. [#19493](https://github.com/morluto/rea/pull/19493), [#14932](https://github.com/morluto/rea/pull/14932), [#15138](https://github.com/morluto/rea/pull/15138). Related [morluto/rea#7874](https://github.com/morluto/rea/issues/7874). Thanks @jayykernel, @mvanhorn, @UzairKhalid-crypto, @vincentkoc.
> **Changes**
> …

### [rea-agents-7.1.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.1.0) — rea-agents: v7.1.0
<sub>2026-12-09 · 9d ago</sub>

> **[7.1.0](https://github.com/morluto/rea/compare/rea-agents-7.0.0...rea-agents-7.1.0) (2026-12-09)**
> **Highlights**
> - Large results fit what the agent can read. PE imports and resources and Debian package inventories return a summary when the complete result is too large, and many more views page within their byte budget. An over-budget summary and its delivery facts arrive together in both the structured result and the text, so the agent sees them whichever one its client forwards.
> - Failures tell the agent what to do next. Each error has one `retry_class`, codes follow the actual cause, and limit refusals state how much the request needs.
> - Analyze raw firmware further. Rank likely CPUs, byte orders, and load addresses for an unknown blob. Find memory-mapped I/O accesses across nine instruction sets and classify privileged hardware instructions. Read more vector tables, MCUboot images, and ESP32 images.
> - Look inside .NET applications: embedded resources, WPF BAML documents, protobuf schemas compiled into the assembly, and enums and GUID literals.
> …

### [rea-agents-7.0.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.0.0) — rea-agents: v7.0.0
<sub>2026-11-30 · 19d ago</sub>

> **[7.0.0](https://github.com/morluto/rea/compare/rea-agents-6.10.1...rea-agents-7.0.0) (2026-11-30)**
> **Highlights**
> - Large analyses stay usable in agent sessions. REA can return a compact answer and keep the complete Evidence available to page, including partial observations from failed calls.
> - Focused CLI commands and MCP sessions load less at startup. Native readers use bounded file reads, and JavaScript analysis reuses indexing work across passes.
> - Inspect more shipped software and acquired data offline, including macOS installers, Debian packages, VS Code extensions, OCI image layouts, console ROMs, and system audit logs.
> - Inspect firmware offline. Read Apple Image4 and Qualcomm MBN images, extract UBI volumes and Android DTBO blobs, and decode ARM M-profile and RISC-V interrupt vectors, ESP-IDF NVS partitions, and EDK2 UEFI variable stores.
> …

### [rea-agents-6.10.1](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.1) — rea-agents: v6.10.1
<sub>2026-11-20 · 29d ago</sub>

> **[6.10.1](https://github.com/morluto/rea/compare/rea-agents-6.10.0...rea-agents-6.10.1) (2026-11-20)**
> This is the first 6.10 release published to npm. It includes the changes, migration notes, and contributor credits from 6.10.0 below, plus the patch fix.
> **Bug Fixes**
> * **kuna:** use one constant for the serial job count ([#12735](https://github.com/morluto/rea/issues/12735)) ([3e3faf2](https://github.com/morluto/rea/commit/3e3faf2fc32dbadc96a45f51f4361eb64ce6ed32))
> ---
> **[6.10.0](https://github.com/morluto/rea/compare/rea-agents-6.9.0...rea-agents-6.10.0) (2026-11-20)**
> …

### [rea-agents-6.10.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.0) — rea-agents: v6.10.0
<sub>2026-11-20 · 29d ago</sub>

> **[6.10.0](https://github.com/morluto/rea/compare/rea-agents-6.9.0...rea-agents-6.10.0) (2026-11-20)**
> **Highlights**
> - Inspect and extract UEFI firmware volumes, files, and AMI NVRAM with three offline CLI and MCP tools. [#12342](https://github.com/morluto/rea/pull/12342). Thanks @bartman081523.
> - Inspect Android boot images and OTA payloads, NES 2.0 containers, and Maven, Gradle, and NuGet package metadata. [a88c0a5](https://github.com/morluto/rea/commit/a88c0a55544e16a710ddaad2feb5a2c6e7011f4e) [#9487](https://github.com/morluto/rea/pull/9487) [#11378](https://github.com/morluto/rea/pull/11378) [#10674](https://github.com/morluto/rea/pull/10674) [05be423](https://github.com/morluto/rea/commit/05be423acbdf3a56673bdbd3004e4b500c0f5217) [#10353](https://github.com/morluto/rea/pull/10353) [43b9fa8](https://github.com/morluto/rea/commit/43b9fa87fbbaa74224731a1fe3a8e67a2d336ae3) [#10351](https://github.com/morluto/rea/pull/10351) [#8144](https://github.com/morluto/rea/issues/8144). Thanks @Davmunrey, @gensokyo-dev, @jayykernel, @mvanhorn.
> - Evidence revision 2 gives file, process, debugger, and browser observations explicit subject identities. See the migration details below.
> - The verified Ghidra 12.2 lane opens recognized DOS COM files and supports more RISC-V, MIPS32, and PowerPC64 ELF targets. [#4811](https://github.com/morluto/rea/pull/4811) [#4487](https://github.com/morluto/rea/issues/4487) [#2362](https://github.com/morluto/rea/pull/2362) [#2338](https://github.com/morluto/rea/issues/2338) [#12517](https://github.com/morluto/rea/pull/12517) [#12085](https://github.com/morluto/rea/issues/12085). Thanks @abhay-2108, @AurelioB, @Davmunrey, @kaoru0822-kitauji, @Rinkia.
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-19 | [fix(website): reject empty GitHub source refs before looking up conte…](https://github.com/morluto/rea/commit/cacf621d874b070f8a32bfbdf061413699582c74) | 2SinceJuly |
| 2026-12-19 | [docs(deb): distinguish a cut ar magic from an incomplete first member…](https://github.com/morluto/rea/commit/d3a33c82bf2d2c2feaf39a8dc6f6676e7bb2bbcc) | 2SinceJuly |
| 2026-12-19 | [fix(ci): keep Windows duplicate report paths relative to the checkout…](https://github.com/morluto/rea/commit/78fb986f83b971113c7444cb7ca3f71e93890c71) | Plastic-time |
| 2026-12-19 | [fix(website): omit headings inside closed disclosures from contents (…](https://github.com/morluto/rea/commit/ddbdd32cd3800a768e26ed1d9d473bd7070aaa3c) | XiaoBinGan |
| 2026-12-19 | [fix(website): accept mixed-case RTL direction keywords during verific…](https://github.com/morluto/rea/commit/814ef71b32ea5b4c3bb6af091fa2307622b1a4f2) | 2SinceJuly |
| 2026-12-19 | [fix(website): start short pages at the first contents entry (#21859)](https://github.com/morluto/rea/commit/b5709f73e5f926b4200a059a7cf69cb0a5b7e1fb) | 2SinceJuly |
| 2026-12-19 | [fix(website): protect existing HTML links when scaffolding pages (#21…](https://github.com/morluto/rea/commit/3ade40732332b1d9f1bc01cc967619c34b9d2e16) | ShuaixinHuang |
| 2026-12-19 | [docs(oci): distinguish skipped symlink paths from missing manifests (…](https://github.com/morluto/rea/commit/5da165dfdf91d378d6c21c6c8378215de91c1400) | 2SinceJuly |
| 2026-12-19 | [fix(website): flag HTML IDs that cannot serve as single ID references…](https://github.com/morluto/rea/commit/ea07fd34ce83a8582f37c3ea294136b41246ba46) | ShuaixinHuang |
| 2026-12-19 | [fix(website): keep inherited paint references valid in translated SVG…](https://github.com/morluto/rea/commit/2feec1b7d75a2402853c7c8dcd964da7640029a0) | ShuaixinHuang |

[See all commits ↗](https://github.com/morluto/rea/commits)

## ⬇️ Get it

```bash
git clone https://github.com/morluto/rea.git
```
