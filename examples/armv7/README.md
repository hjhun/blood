# Cross-compile for ARMv7 Linux

This example builds a little-endian ARMv7-A executable for a glibc hard-float
userland (armhf). The compiler runs on the build host. The target needs the
armhf dynamic loader and compatible shared libraries. Use a sysroot matching
the deployment system. The 64-bit time entry points require glibc 2.34 or later.

## Build on x86-64 Linux

Use a Blood bootstrap compiler (tested with v0.0.30), Clang with the ARM
backend, LLD, the GNU armhf cross toolchain, binutils and QEMU user mode.
On Ubuntu 24.04 the cross tools are available as `clang-18`, `lld-18`,
`gcc-arm-linux-gnueabihf`, `libc6-dev-armhf-cross`, `binutils` and `qemu-user`.

From the repository root, build the modified compiler and stage a small
workspace with this checkout's standard library. Using the bootstrap
compiler's installed standard library would omit the ARMv7 runtime changes.

```sh
repo=$PWD
work=$(mktemp -d)
sh tools/stage-bootstrap-ws.sh "$work/bootstrap"
(
  cd "$work/bootstrap" && blood load --stage-only . &&
    blood build --dev blood.drive.main -o "$work/blood-new"
)
cp -R std examples/armv7 examples/armcheck examples/armabi examples/armfs examples/armproc "$work/"
echo 'Workspace { members: ["std", "armv7", "armcheck", "armabi", "armfs", "armproc"] }' > "$work/workspace.blood"
cd "$work"
```

Use a Clang wrapper to locate the cross toolchain. For Ubuntu packages
installed system-wide, use `ARM_ROOT=/`. For packages unpacked in a separate
directory, point `ARM_ROOT` at the directory containing `usr/arm-linux-gnueabihf`.
Keep the wrapper name ending in `-clang`.

```sh
export ARM_ROOT=/
cat > arm-linux-gnueabihf-clang <<'SH'
#!/bin/sh
exec clang-18 --target=armv7-unknown-linux-gnueabihf \
  --sysroot="$ARM_ROOT" --gcc-toolchain="$ARM_ROOT/usr" -fuse-ld=lld "$@"
SH
chmod +x arm-linux-gnueabihf-clang
export BLOOD_CC="$PWD/arm-linux-gnueabihf-clang"
./blood-new build armv7.main --target linux-armv7 -o ./demo
```

The full triple `armv7-unknown-linux-gnueabihf` and the spelling
`armv7-linux-gnueabihf` also work. The machine name `armv7l` alone does
not specify a floating-point ABI.

## Verify

```sh
readelf -h -A ./demo
ARMHF_TEST=env-ok qemu-arm -cpu cortex-a7 \
  -L "$ARM_ROOT/usr/arm-linux-gnueabihf" ./demo first second
```

Expect ELF32, ARM, EABI5, hard-float ABI, CPU architecture v7 and
`Tag_ABI_VFP_args: VFP registers`. The example reads two arguments and an
environment variable, grows a vector and prints `first/second env-ok 9801`
with exit status 0. On an armhf device run `ARMHF_TEST=env-ok ./demo first second`.

## ABI, file metadata and atomics

The [ABI check](../armabi/main.blood) uses a fresh directory, a filesystem
with nanosecond timestamps, Linux statx support and a mounted procfs.
The fixture has a fixed length and timestamp so the test detects incorrect
field offsets even when the system call succeeds.

```sh
./blood-new build armabi.main --target linux-armv7 -o ./armabi-demo
(
  set -e
  cd "$(mktemp -d)"
  printf 'armhf!' > fixture
  touch -d '@1700000000.123456789' fixture
  BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 timeout 20s qemu-arm -cpu cortex-a7 \
    -L "$ARM_ROOT/usr/arm-linux-gnueabihf" "$work/armabi-demo"
  TZ=EST5 BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 timeout 20s qemu-arm -cpu cortex-a7 \
    -L "$ARM_ROOT/usr/arm-linux-gnueabihf" "$work/armabi-demo" records
)
```

Expect `armabi ok` after the flag, atomic operation and metadata checks.
The records mode checks the UTC offset and sendmsg, writev and recvmsg on a local
socket pair. It includes an empty writev and an invalid descriptor. It does not require kernel TLS offload.

Run `./armabi-demo time64` in a writable directory on an armhf system with
a time64-capable kernel and nanosecond file timestamps. It creates its own
file, sets timestamps at the 2038 boundary and in 2040 by path and descriptor,
and reads them through the opposite interface. The system clock is unchanged.

## Filesystem and large offsets

Run the [filesystem check](../armfs/main.blood) in a fresh directory on a
sparse-file-capable Linux filesystem with procfs and OFD locks. Use QEMU
8.2 for this test. QEMU 5.2 returned data from 64 KiB for a mapping
requested at 4 GiB + 64 KiB in both Blood and a C control.

