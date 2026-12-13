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
| ⭐ **Stars** | 498.3k |
| 🍴 **Forks** | 119.7k |
| 🐞 **Open issues + PRs** | [1.2k](https://github.com/morluto/rea/issues) |
| 💻 **Languages** | TypeScript 91% · JavaScript 5% · HTML 1% · Java 1% · Python 1% |
| 📜 **License** | MIT |
| 🏷 **Topics** | `cli` `mcp` `agent-skills` `dsh-plugin` `claude-code` `rea` `touhou` `android` `javascript` `python` `typescript` `nodejs` `linux` `ai` `security` `java` `cpp` `rust` `react` `html` |
| 🕒 **Last activity** | 2026-12-13 (today) |
| 📅 **Created** | 2026-04-14 |
| 📦 **Latest release** | [rea-agents-7.1.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.1.0) — 2026-12-09 |
| 🌿 **Default branch** | `main` |
| 💾 **Size** | 305.6 MB |
| 🌐 **Website** | https://rea.tools |

## 📦 Recent releases

### [rea-agents-7.1.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.1.0) — rea-agents: v7.1.0
<sub>2026-12-09 · 3d ago</sub>

> **[7.1.0](https://github.com/morluto/rea/compare/rea-agents-7.0.0...rea-agents-7.1.0) (2026-12-09)**
> **Highlights**
> - Large results fit what the agent can read. PE imports and resources and Debian package inventories return a summary when the complete result is too large, and many more views page within their byte budget. An over-budget summary and its delivery facts arrive together in both the structured result and the text, so the agent sees them whichever one its client forwards.
> - Failures tell the agent what to do next. Each error has one `retry_class`, codes follow the actual cause, and limit refusals state how much the request needs.
> - Analyze raw firmware further. Rank likely CPUs, byte orders, and load addresses for an unknown blob. Find memory-mapped I/O accesses across nine instruction sets and classify privileged hardware instructions. Read more vector tables, MCUboot images, and ESP32 images.
> - Look inside .NET applications: embedded resources, WPF BAML documents, protobuf schemas compiled into the assembly, and enums and GUID literals.
> …

### [rea-agents-7.0.0](https://github.com/morluto/rea/releases/tag/rea-agents-7.0.0) — rea-agents: v7.0.0
<sub>2026-11-30 · 13d ago</sub>

> **[7.0.0](https://github.com/morluto/rea/compare/rea-agents-6.10.1...rea-agents-7.0.0) (2026-11-30)**
> **Highlights**
> - Large analyses stay usable in agent sessions. REA can return a compact answer and keep the complete Evidence available to page, including partial observations from failed calls.
> - Focused CLI commands and MCP sessions load less at startup. Native readers use bounded file reads, and JavaScript analysis reuses indexing work across passes.
> - Inspect more shipped software and acquired data offline, including macOS installers, Debian packages, VS Code extensions, OCI image layouts, console ROMs, and system audit logs.
> - Inspect firmware offline. Read Apple Image4 and Qualcomm MBN images, extract UBI volumes and Android DTBO blobs, and decode ARM M-profile and RISC-V interrupt vectors, ESP-IDF NVS partitions, and EDK2 UEFI variable stores.
> …

### [rea-agents-6.10.1](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.1) — rea-agents: v6.10.1
<sub>2026-11-20 · 23d ago</sub>

> **[6.10.1](https://github.com/morluto/rea/compare/rea-agents-6.10.0...rea-agents-6.10.1) (2026-11-20)**
> This is the first 6.10 release published to npm. It includes the changes, migration notes, and contributor credits from 6.10.0 below, plus the patch fix.
> **Bug Fixes**
> * **kuna:** use one constant for the serial job count ([#12735](https://github.com/morluto/rea/issues/12735)) ([3e3faf2](https://github.com/morluto/rea/commit/3e3faf2fc32dbadc96a45f51f4361eb64ce6ed32))
> ---
> **[6.10.0](https://github.com/morluto/rea/compare/rea-agents-6.9.0...rea-agents-6.10.0) (2026-11-20)**
> …

### [rea-agents-6.10.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.10.0) — rea-agents: v6.10.0
<sub>2026-11-20 · 23d ago</sub>

> **[6.10.0](https://github.com/morluto/rea/compare/rea-agents-6.9.0...rea-agents-6.10.0) (2026-11-20)**
> **Highlights**
> - Inspect and extract UEFI firmware volumes, files, and AMI NVRAM with three offline CLI and MCP tools. [#12342](https://github.com/morluto/rea/pull/12342). Thanks @bartman081523.
> - Inspect Android boot images and OTA payloads, NES 2.0 containers, and Maven, Gradle, and NuGet package metadata. [a88c0a5](https://github.com/morluto/rea/commit/a88c0a55544e16a710ddaad2feb5a2c6e7011f4e) [#9487](https://github.com/morluto/rea/pull/9487) [#11378](https://github.com/morluto/rea/pull/11378) [#10674](https://github.com/morluto/rea/pull/10674) [05be423](https://github.com/morluto/rea/commit/05be423acbdf3a56673bdbd3004e4b500c0f5217) [#10353](https://github.com/morluto/rea/pull/10353) [43b9fa8](https://github.com/morluto/rea/commit/43b9fa87fbbaa74224731a1fe3a8e67a2d336ae3) [#10351](https://github.com/morluto/rea/pull/10351) [#8144](https://github.com/morluto/rea/issues/8144). Thanks @Davmunrey, @gensokyo-dev, @jayykernel, @mvanhorn.
> - Evidence revision 2 gives file, process, debugger, and browser observations explicit subject identities. See the migration details below.
> - The verified Ghidra 12.2 lane opens recognized DOS COM files and supports more RISC-V, MIPS32, and PowerPC64 ELF targets. [#4811](https://github.com/morluto/rea/pull/4811) [#4487](https://github.com/morluto/rea/issues/4487) [#2362](https://github.com/morluto/rea/pull/2362) [#2338](https://github.com/morluto/rea/issues/2338) [#12517](https://github.com/morluto/rea/pull/12517) [#12085](https://github.com/morluto/rea/issues/12085). Thanks @abhay-2108, @AurelioB, @Davmunrey, @kaoru0822-kitauji, @Rinkia.
> …

### [rea-agents-6.9.0](https://github.com/morluto/rea/releases/tag/rea-agents-6.9.0) — rea-agents: v6.9.0
<sub>2026-11-12 · 1mo ago</sub>

> **[6.9.0](https://github.com/morluto/rea/compare/rea-agents-6.8.0...rea-agents-6.9.0) (2026-11-11)**
> **Highlights**
> - Build and test desktop tasks from recorded application state, including downloaded Linux apps, reusable build computers and multiple tasks per capture.
> - Inspect more shipped artifacts offline: standalone application bundles, embedded firmware, NTFS acquisitions, API contracts and V8 code-cache containers.
> - Keep native and runtime investigations grounded in retained Evidence, with paged results, explicit coverage and recoverable resource limits.
> **Changes**
> …

## 🔨 Latest commits

| Date | Change | By |
|---|---|---|
| 2026-12-13 | [fix(javascript): observe proven Electron net.fetch and net.request ta…](https://github.com/morluto/rea/commit/144128070069f55cea808d2fa08b753ec47f8e95) | pedrocormann |
| 2026-12-13 | [fix(android): disable JVM perf data for JADX Java launches (#3772)](https://github.com/morluto/rea/commit/ad441936092ed05e3e8e8290e74f96ddccbc6d20) | FabioLima77 |
| 2026-12-13 | [fix(hopper-verifier): restore npm run verify:hopper on current main (…](https://github.com/morluto/rea/commit/25970da814db999d207396c2849e83397af6bca6) | Diego-9612 |
| 2026-12-13 | [fix(javascript): explain manual recovery on unsupported hosts (#11750)](https://github.com/morluto/rea/commit/0635a2301e865102bf11a9455aa83f5724a3324d) | ID-VerNe |
| 2026-12-13 | [test(mcp): traverse only schema-valued JSON Schema positions (#10458)](https://github.com/morluto/rea/commit/20edeadb3776710d022bbfec73b42d9abde814dd) | RealThanhNguyxn |
| 2026-12-13 | [docs(ghidra-dos): note overlay and disk-image coverage boundary (#19332)](https://github.com/morluto/rea/commit/8c3ef10bfe5e847818ac017f02c45dc3536bf6c2) | jjanow |
| 2026-12-13 | [fix(doctor): check Hopper's Python framework on macOS (#13167)](https://github.com/morluto/rea/commit/3d0447938417d51b4f0f4658515709ef0362efc2) | Diego-9612 |
| 2026-12-13 | [fix(mcp): bind typed budgets to stdio delivery refusals (#19293)](https://github.com/morluto/rea/commit/f5219d947b53b21dcad35bf5a044a794d88c2193) | RanaZaid26194 |
| 2026-12-13 | [fix(native)!: name the inspected plist as the inspect_plist Evidence …](https://github.com/morluto/rea/commit/928c4bf1b0b2c92177c0fcba2e1d22346e8f54d6) | lennartorlando |
| 2026-12-13 | [test(adb): bind snapshot cleanup fixtures to runtime ownership (#4741)](https://github.com/morluto/rea/commit/0c4d3bc2301e895ee925084d7cf1af752a929312) | siegfly |

[See all commits ↗](https://github.com/morluto/rea/commits)

## ⬇️ Get it

```bash
git clone https://github.com/morluto/rea.git
```
