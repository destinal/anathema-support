# QEMU recipes for a macOS 27 guest

Two devices that stock QEMU already has and that macOS 27.3 already has drivers for. Neither is a patch to QEMU: each
is a few command-line options, plus what the Anathema image needs to carry.

| recipe | QEMU device | Apple's driver (27.3 KDK) | what it gives you |
|---|---|---|---|
| [Host folder sharing](#host-folder-sharing-virtio-fs) | `vhost-user-fs-pci` + `virtiofsd` | `AppleVirtIOFS`, inside `AppleVirtIO.kext` | A host folder mounted in the guest: copy builds and test files in without rebuilding the disk image. |
| [Panic reporting](#panic-reporting-pvpanic) | `pvpanic` (ISA, ACPI `QEMU0001`) | `ApplePVPanicISA`, in `ApplePVPanic.kext` | QEMU learns of a kernel panic directly: it pauses the guest and QMP says `guest-panicked`. No reading of the serial log. |

Tested with macOS 27.3 (26C5056a) under KVM on a Linux host, QEMU v11.1.4.

## Host folder sharing (virtio-fs)

### Host

[virtiofsd](https://gitlab.com/virtio-fs/virtiofsd) serves the folder (packaged as `virtiofsd` on Debian and
Arch; tested with 1.15). It can run as your user, without root:

    virtiofsd --socket-path=/run/user/$UID/vfs.sock --shared-dir=$HOME/share --sandbox none --cache auto \
      --xattr --xattrmap ':map::user.macos.:' \
      --translate-uid squash-guest:0:$(id -u):4294967295 --translate-gid squash-guest:0:$(id -g):4294967295 \
      --translate-uid squash-host:0:501:4294967295 --translate-gid squash-host:0:20:4294967295 &

Why each option is there:

- `--sandbox none`: an unprivileged virtiofsd cannot set up its namespace sandbox.
- `--translate-uid/gid squash-guest:...`: an unprivileged virtiofsd cannot create files as other users. Without
  this, every write from the guest (as root or as the user) fails with "Operation not permitted". With it, every
  file the guest creates belongs to you on the host.
- `--translate-uid/gid squash-host:...`: host files appear in the guest as uid 501, gid 20 (staff), the first
  macOS user.
- `--xattr --xattrmap ':map::user.macos.:'`: macOS uses extended attributes everywhere (`com.apple.quarantine`,
  `com.apple.TextEncoding`, ...). Without `--xattr` they fail with ENOSYS. Linux only accepts namespaced names, so
  without the map they fail with EOPNOTSUPP. With the map, `com.apple.quarantine` is stored as
  `user.macos.com.apple.quarantine` on the host. Linux allows no `user.*` attributes on symlinks, so `cp -R` warns
  "could not copy extended attributes" for each symlink; the link itself is copied.

### QEMU

vhost-user needs guest RAM to be shared memory. Add, with the same size as `-m`:

    -m 6G -object memory-backend-memfd,id=mem,size=6G,share=on -machine memory-backend=mem \
    -chardev socket,id=vfs,path=/run/user/$UID/vfs.sock -device vhost-user-fs-pci,chardev=vfs,tag=host

`vhost-user-fs-pci` is a modern-only VirtIO device, so it needs the QEMU built with
[`0002-hw-pci-capabilities-ascending.patch`](patches/0002-hw-pci-capabilities-ascending.patch) (see the
[README](../README.md#virtio-for-a-macos-guest)). Start virtiofsd first; restarting it means restarting the VM.

### Guest

Nothing to build: `AppleVirtIO.kext` (already in the kext collection of an Anathema image with VirtIO) matches the
device and shows the tag (`ioreg` class `AppleVirtIOFS`, property `AppleVirtIOFSTag`), and the image's own
`mount_virtiofs` (`/System/Library/Filesystems/virtiofs.fs`) has an x86_64 slice:

    sudo mkdir -p /Volumes/host && sudo mount_virtiofs host /Volumes/host

### What was seen

Headless guest (1 and 4 vCPUs):

- mount in 14 ms
- 64 MiB read with matching SHA-256, about 79 MB/s uncached
- 256 MiB written, byte-identical on the host, about 70 MB/s
- 2,985 small files copied and verified, about 130 files/s on 1 vCPU
- rename, mkdir, chmod, hard and symbolic links, `flock`
- programs run straight from the share
- host edits visible at once
- xattrs round-trip
- umount and remount work
- no errors in the guest log

Desktop guest: TextEdit opened a file from the share and saved an edit (temporary file, rename and its xattrs all
landed on the host). Not tested: Finder browsing the share, long soak runs, DAX.

## Panic reporting (pvpanic)

### QEMU

    -device pvpanic,events=1 -action panic=pause

- `events=1` matters. QEMU's default offers every event (7 on v11.1.4). `ApplePVPanic` reads the offered events
  at panic time and sends "crash loaded" whenever it is offered, falling back to "panicked" otherwise. QEMU only
  logs a "crash loaded" event (`GUEST_CRASHLOADED`): no pause, no `guest-panicked` status. Offering only
  "panicked" makes the driver send it.
- `-action panic=pause` keeps the guest's memory and registers for a look (or `dump-guest-memory`);
  `shutdown`, `exit-failure` and `none` are the other choices.

A test harness then asks QMP:

    {"execute": "query-status"}   ->   {"return": {"status": "guest-panicked", ...}}

or waits for the `GUEST_PANICKED` event.

### Guest

The kext collection has to carry the driver, and two Anathema fixes are needed:

- `com.apple.driver.ApplePVPanic` linked in. It is a small kext from the 27.3 KDK that needs only the IOKit and
  libkern KPIs. The driver also has an MMIO variant for Apple's arm64 virtual machines, unused here.
- [summythq/anathema#130](https://github.com/summythq/anathema/pull/130): `ApplePVPanicISA::start` takes the
  device only if its I/O range is tagged `kIOACPIIOSpace` (`getTag() & 1`), as Apple's ACPI platform tags it.
  `AnathemaACPIPlatform` tagged no ranges, so the device (`PEVT`, `QEMU0001`, port 0x505) was published and no
  driver attached.
- [summythq/anathema#129](https://github.com/summythq/anathema/pull/129): without it, any panic with a kext frame in
  its backtrace faulted inside XNU's panic log writer and recursed until the machine reset. The platform panic
  hook that `ApplePVPanic` uses runs after the log, so it was never reached.

### What was seen

The test was a headless guest with all three in place and a known reproducible panic: a legacy `virtio-serial-pci`
with MSI-X makes `AppleVirtIOConsole` fault when the line opens. That panic produced:

- one panic, no nesting, and a complete panic log through the in-memory stackshot
- QEMU paused, with QMP reporting `guest-panicked`

Clean boots were otherwise unchanged.

Triggers that do *not* work on a release 27.3 kernel, for anyone looking for a test switch: dtrace's `panic()`
(destructive actions are refused with SIP on), and QMP `inject-nmi` (with `debug=0x14e` the NMI is only counted,
`machdep.misc.nmis`).