```sh
./blood-new build armfs.main --target linux-armv7 -o ./armfs-demo
(
  set -e
  cd "$(mktemp -d)"
  BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 timeout 30s qemu-arm -cpu cortex-a7 \
    -L "$ARM_ROOT/usr/arm-linux-gnueabihf" "$work/armfs-demo"
  test ! -e armfs-test
)
```

Expect `oversize=12` (ENOMEM) and `armfs ok`. A short mapping at a large
file offset must succeed. Mapping the entire range must fail cleanly.

## Processes and runtime services

Build with `./blood-new build armproc.main --target linux-armv7 -o ./armproc-demo`.
Run inside an armhf Linux system, including a full-system QEMU guest, with
procfs, /bin/sh, /bin/cat and /bin/sleep available.

```sh
ARMHF_TEST=parent BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 timeout 30s ./armproc-demo
```

Expect `armproc ok`. The [test](../armproc/main.blood) distinguishes a
missing program from one that exits 127. QEMU user mode 5.2 and 8.2
reported the latter in both cases, even with a C control. Use a guest
kernel for this test. The loader check calls getpid from libc through
a function pointer. The FFI declarations are local to this example.

## Threads and loopback networking

Build the [runtime checks](../armcheck/main.blood) in the same workspace.
The network cases bind ephemeral loopback ports. Enable IPv6 loopback for
`tcp6`, `udp6` and `parallel`. The resolver check needs a local `localhost` entry.

```sh
./blood-new build armcheck.main --target linux-armv7 -o ./armcheck-demo
for mode in threads timeout pool stress dns tcp tcp6 udp udp6 parallel clients; do
  BLOOD_THREADS=4 BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 \
    timeout 15s qemu-arm -cpu cortex-a7 -L "$ARM_ROOT/usr/arm-linux-gnueabihf" \
    ./armcheck-demo "$mode" || exit 1
done
```

Each case prints its name followed by `ok` and exits with status 0.
On a device, run the same cases directly, for example
`BLOOD_THREADS=4 timeout 15s ./armcheck-demo parallel`.

- `threads` sends a value over a channel and joins a dedicated OS thread.
  `timeout` checks a timed wait before and after notification.
  `pool` checks 4,096 results from a parallel map.
  `stress` exercises 128,000 contended mutex and atomic updates, 64 more
  channel exchanges on dedicated threads and a descriptor-count check.
  It needs procfs and reports resident memory before and after.
- `tcp` and `tcp6` check connect, accept, readiness with a 64-bit token,
  bidirectional data and half-close. `parallel` runs both on separate threads.
- `udp` and `udp6` verify the sender address, port and reply payload.
  `dns` resolves `localhost`.
- `clients` sends a unique byte per client to a shared server and checks
  the echo, with 64 clients per transport and address family.
- Run `./armcheck-demo pwait` in an ARM Linux guest with kernel 5.11 or
  newer. This calls epoll_pwait2 directly. The user-mode emulators tested
  here lack this call, so the regular TCP tests also exercise the fallback.

## External DNS and HTTPS

