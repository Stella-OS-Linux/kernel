# Stella Kernel 2.0 for Ryzen 5 5500 and Radeon RX 550

## Source and recipe

The source is the signed CachyOS release asset for Linux 7.3.5,
tag `cachyos-7.3.5-2`, commit `1ac42d4fa557ecd640dd7283d1be49e1ad526492`.
The tarball SHA-256 is `bb22ad99e1042fae883bab71366f8339367b74c045004fe92ad4923339092e07`.
The PKGBUILD pins the BLAKE2b-512 digest and the release signer's primary
fingerprint, `E8B9AA39F054E30E8290D492C3C4820857F654FE`. To build on Arch,
import that public key into the build user's keyring and run `makepkg -s`.
The verified signature covers the compressed release tarball.

Both CachyOS package recipes use this source and the same seed config.
The default recipe selects EEVDF, LLVM LTO, AutoFDO and Propeller. Its BORE
sibling adds a scheduler patch and can be built with GCC. Stella uses the
BORE recipe's config as its starting point, then applies the product choices
below and resolves them with Kconfig. The checked-in config is the resolved
build config. Hardware module discovery was used for inventory only.

[Release asset and signature](https://github.com/CachyOS/linux/releases/tag/cachyos-7.3.5-2) ·
[Default recipe](https://github.com/CachyOS/linux-cachyos/tree/6c4d2ba46a5ed60c88c7d49c77b0fd1c500c2df5/linux-cachyos) ·
[BORE recipe](https://github.com/CachyOS/linux-cachyos/tree/6c4d2ba46a5ed60c88c7d49c77b0fd1c500c2df5/linux-cachyos-bore)

The baseline is Stella 1.6 at tag `v6.19.8-4`, commit
`9551cad763d0b1a96814108764e7dc3c8933fd4c`. The 6.19 recipe fetched the tarball and BORE patch from the Stella domain,
patched six TTM/DMEM changes locally, and defaulted to host-native tuning.
The two release packages now have explicit package functions. The kernel
installs its image and pkgbase marker alongside its signed, compressed
modules. The headers use the release's own external-module installation
script, generated headers, symbol versions, objtool, resolve_btfids and base
vmlinux for module BTF. Rust drivers and external Rust module support are
outside this GCC console profile. Its hardware, NTSYNC, BPF and sched_ext use
C implementations. Rust, rust-src and bindgen are absent from makedepends.
The recipe also drops the optional ZFS, r8125, NVIDIA and debug package
builders and the unrelated virtual provides from the old kernel.

## Historical patch inventory

| File in Stella 1.6 | Classification for 7.3.5 | Implementation in the new source |
| --- | --- | --- |
| stella-bore.patch | legacy-6.19 | Official 7.3 BORE patch at CachyOS/kernel-patches commit `664442dd1a913ef8838453828d26ae13b2e7334d` is active. |
| 0001-bore-cachy.patch | duplicate | Byte-identical to stella-bore.patch. |
| 0001-vram.patch | obsolete-upstream | dmem.c implements dmem_cgroup_below_min and dmem_cgroup_below_low. |
| 0002-vram.patch | obsolete-upstream | cgroup.h and dmem.c provide common-ancestor lookup for cgroups and DMEM pools. |
| 0003-vram.patch | obsolete-upstream | ttm_bo.c implements ttm_bo_alloc_at_place and carries allocation state across attempts. |
| 0004-vram.patch | obsolete-upstream | ttm_resource_try_charge precedes ttm_resource_alloc. Successful allocation transfers ownership of the charge. |
| 0005-vram.patch | obsolete-upstream | The allocation path tests both protection levels when deciding whether to evict. |
| 0006-vram.patch | obsolete-upstream | The eviction walk obtains the common ancestor for the protected allocation and the victim. |
| vock-vram-01.patch through vock-vram-06.patch | duplicate | Each SHA-256 equals that of the correspondingly numbered VRAM patch. |

All historical files remain in the repository. The six VRAM changes were
checked in both vanilla v7.3.5 and the selected CachyOS source. AMDGPU
registers a region named `drm/%s/vram` using the GPU's physical VRAM size
and attaches it to the TTM manager. On the running CachyOS kernel the target
GPU exposes `drm/0000:01:00.0/vram 4294967296` in `dmem.capacity`.

[Stable cgroup helpers](https://github.com/gregkh/linux/blob/v7.3.5/kernel/cgroup/dmem.c) ·
[Stable TTM allocation and eviction](https://github.com/gregkh/linux/blob/v7.3.5/drivers/gpu/drm/ttm/ttm_bo.c) ·
[Stable TTM resources](https://github.com/gregkh/linux/blob/v7.3.5/drivers/gpu/drm/ttm/ttm_resource.c) ·
[Active BORE patch](https://github.com/CachyOS/kernel-patches/blob/664442dd1a913ef8838453828d26ae13b2e7334d/7.3/sched/0001-bore-cachy.patch)

## Target and live environment

| Hardware detected on CachyOS | Kernel path |
| --- | --- |
| Ryzen 5 5500, Cezanne, 6 cores / 12 threads, ASUS TUF GAMING B550M-PLUS, 31.1 GiB usable RAM, 64-bit UEFI | AMD P-state, microcode loader, AMD IOMMU, EFI stub and variables |
| Lexa 1002:699f, 4 GiB | amdgpu as a module, Display Core, TTM, KMS and render nodes. The PCI table maps it to POLARIS12 and vi.c selects gfx_v8_0_ip_block. |
| HDMI/DP 1002:aae0 and 1002:1637, onboard HDA 1022:15e3, Realtek ALCS1200A, H210 USB audio | snd_hda_intel handles the AMD controllers, with ATI HDMI, Realtek codecs and USB Audio. |
| Kingston NV2 2646:5017, chipset SATA 1022:43eb | nvme and ahci |
| USB 1022:43ee and 1022:1639, Microsoft mouse and SIGMACHIP keyboard | xHCI, HID, USB mass storage and UAS |
| Realtek RTL8125 10ec:8125 | r8169, IPv4, IPv6, packet sockets and wireless regulatory support |
| No PCI/USB Wi-Fi or Bluetooth adapter identified | cfg80211/mac80211, PCI and USB Wi-Fi modules, btusb, classic Bluetooth, LE, HIDP and UHID remain enabled for onboarding and controllers. |

The ISO lists linux-firmware and amd-ucode. Its mkinitcpio configuration
loads amdgpu early. ArchISO uses SquashFS/XZ, loop, OverlayFS, ISO9660 and
tmpfs. NBD and NFS remain available to its PXE hooks. Calamares offers ext4,
Btrfs and XFS. GPT, FAT/VFAT, NVMe, SATA, SCSI disk, USB storage, NTFS3
and exFAT cover the installer and removable Steam libraries.

IA32 emulation is enabled by default. X32 ABI retains its independent
6.19 setting. The profile retains user, PID, mount and network namespaces,
seccomp, futexes and eventfd. NTSYNC is the `NTSYNC` tristate in
drivers/misc/Kconfig, built as ntsync. The input profile includes evdev,
hidraw, uinput, xpad, Nintendo, Sony, PlayStation, Steam and generic HID.

## CPU, latency and security

Kconfig provides GENERIC_CPU with X86_64_VERSION=3 and MZEN4 as a separate
choice. Zen 3 uses the generic v3 choice plus Kbuild KCFLAGS=-march=znver3
for GCC. Target compilation is independent of host-native CFLAGS. The
profile keeps 1000 Hz, full preemption with dynamic override, the performance
governor, NO_HZ_FULL, THP always and O3. Full dynticks requires a CPU mask
at boot for isolated CPUs. BORE defaults on in the fair class. Privileged
userspace can attach a sched_ext scheduler through BPF struct_ops.

The BPF syscall, JIT, perf, BTF and module BTF remain enabled. Unprivileged
BPF defaults off. The cgroup configuration includes the CPU, cpuset,
memory, I/O, PIDs and device-memory controllers. The 6.19 effective config
disabled CPU_MITIGATIONS, RANDOMIZE_BASE and STACKPROTECTOR. All three are
enabled in 2.0, including strong stack protection. This difference matters
when interpreting future performance comparisons. Strict kernel and module
RWX, SMEP/SMAP and NX on capable x86 hardware, AMD IOMMU and module
signatures remain in place. Modules are signed during installation with
SHA-512. Signature enforcement retains the prior permissive default.

## Device and debug reductions

| Removed from the CachyOS profile | Platform reason or retained path |
| --- | --- |
| i915, Xe, Nouveau, legacy Radeon, SI/CIK, datacenter and guest DRM, legacy PCI framebuffers | Lexa uses GFX8 amdgpu. SimpleDRM, EFI framebuffer and framebuffer console cover early output. |
| VirtualBox, VMware, Hyper-V, Xen, paravirtualized guests, virtio transports and guest devices, KVM and VFIO | The console boots on bare metal. PCI enumeration, DMA mapping and the AMD IOMMU remain. |
| RDMA/InfiniBand, Fibre Channel/NVMe fabrics, SCSI HBA drivers, PATA and non-AHCI SATA controllers | The physical storage controllers use AHCI and NVMe. SCSI disk remains for AHCI and USB. |
| Other PCI Ethernet vendor families | The onboard NIC uses r8169. USB networking and Wi-Fi have separate driver menus. |
| CAN, amateur radio, ISDN, ATM, industrial GPIB and Comedi | Onboarding and gamepad input use Ethernet/Wi-Fi, USB and Bluetooth. |
| TV, video capture, radio and FireWire host support | Display output is DRM/KMS. HDA and USB Audio retain their own ALSA paths. |
| Mac platform, Chromebook, Surface, Intel platform-specific and other vendor notebook drivers, legacy PCMCIA | The target uses ASUS desktop ACPI and PCIe. ASUS platform support and peripheral HID remain available. |
| Legacy PCI sound cards, SoC audio machines and Intel/NVIDIA HDMI codecs | AMD HDA controllers use snd_hda_intel, ATI HDMI and Realtek codecs. |
| Legacy monitors/sensors, add-on RTCs, industrial regulators, FPGA and touchscreens | Retained CMOS, AMD/ASUS monitoring and cooler support cover the target. Gamepads and generic USB HID retain their own input drivers. |
| kexec, crash dump, handover and runtime test facilities | The UEFI boot and installation workflow starts a fresh kernel. |
| Cluster and special-purpose filesystems including GFS2, OCFS2, Ceph and OrangeFS | The live image, installer choices and secondary Steam library filesystems remain supported. |

The release disables DYNAMIC_DEBUG, SLUB_DEBUG, PAGE_POISONING, KFENCE,
SHRINKER_DEBUG, RCU_TRACE, DEBUG_MEMORY_INIT and DEBUG_RODATA_TEST.
DEBUG_KERNEL gates the DWARF choice used by BTF. DYNAMIC_DEBUG_CORE,
tracepoints, ftrace and perf remain available. Runtime checks such as USB,
MMC, SPI loopback and PCI endpoint tests are disabled.

Future controlled measurements include CPU isolation with NO_HZ_FULL, THP
compaction stalls, and the cost of CPU mitigations under representative
workloads. Candidate for `linux-stella-next`: AMDGPU sparse binding / VM
update batching. There is no additional patch for that candidate in 2.0.

## Verified package measurements

Counts use the resolved config from each headers package. Disabled counts
include explicit `# CONFIG_… is not set` entries. Kconfig omits hidden
symbols whose dependencies evaluate to false. Module counts use actual
packaged .ko files, including compressed modules. Sizes are bytes. The tree
includes vmlinuz and module metadata shipped in the runtime package.

| Measurement | 6.19.8-4 | 7.3.5-1 |
| --- | ---: | ---: |
| CONFIG=y | 2524 | 2549 |
| CONFIG=m | 3955 | 3498 |
| Explicitly disabled | 1000 | 1458 |
| Packaged modules | 3957 | 3517 |
| vmlinuz | 12039168 | 17150464 |
| Compressed module files | 83804525 | 78480673 |
| Installed module tree | 96147554 | 95916904 |
| Runtime archive | 96205979 | 95767169 |
| Headers archive | 68477985 | 36234339 |

The 7.3.5-1 runtime SHA-256 is
`03952f7c720ab136d58f10381d6e044cc9bcf3dd0f0dd0043e785db10d7155f4`.
The headers SHA-256 is
`eebc6dacd40cf7c59d6d920e2ef412650cd1bb2495e7b123b01f93d84ce442e2`.
Both are x86_64 packages. Unprivileged package inspection and depmod on an
extracted tree confirmed the image, module dependencies, Polaris PCI alias,
NTSYNC signature and AMDGPU's DMEM registration symbol. An external module
compiled against the extracted headers with BTF and vermagic 7.3.5-1-stella.

The build host ran CachyOS 7.3.4-1-cachyos. The full build took 27 min 12 s.
Repackaging took 21 s after stripping the two host tools in the headers to
remove build-directory references. Both commands exited successfully.
Objtool reported a stack-state mismatch in ath11k_mac_op_assign_vif_chanctx
during compilation. The inventory had no ath11k device for runtime testing.
Build dependencies were checked with pacman. The host required interactive
sudo for bc, so the build used bc from the CachyOS package in a private PATH
after verifying the package database digest and the package signature.

The local build-evidence directory holds hardware inventory, build logs,
package file listings, metadata and the validation output. DMEM capacity on
the new kernel, boot from USB and device operation require bare-metal testing.
