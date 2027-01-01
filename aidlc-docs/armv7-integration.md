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
descriptor floor of five. The long run began in a fresh guest on
2027-01-01 at 20:50 UTC. At the owner's request QEMU was stopped with
SIGTERM at 23:27:48 UTC. The final completed round measured 9,428 seconds
(2 h 37 min 8 s). This is a partial observation. The harness returned 1
because manual termination prevented the 24-hour completion marker.

- All 1,658 consecutive rounds completed with matching mutex and atomic
  counters and 424,448 total loopback exchanges. No workload error was
  logged before termination.
- Post-network descriptor floors were five throughout. Samples showed
  five to seven threads and RSS from 2,146,304 to 2,469,888 bytes.
  Mean RSS for the first and last 500 rounds was approximately 2,337,850
  and 2,341,010 bytes. This small difference does not rule out slow leaks.
- Local evidence file blood-armv7-soak.log has SHA-256
  `d8fcdd074ee8b694f3cb72654f9d29751215237bcba8061766e4b00cc9763615`.
  Neither a 24-hour pass nor a physical device run is claimed.

## Phase 9 — compatibility

The integrated binaries ran under QEMU system 8.2 on two virtual cores.
Each line represents the combinations actually run. Kernels before 5.11
exercise the fallback through the ordinary poller and omit direct epoll_pwait2.

| Guest kernel | CPU | MiB | glibc | Tests passed per boot |
| --- | --- | --- | --- | --- |
| Debian 4.19.0-21-armmp | A7 | 256 | 2.34 | 16/16 |
| Ubuntu 5.4.0-26-generic | A7 | 256 | 2.34 | 16/16 |
| Debian 5.10.0-32-armmp | A7 | 256 | 2.34 | 16/16 |
| Ubuntu 5.15.0-25-generic | A7 | 256 | 2.34 | 17/17 |
| Debian 6.1.0-50-armmp | A7 | 64, 128, 256 | 2.36 | 17/17 |
| Debian 6.1.0-50-armmp | A9 | 256 | 2.36 | 17/17 |
| Ubuntu 6.8.0-31-generic | A15 | 256 | 2.39 | 17/17 |

Both 5.4 and 5.15 initially timed out before the clock and random marker.
On 5.15 strace showed zero available entropy, EAGAIN on a nonblocking
getrandom and a subsequent blocking getrandom. Both passed with the
matching virtio-rng.ko loaded in the guest and a QEMU virtio-rng-device
backed by host /dev/urandom. The tests retained their original timeouts.

QEMU user 8.2 passed the argument check, eleven armcheck modes and all
three external modes with glibc 2.34 on Cortex-A8, Cortex-A8 without NEON
and Cortex-A7 without NEON. Disable both NEON and VFP-D32 together.
Cortex-A9 used 2.36 and Cortex-A15 used 2.39. The external probe used
the Phase 7 compatibility build. Each got HTTP 200 with 577 bytes and
rejected an empty trust store. Cortex-A5 is absent from this QEMU CPU
list. Reducing guest RAM does not check every allocation failure path.

The separate time64 mode passed on Cortex-A7 under user emulation with
all three glibc versions. It verifies timestamp nanoseconds across the
signed 32-bit seconds limit with a temporary file and the host filesystem.
This result does not imply time64 support in the older guest kernels.

## Phase 10 — existing targets

The integrated compiler built the probes for linux-x64 and linux-arm64.
Both returned `first/second env-ok 9801`, passed kernel file-range copy
and passed threads, timeout, pool, stress, DNS, TCP and UDP on both IP
families, parallel and clients. DNS here tests the loopback fixture.
Linux x64 ran natively. Linux arm64 used QEMU user 8.2.

The process suite passed natively on x64 and in a two-core QEMU arm64
guest with CPU max, 512 MiB, Debian 6.1.0-50-arm64 and BusyBox. This
includes loader calls, capture, waitid, pipes, cwd, signals, timeouts,
exit 127 and eight missing executable errors with stable descriptors.
Use the full guest for process semantics. User emulation can turn a
failed exec into exit 127. A Cortex-A57 guest exited with SIGILL. The
upstream linux-arm64 target already selects armv8.2-a+dotprod+lse in
compiler/codegen/target_profile.blood.

