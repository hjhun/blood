# ARMv7 Linux stabilization

## Inception

Build on x86-64 Linux for little-endian ARMv7-A, glibc 2.34 or newer and hard-float EABI. Start from `da12d1c` on `feat/linux-armv7`. The [initial port](armv7.md) established cross compilation, basic I/O, worker threads, loopback sockets and verified HTTPS. Retain the existing x86-64, AArch64 and WebAssembly backends. Keep the native ARM compiler as a separate project. Upstream submission needs the owner's approval.

## Construction and validation plan

| Phase | Deliverable | Acceptance evidence |
| --- | --- | --- |
| 1 | Inventory ILP32 assumptions across code generation, libc and kernel interfaces. Correct CPU dispatch, syscall arguments, record alignment, pointer widths and atomic operations. | Compare with the armhf sysroot and emitted IR. Reproduce faults under QEMU, rerun on fixed binaries, exercise other targets. |
| 2 | Exercise file and directory lifecycle, metadata, locking, large files, mapping, spawn, pipes, environment, signals, timers, random bytes and dynamic loading. | Check actual results and errors, including cleanup after failures. |
| 3 | Stress mutexes, atomics, channels and worker pools. Run concurrent TCP and UDP, epoll, HTTP/1.1, HTTP/2, WebSocket and TLS checks. Assess the official TLS backend. | Bound each run, measure descriptor and memory usage, check certificate rejection. Track external IPv6 and epoll_pwait2 separately. |
| 4 | Run Cortex-A7, A9 and A15 with 256, 512 and 1024 MiB constraints. Measure binary size, memory and runtime. | Record CPU, actual limits, metrics and command lines. Keep physical hardware results separate. |
| 5 | Make the build and regression suite repeatable in GitHub Actions. | Check reproducibility, matrix results, support table, outstanding limitations and upstream readiness. |

Commit verified changes per unit. Record unavailable hardware and environmental dependencies here and continue independent work. A passed fallback does not verify the primary path.

## Phase 1 investigation

The armhf sysroot uses four-byte pointers and longs. With `_FILE_OFFSET_BITS=64` and `_TIME_BITS=64`, a compiled C layout probe under Cortex-A7 reported eight-byte offsets and seconds, 16-byte timespecs and a 112-byte stat record. The fields for size, blocks and the three timestamps start at 40, 56, 64, 80 and 96 bytes. A native dirent64 has a 19-byte prefix. The compiler reports lock-free aligned 64-bit atomics. The C probe only establishes expected values. The Blood program must match them independently.

The initial runtime mapped unrecognized CPUs to x86-64. This selects incorrect file flags and syscall numbers even if a kernel knows how to run ARM EABI. Select the process ABI before consulting the kernel's machine string.

| Interface | ARM EABI number from asm/unistd-eabi.h | Risk to check |
| --- | --- | --- |
| fstatfs, getdents64, statx, renameat2 | 100, 217, 397, 382 | Register width, file layout, fallback behavior |
| futex, accept4, epoll_pwait2 | 240, 366, 441 | Relative time32, glibc dispatch, kernel time64 |
| perf_event_open, membarrier | 364, 389 | Architecture selection and argument widths |
| io_uring_setup, enter, register, pidfd_open | 425, 426, 427, 434 | Variadic pointer and integer widths |

### Unit 1A — architecture and file ABI