The [opt-in checks](../armhttps/main.blood) contact `example.com`. They need
a working resolver, outbound HTTPS access, an accurate clock and a system
CA bundle. The examples opt into native FFI and use `tls.awslc.Live`. The first
build downloads the [fork armhf archive](../../pkg/tls/awslc/armv7.md) and
verifies its SHA-256 pin. Subsequent builds can reuse the cached archive.
The pinned client requires glibc 2.38. For older systems see the
[local build](../../pkg/tls/awslc/armv7.md#use-a-local-build-without-the-release).

Run from the temporary workspace above. Keep the packages in a separate
workspace so the offline examples stay independent of HTTP and TLS.

```sh
mkdir -p "$work/webtest/pkg"
cp -R "$repo/std" "$repo/examples/armhttps" "$work/webtest/"
for pkg in verify schedule html tls http; do
  cp -R "$repo/pkg/$pkg" "$work/webtest/pkg/"
done
cd "$work/webtest"
echo 'Workspace { members: ["std", "pkg/verify", "pkg/schedule", "pkg/html", "pkg/tls", "pkg/tls/io", "pkg/tls/awslc", "pkg/http", "pkg/http/client", "pkg/http/internal/test_support", "armhttps"] }' > workspace.blood
../blood-new build armhttps.main --target linux-armv7 -o ./armhttps-demo
for mode in dns https untrusted; do
  BLOOD_THREADS=4 timeout 40s qemu-arm -cpu cortex-a7 \
    -L "$ARM_ROOT/usr/arm-linux-gnueabihf" ./armhttps-demo "$mode" || exit 1
done
cd "$work"
```

- `dns` prints the addresses returned by the system resolver. Addresses and
  their order can change.
- `https` requires HTTP 200 and the text `Example Domain` in the body.
- `untrusted` repeats the request with an empty trust store and succeeds only
  if the client rejects the certificate with `UnknownCa`.

On an armhf device, run the three modes directly, for example
`BLOOD_THREADS=4 timeout 40s ./armhttps-demo https`.

## Experimental scope

Only executables and LLVM IR are supported. Library output, C records passed
by value and native crash unwinding are unsupported. The checks above ran
under QEMU user mode 5.2 and 8.2. Both exercised the `epoll_wait` fallback because
QEMU returned `ENOSYS` for `epoll_pwait2`. The external test resolved both
IPv4 and IPv6 addresses. HTTPS ran over IPv4. Physical ARM hardware and
external IPv6 connections remain unverified.
There is no native ARMv7 compiler distribution. This target excludes
soft-float, musl and Android.

For HTTP/1.1, HTTP/2, WebSocket and negative certificate tests on loopback,
continue with the [local interoperability example](../armhttp/README.md).

Use the [full Linux guest matrix](system.md) for process creation, direct
epoll_pwait2, constrained RAM and Cortex-A7, A9 and A15 coverage.

## Support matrix

| Area | Coverage | Limits |
| --- | --- | --- |
| Build | x86-64 Linux to glibc armhf, ARMv7-A ELF32, EABI5, VFP arguments | Executable and IR only. No ARMv7-hosted compiler. |
| Runtime | CPU detection, atomic operations across 32-bit carry, clocks, signal handlers, random bytes, shared object loading | No native crash unwinding or C aggregate arguments by value. |
| Files | Metadata with nanoseconds, directories, symlinks, locks, sparse I/O and mmap above 4 GiB | Use QEMU user 8.2 or the Linux guest for the mapping test. |
| Processes | Spawn, pipes, argv, environment, exit codes and signals | Use a Linux guest to distinguish missing executables from exit 127. |
| Concurrency | Threads, channel handoff, mutexes, worker pool and timeouts | Bounded stress with four workers. |
| Sockets | Concurrent IPv4 and IPv6 TCP and UDP loopback, epoll_wait and epoll_pwait2 | Direct epoll_pwait2 tested in Linux guests only. |
| External network | A and AAAA records, IPv4 HTTPS, rejection of an empty trust store | No external IPv6 route during testing. |
| Web protocols | Local HTTP/1.1, HTTP/2, WebSocket, TLS 1.3, certificate expiry and address mismatch | tls.awslc.Live with a fork build of AWS-LC 5.19.0. Client probes only. |
| CPU and RAM | Two virtual cores each of Cortex-A7, A9 and A15, each at 256, 512 and 1024 MiB | [Guest measurements](../../aidlc-docs/armv7-stabilization.md#phase-4--constrained-guests). Physical devices unverified. |

The [Actions workflow](../../.github/workflows/armv7.yml) runs on pushes to
feat/linux-armv7. It uses the pinned bootstrap compiler and Ubuntu 24.04.
It builds the five core examples, then runs the argument, ABI, filesystem,
thread and socket checks under qemu-arm for each CPU. It only builds the
process probe. The A7 job also links both AWS-LC probes, reusing the
verified archive offline for the second build. Run the [guest matrix](system.md) separately for process and
kernel coverage. The external HTTPS and local protocol tests are opt-in.

The v0.0.30 seed cannot parse the new linux-armv7 native archive target in
the full workspace. Always bootstrap in a fresh directory as above. Use the
resulting blood-new compiler for the full checkout and the web examples.

## Long-running workload

Use a Linux guest or board with procfs and IPv4 and IPv6 loopback enabled.
Run the one-minute pilot first. The full workload keeps a single process
and worker pool alive for at least 24 hours. Use a persistent working
directory for the log. A host-side limit also covers a stuck guest.

```sh
export BLOOD_THREADS=4 BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1
timeout 180 ./armcheck-demo soak-short &&
  timeout 90000 ./armcheck-demo soak >soak.log 2>&1
```

Each round runs the stress check and 256 loopback exchanges, then reports
monotonic elapsed seconds, open descriptor count, thread count and resident
bytes. The next round starts after a five-second sleep. A failing exchange,
incorrect counter, changing descriptor count or missing measurement fails
the run. Look for a sustained increase in resident bytes or thread count
even if the command exits successfully. Inspect the last line for
`soak ok` and verify that the final sample covers at least 86400 seconds.

The scheduler periodically reads /proc and cgroup telemetry on another
thread. Each descriptor count is the minimum of five samples ten
milliseconds apart. This measures descriptors that remain open across
the sampling interval. A round fails if the counts before and after the
stress workload differ, or if the post-network count differs from round
one. A short-lived descriptor can escape this check.
