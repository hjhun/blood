# Linux armhf TLS archive

The [fork release](https://github.com/hjhun/blood/releases/tag/awslc-5.19.0-1-linux-armv7)
supplies the static SSL and crypto libraries for `tls.awslc` on `linux-armv7`.
This is a community build of [AWS-LC v5.19.0](https://github.com/aws/aws-lc/tree/99ba05918ab9a80159d7404f8aefc2c21fb668ed).
AWS and Anomaly do not publish this binary. The package manifest pins its SHA-256.
It contains no Argon2 library and makes no FIPS claim. The normal Blood cross
build uses the downloaded archive without Go or CMake. See the
[external HTTPS probe](../../../examples/armv7/README.md#external-dns-and-https)
and [local HTTP/2 and certificate tests](../../../examples/armhttp/README.md).

## Rebuild from source

Use a fresh directory on Ubuntu 24.04 with Git, Bash, Perl, CMake, Ninja,
Go 1.22, Clang 18, armhf binutils, gcc-arm-linux-gnueabihf,
libc6-dev-armhf-cross and libstdc++-13-dev-armhf-cross. The published build
used Clang 18.1.3 and an unpacked Ubuntu sysroot. For system packages use
ARM_ROOT=/ as below. The first pass collects ARM symbols. The second
applies the prefix and the extra C++ identifiers from the pinned
[Anomaly recipe](https://github.com/anomalyco/awslc/blob/9574f96ae7013fd1a25f23340703655fb36c97d2/scripts/build.py).
The recipe here is specific to Linux ELF and these source revisions.

```bash
set -euo pipefail
git clone --depth 1 -b v5.19.0 https://github.com/aws/aws-lc.git src
git clone --depth 1 -b v5.19.0-1 https://github.com/anomalyco/awslc.git wrapper
test "$(git -C src rev-parse HEAD)" = 99ba05918ab9a80159d7404f8aefc2c21fb668ed
test "$(git -C wrapper rev-parse HEAD)" = 9574f96ae7013fd1a25f23340703655fb36c97d2
ARM_ROOT=${ARM_ROOT:-/}
SDK="$ARM_ROOT/usr"
opts=(-G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_SHARED_LIBS=OFF \
  -DCMAKE_POSITION_INDEPENDENT_CODE=ON \
  -DBUILD_TESTING=OFF \
  -DBUILD_TOOL=OFF \
  -DBUILD_LIBSSL=ON \
  -DDISABLE_CPU_JITTER_ENTROPY=ON \
  -DGENERATE_RUST_BINDINGS=OFF \
  -DCMAKE_SYSTEM_NAME=Linux \
  -DCMAKE_SYSTEM_PROCESSOR=armv7 \
  -DCMAKE_C_COMPILER=clang-18 \
  -DCMAKE_CXX_COMPILER=clang++-18 \
  -DCMAKE_SYSROOT="$ARM_ROOT" \
  -DCMAKE_TRY_COMPILE_TARGET_TYPE=STATIC_LIBRARY)
for lang in C CXX ASM; do opts+=("-DCMAKE_${lang}_FLAGS=--target=armv7-unknown-linux-gnueabihf --gcc-toolchain=$SDK -ffile-prefix-map=$PWD=awslc"); done

cmake -S src -B one "${opts[@]}"
cmake --build one -j4 --target crypto ssl
export GOPATH="$PWD/gopath" GO111MODULE=off
mkdir -p "$GOPATH/src/github.com/aws"
ln -s "$PWD/src" "$GOPATH/src/github.com/aws/aws-lc"
go run src/util/read_symbols.go -obj-file-format elf -out raw one/crypto/libcrypto.a one/ssl/libssl.a
{ grep -E '^[A-Za-z_][A-Za-z0-9_]*$' raw; sed -n '/^    extra_cxx_symbols = \[/,/^    \]/s/^        "\([a-zA-Z0-9_]*\)",$/\1/p' wrapper/scripts/build.py; } | LC_ALL=C sort -u >symbols.txt
wc -l raw symbols.txt
cmake -S src -B two "${opts[@]}" -DBORINGSSL_PREFIX=anomaly_awslc -DBORINGSSL_PREFIX_SYMBOLS="$PWD/symbols.txt" -DCMAKE_INSTALL_PREFIX="$PWD/install" -DCMAKE_INSTALL_LIBDIR=lib
cmake --build two -j4 --target crypto ssl
cmake --install two
for lib in ssl crypto;do mv "install/lib/lib$lib.a" "install/lib/libanomaly_awslc_$lib.a";done

arm-linux-gnueabihf-nm -g --defined-only install/lib/*.a > defined
awk 'NF==3 && $3 !~ /anomaly_awslc/ {print; bad=1} END {exit bad}' defined
grep -q ' T anomaly_awslc_SSL_new$' defined
mkdir -p payload/lib payload/licenses
cp -R install/include payload/
cp install/lib/libanomaly_awslc_{ssl,crypto}.a payload/lib/
cp src/{LICENSE,NOTICE} payload/licenses/
cp wrapper/LICENSE payload/licenses/LICENSE.anomaly
cp symbols.txt payload/
cat >payload/BUILD.txt <<'EOF'
hjhun/blood linux-armv7 glibc hard-float TLS libraries, build 1
AWS-LC v5.19.0 99ba05918ab9a80159d7404f8aefc2c21fb668ed
Packaging reference anomalyco/awslc 9574f96ae7013fd1a25f23340703655fb36c97d2
Clang 18.1.3 armv7-unknown-linux-gnueabihf Release PIC
BUILD_TESTING=OFF BUILD_TOOL=OFF BUILD_SHARED_LIBS=OFF BUILD_LIBSSL=ON
DISABLE_CPU_JITTER_ENTROPY=ON GENERATE_RUST_BINDINGS=OFF
BORINGSSL_PREFIX=anomaly_awslc BORINGSSL_PREFIX_SYMBOLS=symbols.txt
Independent fork build for tls.awslc. No Argon2 library included.
EOF
tar --sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner -C payload -cf - BUILD.txt include lib licenses symbols.txt | gzip -n -9 > awslc-5.19.0-1-linux-armv7.tar.gz
sha256sum awslc-5.19.0-1-linux-armv7.tar.gz
```

Rebuilding with different host tools can change the hash. Keep the manifest
pin tied to the published bytes. Before distributing a new archive, inspect
the defined symbols, check the licenses and run both client probes using a
fresh package cache.
