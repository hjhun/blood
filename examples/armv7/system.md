# ARMv7 system emulation

Use the [cross-build instructions](README.md) to build armfs-demo,
armproc-demo and armcheck-demo in the same temporary workspace. Keep
`work` and `ARM_ROOT` set. Install cpio, gzip and qemu-system-arm on the
host. In a fresh temporary directory, set these absolute paths in Bash.

* BUSYBOX points to the static armhf executable from busybox-static
  (tested with Ubuntu 1.36.1-6ubuntu3).
* KERNEL points to the zImage from Debian bookworm linux-image-armmp
  (tested with linux-image-6.1.0-50-armmp, version 6.1.176-1).
  Use the non-LPAE build for the A9.
* DTB points to vexpress-v2p-ca9.dtb from the same kernel package.

The packages can be extracted with dpkg-deb -x without installing a guest
kernel on the host. For example, with Debian bookworm armhf package indexes
configured, download the versioned dependency shown by
`apt-cache depends linux-image-armmp:armhf`. The image is under boot and the
device tree is under usr/lib/linux-image-*/ in the extracted tree.

Run the following block once per fresh directory. The guest runs from an
initramfs with tmpfs scratch space, loopback and no external NIC or host
filesystem mounts. Each VM must finish all 17 tests. The summary gives
MemTotal in KiB, mean elapsed milliseconds over three stress runs and the
largest final stress RSS sample in bytes. Keep the serial logs for diagnosis.

```bash
set -euo pipefail
mkdir -p guest/{bin,dev,etc,lib,proc,run,sbin,sys,tmp,usr}
cp "$BUSYBOX" guest/bin/busybox
for app in mkdir echo pwd sleep cat kill ls timeout env sh grep; do
  ln -s busybox "guest/bin/$app"
done
cp -L "$ARM_ROOT"/usr/arm-linux-gnueabihf/lib/{ld-linux-armhf.so.3,libatomic.so.1,libc.so.6,libgcc_s.so.1,libm.so.6} guest/lib/
cp "$work"/{armfs,armproc,armcheck}-demo guest/
printf '127.0.0.1 localhost\n::1 localhost\n' >guest/etc/hosts
cat >guest/init <<'INIT'
#!/bin/sh
export PATH=/bin:/sbin:/usr/bin
/bin/busybox mount -t devtmpfs devtmpfs /dev
/bin/busybox mount -t proc proc /proc
/bin/busybox mount -t sysfs sysfs /sys
/bin/busybox mount -t tmpfs tmpfs /tmp
/bin/busybox uname -a
grep MemTotal /proc/meminfo
grep 'CPU part' /proc/cpuinfo
cd /tmp
export ARMHF_TEST=parent BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1
for test in armfs-demo armproc-demo; do
  timeout 25 "/$test"
  echo "RESULT $test $?"
done
timeout 25 /armfs-demo range
echo "RESULT range $?"
/bin/busybox ip link set lo up
export BLOOD_THREADS=4
for mode in threads timeout pool stress stress stress pwait dns tcp tcp6 udp udp6 parallel clients; do
  read start _ </proc/uptime
  timeout 20 /armcheck-demo "$mode"
  echo "RESULT $mode $?"
  read end _ </proc/uptime
  echo "TIME $mode $start $end"
done
echo VM_DONE
/bin/busybox poweroff -f
INIT
chmod +x guest/init
(cd guest && find . -print0 | cpio --null -o -H newc --owner=0:0 --quiet | gzip -1 > ../guest.gz)
for cpu in a7 a9 a15; do
  board=(-M virt)
  if [[ $cpu == a9 ]]; then board=(-M vexpress-a9 -dtb "$DTB"); fi
  for mem in 256 512 1024; do
    log="boot-$cpu-$mem.log"
    timeout 90 qemu-system-arm "${board[@]}" -cpu "cortex-$cpu" -m "$mem" -smp 2 \
      -nodefaults -display none -audio none -serial stdio -no-reboot -nic none \
      -kernel "$KERNEL" -initrd guest.gz -append "console=ttyAMA0 rdinit=/init panic=1 loglevel=5" \
      > "$log" 2>&1
    grep -q VM_DONE "$log"
    [[ $(grep -c '^RESULT .* 0[[:space:]]*$' "$log") == 17 ]]
    awk '/MemTotal/ {mem=$2} /^TIME stress/ {s+=$4-$3; n++}
         /^mutex=/ {split($4,a,"/"); if(a[2]+0>rss) rss=a[2]+0}
         END {if(n!=3 || !rss) exit 1; printf "%s %d %.0f %d\n", FILENAME, mem, s*1000/n, rss}' "$log"
  done
done
```

On VExpress the device tree describes four CPUs. The kernel may report
failures for CPUs 2 and 3 with the requested two virtual CPUs. Check for two
CPU part lines per boot (0xc07, 0xc09 or 0xc0f). Display and PCI devices are
unused. The dns case resolves localhost via /etc/hosts. External name lookup
and HTTPS have separate [user-mode tests](README.md#external-dns-and-https).

The integrated branch adds a seventeenth invocation, armfs-demo range. It
requires fallocate and copy_file_range to succeed on the guest's tmpfs.
The probe checks the allocated size, copied byte count and destination
contents. Use a full Linux guest because user-mode emulation can return
ENOSYS for the raw syscall.