A separate argument-free WASI probe compiled and ran under Node WASI,
printing `squares=9801`. The argument-dependent example built but exited
2. The wasm entry in compiler/llvm/llvm_unit_entry.blood passes zero
arguments in both revisions. No Windows or Apple runtime was exercised.

The initial integrated check found a missing fourth prepare_function
argument in compiler/llvm/inline_line_tests.blood, also present in
9c9ea7bb after 29947d92. Commit cc6792bf passes TreMode.Accum in the test
helper. The targeted inline line test passed. This independent correction
is isolated at the start of the review series.

The integrated `blood check compiler/ std/` passed. The default lint
ratchet returned zero but explicitly refused the base due to the same TRE
error. Its 1,098 shadow findings against an empty report cannot measure
the change. For a controlled comparison use review/armv7-base, which
differs from 9c9ea7bb by the one test argument.

## Phase 11 — native dependencies

Keep the published fork archive and SHA-256 unchanged on feat/linux-armv7.
The upstream review core retains the original tls.awslc manifest. The
additional archive, web examples, documentation and CI step belong in a
separate optional commit. An upstream archive would need its own publisher,
URL, digest, ABI inspection and end-to-end tests before inclusion.

Tested the [source option](../pkg/tls/awslc/armv7.md#use-a-local-build-without-the-release)
in a fresh workspace with a fresh cache, BLOOD_OFFLINE=1 and no archive
entries. Used the prefixed Phase 7 AWS-LC libraries. The linked executable
imported symbols through GLIBC_2.34. QEMU Cortex-A7 with glibc 2.34
resolved A and AAAA records, received 577 bytes with HTTP 200 and rejected
an empty trust store. The pinned client imports GLIBC_2.38. Both tests
use the Blood AWS-LC backend. The local route leaves the published package
and normal verification path intact.

## Phase 12 — review series and regression evidence

Use the local review branches or the incremental blood-armv7-review.bundle
with upstream commit 9c9ea7bb4513a832d98dd8577c350a9288ddd021 available.
The bundle contains three branch tips and four commits. The feature branch
retains its merge history. The series excludes the AI-DLC notes.

| Commit | Scope | Review focus |
| --- | --- | --- |
| 2a056ef6 (review/armv7-base) | Test fixture | Independent upstream TRE call correction |
| f25ee65e | Runtime and compiler | Exhaustive CPU dispatch, EABI records and syscalls, pointer widths, time64, LLVM lowering, migration and tests |
| 86a41cd9 (review/armv7-core) | Core examples, CI and targets | QEMU matrix and deployment constraints. Original upstream TLS package unchanged |
| 3eaee561 (review/armv7-tls) | Optional web integration | Fork-specific archive, opt-in probes and source build |

Check the split with the following commands in a checkout containing
the local refs. The last comparison should list only AI-DLC documents.

```sh
git diff --exit-code 9c9ea7bb review/armv7-core -- pkg/tls
git diff --check 9c9ea7bb review/armv7-tls
git diff --name-only review/armv7-tls feat/linux-armv7
```

- The 27 changed test files initially had one failure. The test runner
  identified /tmp as a checkout and rejected the DWARF object cache.
  A clean TMPDIR under /var/tmp passed the isolated case and the combined
  rerun. Blood reported 819 passed, zero failures and three skips, with
  360 cached verdicts. Two Windows tests require Windows and one test
  requires BLOOD_TEST_STD_STORE.
- Full compiler and std lint returned 1 with 309 warnings and 18,788
  advice entries. The corrected-base ratchet over changed compiler and
  std files with advice included had zero new findings, 1,093 total
  across 98 files. The full tree remains outside a zero-warning gate.
- After dropping the unused Env requirement, the five core examples had
  zero lint findings. The process test passed again on native x64 and
  in arm64 and armhf guests. The v0.0.30 seed loaded the full core tree.
  Strict kaizen and whitespace checks passed.
- Retain experimental status. Board execution, public IPv6, Apple and
  Windows runtime coverage remain open. Respect CONTRIBUTING.md. This
  review series is local and no upstream submission is planned.

The [fork CI run](https://github.com/hjhun/blood/actions/runs/53204375043)
for 3f6908f1 passed all three jobs on Cortex-A7, A9 and A15. The final
follow-up only records the endurance observations and this CI result.
