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
work=$(mktemp -d)
blood load --stage-only .
blood build --dev blood.drive.main -o "$work/blood-new"
cp -R std examples/armv7 "$work/"
echo 'Workspace { members: ["std", "armv7"] }' > "$work/workspace.blood"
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

## Experimental scope

Only executables and LLVM IR are supported. Library output, C records passed
by value and native crash unwinding are unsupported. Threading, networking
and other platform-specific standard library APIs have not been validated.
There is no native ARMv7 compiler distribution. This target excludes
soft-float, musl and Android.