Before the change a six-byte fixture appeared to contain 34,359,742,464 bytes and its modification time was zero. `O_NOFOLLOW` was 131072 (ARM's `O_LARGEFILE`) and `O_DIRECTORY` was 65536. After the change, QEMU user mode on Cortex-A7 reported 6 bytes, 1700000000123456789 ns, and flags 32768 and 16384. The same run checked inode identity through fstatat and statx, listed a directory with getdents64, recognized procfs with fstatfs, and exercised 64-bit atomic fetch-add and compare-exchange across a 32-bit carry.

The runtime now distinguishes Armv7 in CpuArch. A 32-bit Linux process takes the ARM EABI path before reading host metadata. Raw Linux syscall wrappers use kernel integer widths and target-sized pointer words. The compiler selects the glibc time64 and large-file symbols and narrows native sizes, pointers and signed results at the C call boundary.

Open checks include vectored I/O and message headers, signal and process records, file mappings with large offsets, dynamic loading and any remaining 64-bit assumptions. The syscall inventory records the expected interface, not a claim that every kernel facility is available in QEMU.

### Unit 1B — local time and socket messages

The armhf libc probe measured 8 bytes per iovec, 28 per msghdr and 12 per cmsghdr. Before the fix, sending two buffers over loopback returned zero for ten input bytes. After packing native pointer and size fields, the peer received the exact ten bytes. The records mode also checks sendmsg and recvmsg together using a Unix socket pair. Both QEMU 5.2 and 8.2 returned ten bytes in each direction of the syscall trace. This covers the message layout. It does not establish kernel TLS offload support.

With TZ=EST5, reading a 64-bit word at byte 40 of struct tm returned a zone pointer (4678640 in one run). Reading the signed 32-bit field at byte 36 returned the expected -18000 seconds. The records mode checks this with a fixed Unix timestamp.

### Unit 1C — signals and sysroot checks

The original SIGUSR1 installation succeeded but a subsequent query returned a different mask. The armhf C probe measured a 140-byte sigaction with the mask, flags and restorer at bytes 4, 132 and 136. The runtime uses this record at the glibc boundary and keeps its existing 152-byte storage internally. The signal-safe path has its own conversion routines to preserve the runtime's call restrictions.

A Cortex-A7 test installed SIG_IGN with SIGUSR2 and signal 48 masked and SA_RESTART set. Both normal and signal-safe queries and replacements preserved the fields. Setting SIGKILL failed with EINVAL and the test restored the original SIGUSR1 action. The host test also covers the final mask word and signed flags. One concurrent terminal wake test failed once in the sandbox and passed on reruns both outside and inside it. The cause of that first failure remains undetermined.

The POSIX ABI test now checks the native message, resolver and signal layouts. To check the cross target, a temporary Blood driver emitted the same POSIX probe under QEMU. Clang 18 compiled it against the armhf sysroot (302 static assertions in the generated source). The native host probe passed too.

### Unit 1D — compiler-generated iovecs

The foreign signature checker accepts a read-only array of byte slices for writev, but ownership analysis rejected an ordinary call with borrowed_view. The compiler now treats precisely that argument as a read for the duration of the call. Mutable nested slices and raw pointer crossings remain restricted. On ARMv7 the LLVM backend copies the headers from 16-byte Blood slices to 8-byte native iovecs and releases the temporary after capturing errno. Payloads stay in the original buffers.

Native x86-64 and emulated armhf wrote the same ten bytes from three slices with an empty middle slice. An empty array returned zero. A negative descriptor returned EBADF. The records test received the exact concatenation of ten sendmsg bytes and five writev bytes under QEMU 5.2 and 8.2.

### Unit 1E — time64 and resource accounting

A small program reported 8,589,934,594 minor faults before this repair. The armhf time64 rusage header contains two 16-byte timevals followed by 14 four-byte signed longs. Its 88 bytes fit the runtime buffer. Reading each counter at its own offset avoids combining neighboring fields. The compiler selects the glibc 2.34 time64 symbols for getrusage, wait4, select and ppoll. On a rerun the program linked to __getrusage64 and returned 10,112 KiB peak RSS and 885 minor faults. These numbers include emulator effects. The 37 generated performance assertions compiled against the armhf headers.

### Phase 1 validation scope

The compiler and standard library passed host type checking after the iovec changes. The basic example emitted LLVM IR for x86-64 Linux, AArch64 Linux and Wasm32-WASI. Only x86-64 Linux ran the native comparison here. The cross checks cover a glibc hard-float process under QEMU user mode. Kernel features, device memory pressure, child processes and network behavior require separate runtime tests in the following phases. Continue to check individual interfaces against the sysroot when those tests uncover discrepancies.

## Phase 2 validation

### Unit 2A — filesystem and mappings

The armfs example uses a sparse file with a marker 4 GiB + 64 KiB from the start. On Cortex-A7 under QEMU 8.2, pread, pwrite and a four-byte mapping at that offset worked. A mapping spanning the whole range trapped with SIGILL in the size conversion. Private, shared read-only and shared writable mappings now return ENOMEM for lengths beyond the 32-bit slice limit. A small shared writable mapping was pinned, updated, released and read back through a separate mapping.

Byte-range locking originally failed with EINVAL. A C control with the same flock64 record and position failed with fcntl and succeeded with fcntl64. The compiler now uses fcntl64 on armhf. The test verifies a second descriptor sees both the conflict and release. It also checks exclusive creation, symlink reading, synchronization, flock, truncation, renaming and removal. The descriptor count was unchanged across 32 failed opens. The runner should verify that the temporary directory was removed.

QEMU 5.2 failed the large-offset mmap check. A standalone armhf C control wrote different four-byte markers at 64 KiB and 4 GiB + 64 KiB. Both QEMU versions traced the requested mmap2 page offset as 0x100010. Version 5.2 returned the low marker and 8.2 returned the high marker. Keep the full assertion and use 8.2 for this check. No physical device was available.

### Unit 2B — child processes, signals, clocks, entropy and loading

The armhf C probe measured 128 bytes for siginfo_t with si_pid at 12 and si_status at 20. The LP64 decoder returned the user ID (1000) instead of the child PID (55). The corrected decoder agrees with waitpid. The glibc spawn actions and attributes fit their existing buffers at 76 and 336 bytes. In a separate temporary build forcing the Linux fork and chdir fallback, the child lost its shell arguments because argv and envp contained eight-byte pointers. Packing native char** tables before fork restored both arguments and the inherited environment. The normal glibc path still uses posix_spawnp.

QEMU user mode has two limitations here. In a C control, 5.2 reported exit code 40 through waitid for a child that exited 42. Version 8.2 reported 42. Both versions returned success from posix_spawnp for a missing executable followed by child exit 127. Do not translate an ordinary exit 127 into ENOENT.

For independent validation, QEMU system 8.2.2 booted Ubuntu's armhf Linux 6.8.0-31-generic with two Cortex-A7 CPUs, 256 MiB and BusyBox in an initramfs. The C controls returned the correct status (42), spawn error (2), and high-offset mapping bytes. The complete armfs and armproc examples passed with scrubbing on and caching off, including child stdin, stdout, stderr, environment replacement and inheritance, working directory, nonzero exit, signal termination, SIGUSR1 delivery, timeout, a deliberate exit 127, and repeated missing-program failures without descriptor growth. A monotonic sleep, wall time, two 513-byte random requests and loading libc, resolving and calling getpid, lookup failures and dlclose also passed. The random check exercises the OS API only.

## Phase 3 validation

### Unit 3A — contention and concurrent clients

With BLOOD_THREADS=4, the pool ran eight batches of 16 jobs with 1,000 updates each. The mutex reached 128,000 and the atomic reached 4,295,095,295 from a starting value of 4,294,967,295. All 64 subsequent dedicated thread and channel exchanges completed. On the two-core Cortex-A7 Linux guest the descriptor count stayed at four. One measured run reported RSS of 2,359,296 bytes both before and after, while another grew by 131,072 bytes. The counts test bounded behavior during this workload and do not rule out slower leaks.

The clients test completed 64 exchanges for each combination of IPv4 or IPv6 and TCP or UDP, with distinct payloads and one bound server per combination. Both user-mode 8.2 and the guest passed. The guest also passed direct epoll_pwait2. User-mode 8.2 failed that direct call and passed the ordinary poller tests with the fallback.

The updated HTTPS client resolved two IPv4 and two IPv6 addresses for example.com, received HTTP 200 with 577 bytes and rejected the empty root set. External IPv6 routing was unavailable on the build host. The IPv6 loopback and DNS results cannot establish public IPv6 reachability.

### Unit 3B — HTTP and TLS interoperability

The [local test](../examples/armhttp/README.md) ran an ARM client against independent Node.js servers. HTTP/1.1 returned the expected body, cleartext HTTP/2 and TLS 1.3 HTTP/2 each delivered both responses, and the WebSocket server echoed the payload. With a private test CA, a certificate for a different IP produced NameMismatch and a zero-day leaf produced Expired. The tests used a fresh process with four workers, allocator scrubbing and disabled caching.

Building the external probe with tls.awslc.Live stopped at the package resolver. The pinned AWS-LC v5.19.0-1 release declares no native archive for linux-armv7. Publishing a verified armhf archive with the provider's build and release process remains a dependency for production TLS. All successful TLS probes explicitly used tls.Unaudited. No checks were disabled.

## Phase 4 — constrained guests

The [system test](../examples/armv7/system.md) used QEMU 8.2.2, Debian Linux 6.1.176-1 armmp, Ubuntu armhf glibc 2.39, two CPUs and four Blood workers. CPU part numbers matched the requested models in every boot. A7 and A15 used virt. A9 required vexpress-a9 and a non-LPAE kernel, so the same Debian kernel ran on all three. Every guest passed all 16 invocations, including three separate stress processes. All 27 stress runs retained four descriptors, completed 128,000 mutex updates and reached 4,295,095,295 on the atomic counter.

| CPU | RAM MiB | MemTotal KiB | Mean stress ms | Largest final RSS bytes |
| --- | ---: | ---: | ---: | ---: |
| A7 | 256 | 240940 | 220 | 2203648 |
| A7 | 512 | 500588 | 223 | 2187264 |
| A7 | 1024 | 1019916 | 227 | 2220032 |
| A9 | 256 | 241756 | 240 | 2211840 |
| A9 | 512 | 501404 | 267 | 2211840 |
| A9 | 1024 | 1020732 | 260 | 2281472 |
| A15 | 256 | 240940 | 243 | 2203648 |
| A15 | 512 | 500588 | 250 | 2207744 |
| A15 | 1024 | 1019916 | 250 | 2199552 |

Guest uptime has 10 ms resolution. Timing includes process startup and the timeout wrapper. The RSS samples exclude transient peaks. Emulation and concurrent host activity limit comparisons. Physical-board throughput, thermal behavior and memory pressure below 256 MiB remain unmeasured.

Default cross-build file sizes in bytes were 436,728 for armfs, 565,096 for armproc and 993,772 for armcheck. The separate user-mode web probes measured 4,755,588 for armhttps and 4,101,552 for armhttp. These sizes exclude the dynamic loader and shared libraries.

## Phase 5 — repeatability and review

The [fork workflow](../.github/workflows/armv7.yml) checks each CPU in a separate Ubuntu 24.04 job with read-only repository permissions. The seed comes from the existing SHA-256 pin. The [support table](../examples/armv7/README.md#support-matrix) identifies which checks need full-system emulation or external services.

Local rehearsal started from a clean source archive and an empty compiler cache. The v0.0.30 seed stage-loaded the workspace and built blood.drive.main. The compiler built all five core probes using Clang and LLD 18. Each CPU passed ELF and VFP inspection, exact argument and environment output, both ABI modes, the filesystem probe and eleven thread and network modes on QEMU user 8.2. The rebuilt armfs, armproc and armcheck executables matched the three guest binaries byte for byte. The lint ratchet against da12d1c found zero new findings across 47 compiler and standard library files, with 173 existing findings including advice.

### Upstream review checklist

* Review the compiler target and hard-float link policy against [issue 118](https://github.com/anomalyco/blood/issues/118). The fork starts from upstream commit 590b7c5.
* Include the migration for the new std.os.CpuArch.Armv7 case and a Breaking line in the proposed change description. Review the shared compiler borrow change and the POSIX layout and syscall changes independently.
* Retain the explicit experimental status. Collect an armhf device run, external IPv6 results and official TLS provider support before claiming those capabilities. Verify hosted CI and rerun the upstream gates on the proposed base.
* Keep upstream submission and merging subject to owner approval.

## Follow-up — AWS-LC client integration

The Phase 3B archive gap is resolved for this fork. The [armhf archive](../pkg/tls/awslc/armv7.md) uses the upstream AWS-LC v5.19.0 commit and the Anomaly symbol prefix. The binary is published by hjhun/blood. It is scoped to tls.awslc, without the Argon2 dependency of crypto.awslc. Existing platforms retain their original pins. Both ARM HTTP examples now require tls.awslc.Sys and tls.awslc.Live explicitly.

A fresh package cache downloaded and verified the published SHA-256 pin. The ordinary Clang wrapper built armhttps, then an offline build reused the cache for armhttp. The HTTPS executable's only dynamic dependency was libc.so.6. Under QEMU user 8.2, Cortex-A7, A9 and A15 resolved A and AAAA records for example.com, fetched HTTP 200 and 577 bytes with the expected page text, and rejected an empty trust store with UnknownCa. On Cortex-A7 the independent loopback server verified two HTTP/2 responses over TLS 1.3. The mismatched address and expired leaf produced NameMismatch and Expired. Physical boards, external IPv6 transport and the AWS-LC server role remain unverified.
