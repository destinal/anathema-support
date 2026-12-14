# anathema-support

Test tools for [Anathema](https://github.com/summythq/anathema) (macOS 27 on regular PCs) that cannot live in its
MIT-licensed repository, and notes on running a macOS 27 guest in QEMU: two patches for QEMU, and
[recipes](qemu/RECIPES.md) for devices stock QEMU already has that macOS 27 drives with its own drivers (host folder
sharing over virtio-fs, panic reporting over pvpanic, host-guest sockets over vsock, a virtio keyboard,
tablet and mouse, and kernel debugging over KDP). [qemu/PASSTHROUGH.md](qemu/PASSTHROUGH.md) has research notes on passing real PCI devices
to the guest (VFIO), with a script that shows which of a machine's devices macOS 27's x86 drivers would take.

Licence: **GPL-2.0-or-later**, the same terms as QEMU, which the patches change (see [COPYING](COPYING)). Nothing
here is used by Anathema's loader, kexts or installer; it only builds the QEMU that tests them.

## The QEMU patches

| patch | what it does | what it lets you test |
|---|---|---|
| [`0001-hw-net-intel-ax200-model.patch`](qemu/patches/0001-hw-net-intel-ax200-model.patch) | Adds `-device iwl-ax200`: a device that looks like an Intel Wi-Fi 6 AX200 (PCI 8086:2723) to its driver, with simulated access points in front of a QEMU netdev. | Anathema's Wi-Fi drivers (`AnxWiFi80211`, `AnathemaWiFi`) without a real card: firmware load, scan, open and WPA2 join, data, rekeys, roaming. |
| [`0002-hw-pci-capabilities-ascending.patch`](qemu/patches/0002-hw-pci-capabilities-ascending.patch) | Links PCI capabilities in ascending offset order, as hardware does. Stock QEMU links each new one at the head of the list. | Modern VirtIO devices in a macOS guest: `virtio-blk-pci`, `virtio-net-pci`, `virtio-sound-pci` and a modern `virtio-serial-pci`. With stock QEMU, Apple's VirtIO transport never starts on them. |

Both apply to QEMU v11.1.4 without fuzz.

## Build

    qemu/build.sh          # clones QEMU v11.1.4, applies qemu/patches/, builds qemu-system-x86_64

Needs git, a C compiler, meson, ninja, glib2, pixman and libslirp. The result is
`~/anathema-qemu/build/qemu-system-x86_64` (`AX200_WORK` changes the directory). To move to a newer QEMU, change
`QEMU_TAG` in `build.sh`, rebuild with `--clean`, and refresh a patch if it no longer applies.

## The emulated AX200

    -netdev user,id=wan -device iwl-ax200,netdev=wan,id=wifi

| network         | security       | password   | channel |
|-----------------|----------------|------------|---------|
| `anathema-open` | open           |            | 6       |
| `anathema`      | WPA2-PSK, CCMP | `anathema` | 11      |

It is not a radio and does not run Intel's firmware: it answers the way the firmware does at the host interface
(PCIe registers, context-info boot, RX/TX rings, commands and notifications). [qemu/MODEL.md](qemu/MODEL.md) has
what it does, how it was checked against Linux's iwlwifi, and what is faked.

Device properties for driver tests, all off by default: `roam-ap` (a second `anathema` access point on channel 1),
`ap5` (`anathema-5g`, open, 5 GHz), `hidden-ap` (`anathema-hidden`, open, name hidden), `lar`, and the run-time
switches `aps-off` (bitmask), `tx-hold` and `ptk-rekey`.

The guest needs Intel's firmware for the card (`iwlwifi-cc-a0-77.ucode`). It is not in this repository; Anathema's
stick build fetches it (`tools/m27/drivers/wifi/fetch_firmware.py` there).

## VirtIO for a macOS guest

Apple's VirtIO PCI transport walks the vendor capabilities of a modern (1.0) device and, when they are linked from
the highest offset down, goes round between two of them for ever. With `0002` applied the walk ends and the
devices start. Legacy VirtIO devices (`disable-modern=on`) work on stock QEMU and do not need the patch.

Tested with macOS 27.3 under KVM: boot from `virtio-blk-pci`, network on `virtio-net-pci`, sound on
`virtio-sound-pci`, and adb over a modern `virtio-serial-pci` console. Host folder sharing over `vhost-user-fs-pci` needs it too: see
[qemu/RECIPES.md](qemu/RECIPES.md).
