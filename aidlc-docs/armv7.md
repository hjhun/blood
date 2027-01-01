# ARMv7 Linux cross-compilation

## Inception

The target is little-endian ARMv7-A Linux with glibc and the hard-float EABI. The host is x86-64 Linux. Upstream issue [#118](https://github.com/anomalyco/blood/issues/118) describes the same deployment. Blood 0.0.30 rejects `--target linux-armv7` on a fresh `blood new smoke` project.

## Construction plan

1. Register a distinct target and 32-bit AAPCS profile. Preserve existing serialized tags. Reject soft-float, musl, Android, and unsupported library modes.
2. Use the LLVM ARM backend, Clang's ARMv7 data layout and a matching glibc sysroot. Check the hosted runtime independently of the WebAssembly backend.
3. Check target round trips, integer widths, link policy and regressions. Build and execute a program under QEMU, checking ELF class, machine, float ABI, output and exit status.

Building the compiler on ARM, GUI support and non-glibc targets are outside this increment.

## Construction

- Added `linux-armv7` as a distinct LLVM target. Existing ARM64 and x86-64 targets keep their names and enum positions. The driver accepts the GNU hard-float triple with or without the `unknown` vendor.
- Lower native pointer arrays, libc word sizes, arena mappings and futex calls for the 32-bit ABI. The runtime keeps its 64-bit representation for Blood addresses and file offsets. The C boundary uses glibc's time64 and large-file entry points where needed.
- Validate ARM ELF32 object sections and reuse the existing dependent-library checks. ARM inputs are currently read into memory, including archives.
- Reject library links and C records passed by value. Omit native crash unwinding.

## Validation

The [example](../examples/armv7/README.md) documents the build and acceptance checks. The reference environment uses an x86-64 Linux host, the v0.0.30 bootstrap compiler, Clang and LLD 18, Ubuntu's glibc 2.39 armhf sysroot and QEMU user mode with a Cortex-A7 CPU.

The acceptance criteria are an ELF32 ARM EABI5 executable with VFP argument passing, exact output `first/second env-ok 9801` and exit status 0. Separately exercise basic file reads through glibc. No physical ARM device was used.

## Results

The example passed on QEMU with runtime scrubbing enabled and caching disabled. The executable used `/lib/ld-linux-armhf.so.3` and advertised VFP register arguments. Omitting the arguments returned status 2 as expected. A second build emitted LLVM IR for the canonical triple. Additional programs read a text file and checked the wall and monotonic clocks. The clock program linked `__clock_gettime64@GLIBC_2.34`.

## Thread and network follow-up

The first armhf builds failed to start dedicated threads, crashed on multiple pool workers, and failed TCP, UDP and hostname resolution. Fixes cover pthread callback pointers, libc word sizes, timed futex waits, 32-bit address space limits for C strings, glibc address records, socket timeouts, accept and aligned epoll records.

The [armcheck program](../examples/armcheck/main.blood) passed all nine cases on Cortex-A7 under QEMU 5.2 and 8.2 and on the x86-64 host. With runtime scrubbing enabled and caching disabled, the pool case passed ten runs each at one, two and four threads. Concurrent IPv4 and IPv6 TCP passed ten runs. QEMU traces showed actual thread creation and a timed futex wait. The emulator returned ENOSYS for epoll_pwait2, so only the epoll_wait fallback ran successfully. Network coverage is limited to loopback and localhost resolution.

## External DNS and HTTPS follow-up

The [opt-in network checks](../examples/armhttps/main.blood) passed on the ARMv7 hard-float executable under QEMU 5.2 and 8.2 and on x86-64 Linux. The system resolver returned both A and AAAA records for `example.com`. Blood's test-only TLS 1.3 backend loaded the system CA bundle and retrieved the expected page over IPv4 with HTTP 200. With an empty trust store the same endpoint failed with `UnknownCa`. No runtime changes were needed. The host had no external IPv6 route, so IPv6 HTTPS and physical ARM hardware remain untested.
