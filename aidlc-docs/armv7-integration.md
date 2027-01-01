# Linux armhf integration

## Inception

Continue the [stabilization work](armv7-stabilization.md) from hjhun/blood
1984ae0e. Preserve the original branch during integration. Target ARMv7-A
Linux hard-float with glibc. Record hardware and emulation results separately.
Respect the upstream [contribution policy](../CONTRIBUTING.md).

| Phase | Work | Evidence |
| --- | --- | --- |
| 6 | Integrate upstream dev and resolve ABI changes | Bootstrap and cross-build, targeted system and compiler tests |
| 7 | Physical device validation | Device logs if available. Owner confirmed no board is available and requested continuing with this item unverified. |
| 8 | Long-running stability | Per-process memory, descriptor and thread observations, error counts and duration |
| 9 | Compatibility | Identify tested libc, kernel and CPU combinations, including failures |
| 10 | Regression | Separate compile, link and execution results on existing targets |
| 11 | TLS packaging | Isolate the fork dependency and document native artifact provenance |
| 12 | Review | Organize dependencies and verification evidence. No upstream submission. |

## Phase 6 — integration decisions

The common ancestor is 590b7c5c. The integration joins 341 commits on upstream
dev through 9c9ea7bb with 17 commits on the fork. Five paths had conflicts.

- Follow upstream's relocation of the linker diagnostics and DWARF CLI tests.
  Extend the architecture matches in their new locations.
- Keep both the map length regression and the new Bionic syscall gate test.
- Keep the pointer-sized pthread entry adapter and the upstream pool exit cleanup.
- Select renameat2 and copy_file_range independently. The ARM EABI syscall
  numbers are 382 and 391. Pass descriptors, length and flags in 32-bit words
  and pass the two offsets as pointers to 64-bit integers. Use fallocate64 for
  the upstream preallocation path.

Upstream also changed the task pool provider to std.tasks.Tasks.Live and
split live HTTP functions into http.client. The device probes and workspace
lists use those names. The pinned v0.0.30 compiler successfully built the
integrated compiler through tools/stage-bootstrap-ws.sh. That compiler built
all five core programs and both web programs. Six focused tests passed for
the ARM LLVM profile, mapping sizes and the Bionic syscall gate. The ABI
program passed both modes under QEMU user 8.2. The two-core Cortex-A7 guest
with 256 MiB and Debian Linux 6.1 passed all 17 invocations, including range.
The external probe got HTTP 200 with 577 bytes and rejected an empty root
store. The local HTTP/1.1, HTTP/2, WebSocket, TLS 1.3, mismatch and expiry
checks passed. Use the integrated compiler on PATH for blood-dev lint
comparisons because the seed cannot parse the linux-armv7 archive target.

## Phase 7 — physical device handoff

The owner confirmed that no physical ARMv7 board was available and asked
to continue. Hardware status remains unverified. Keep the original test
kit and prepare a separate integration kit using the Phase 6 sources and
the AWS-LC build with Debian 12 headers. On a board, record CPU model,
kernel, glibc version, free memory, uptime, the kit checksum and the test
log. Test offline first, then the full run with DNS, system CA roots and
a correct clock. Keep emulator results separate.

The separate blood-armv7-integration.tar.gz bundle uses the same 14 checks
as the initial kit. Under QEMU user mode with Debian glibc 2.36, 14/14
passed. In a BusyBox guest, the 11 offline checks and the additional
epoll_pwait2 check passed. Both executables require at most GLIBC_2.34
versioned symbols. These checks do not establish physical board support.

## Phase 8 — single-process endurance

The first one-minute trial stopped on round 3 when a single fd snapshot
changed from six to five. A guest strace reproduced a five-to-four
transition and showed the scheduler reading /proc/stat concurrently with
the test listing /proc/self/fd. Sample over 40 ms and compare the minimum
at each checkpoint. Retain strict equality within each stress round and
across the post-network checkpoints. Run in a two-core Cortex-A7 guest with
Debian 6.1, glibc 2.36, 256 MiB, four workers, allocator scrubbing and cache
disabled. Run the [documented workload](../examples/armv7/README.md#long-running-workload)
under a watchdog and report completion separately from launch.

The revised pilot completed 11 rounds over 62 seconds with a post-network
descriptor floor of five. The 24-hour run began in a fresh guest on
2027-01-01 at 20:50 UTC. Completion and trends require the final log.
