# Denon PRIME 4 Firmware Image Structure

> **Note:** This document covers the **AZ01** firmware container format in detail. For a comparison of all three Engine OS 5.x firmware formats (AZ01, AZ0x, SC6000), see [[Firmware formats comparison]].

## Table of Contents

- [Overview](#overview)
- [Image Layout](#image-layout)
- [Header Format](#header-format-offset-0x00-160-bytes)
- [Partition Table](#partition-table-offset-0xa0-4096-bytes)
- [XZ Compressed Filesystem](#xz-compressed-filesystem-offset-0x7d0194)
- [Boot Process](#boot-process)
  - [U-Boot Bootloader](#1-uboot-bootloader)
  - [Linux Kernel](#2-linux-kernel)
  - [Device Tree Blob](#3-device-tree-blob)
  - [Root Filesystem](#4-root-filesystem)
- [Update Mechanism](#update-mechanism)
- [Security](#security)
- [Build System](#build-system)
- [Reverse Engineering Notes](#reverse-engineering-notes)
- [References](#references)

## Overview

The Denon PRIME 4 firmware update image (`PRIME4-5.0.0-Update.img`) is a custom container format that wraps an XZ-compressed EXT2 filesystem. The image contains the bootloader (U-Boot), Linux kernel, device tree blob, and root filesystem with Qt-based application.

**Image Size:** 182,211,296 bytes (173.9 MB)  
**XZ Compressed Data:** 174,018,892 bytes (166.0 MB) at offset 0x7D0194  
**Decompressed Filesystem:** 515,374,080 bytes (491.5 MB)

## Image Layout

```mermaid
graph LR
    subgraph Header["Header (160 bytes)"]
        H1[0x00 - Magic: AZ01]
        H2[0x04 - Version: 1]
        H3[0x08 - Header Size: 0xA0]
        H4[0x0C - Description]
        H5[0x28 - Product Codes]
        H6[0x50 - Description 2]
        H7[0x80 - PARTP Marker]
    end
    subgraph PartTable["Partition Table (4096 bytes)"]
        P1[0xA0 - PARTP entries]
        P2[80 bytes per entry]
        P3[Name, SHA1, flags]
    end
    subgraph Padding["Padding"]
        PAD[0x1080 - 0x7D0193]
    end
    subgraph XZData["XZ Compressed Data (174 MB)"]
        XZ1[0x7D0194 - XZ magic: fd37 7a58]
        XZ2[515 MB decompressed]
        XZ3[EXT2 filesystem]
    end
    H1 --> P1
    P1 --> PAD
    PAD --> XZ1
    XZ1 --> XZ2
    XZ2 --> XZ3
    style Header fill:#E8F4F8
    style PartTable fill:#FFF3CD
    style XZData fill:#D4EDDA
```

The image is a custom **AZ01 container** with three main sections:

1. **Header** (160 bytes) - Metadata about the firmware image
2. **Partition Table** (4096 bytes) - SHA1 hashes and metadata for each partition
3. **XZ Compressed Data** (174 MB) - The actual root filesystem

## Header Format (offset 0x00, 160 bytes)

The header contains metadata about the firmware image:

| Offset | Size | Field | Value (5.0.0) | Description |
|--------|------|-------|---------------|-------------|
| 0x00 | 4 | Magic | `AZ01` | Image format identifier |
| 0x04 | 4 | Version | `1` | Header version |
| 0x08 | 4 | Header Size | `0xA0` (160) | Size of header in bytes |
| 0x0C | 4 | Description Length | `0x17` (23) | Length of description string |
| 0x10 | 23 | Description | `SNAPSHOT-20260507060852` | Build snapshot identifier |
| 0x27 | 1 | Padding | `0x00` | Alignment padding |
| 0x28 | 4 | Product Code Count | `3` | Number of product codes |
| 0x2C | 6 | Product Code 1 | `inmusic,jc11` | Product code pair |
| 0x32 | 6 | Product Code 2 | `inmusic,jc16` | Product code pair |
| 0x38 | 6 | Product Code 3 | `inmusic,nh08` | Product code pair |
| 0x3E | 2 | Padding | `0x0000` | Alignment padding |
| 0x40 | 4 | Count | `3` | Another count field |
| 0x44 | 12 | Values | `0x15e4d008, 0x15e4d00b, 0x21` | Unknown values |
| 0x50 | 4 | Description 2 Length | `0x21` (33) | Length of second description |
| 0x54 | 33 | Description 2 | `Planck AZ01 Console upgrade Image` | Human-readable description |
| 0x75 | 7 | Padding | `0x00...` | Alignment padding |
| 0x80 | 5 | Partition Table Marker | `PARTP` | Marks start of partition table |

### Product Codes

The product codes stored in the header vary by format:

- **AZ01:** `vendor,code` pairs (e.g., `inmusic,jc11`), stored as `[4-byte length][string][padding]` sequences
- **AZ0x:** Short codes (e.g., `JC11S`, `RMZ2`), stored as null-terminated strings after the description
- **SC6000:** Same as AZ01 format

See [[Device List]] for the complete mapping of product codes to devices.

**Note:** Multiple product codes in the header indicate the firmware image is compatible with multiple device variants. For example, `PRIME4-5.0.0-Update.img` contains codes for `jc11` (PRIME 4), `jc16` (PRIME 2), and `nh08` (Mixstream Pro), meaning it can be flashed to any of these devices.

## Partition Table (offset 0xA0, 4096 bytes)

The partition table contains metadata about firmware partitions. Each entry is 80 bytes:

### Partition Entry Format

| Offset (from entry start) | Size | Field | Description |
|---------------------------|------|-------|-------------|
| 0x00 | 5 | Marker | `PARTP` or `PARTX` (80 bytes) |
| 0x05 | 3 | Reserved | Padding |
| 0x08 | 8 | Offset | 64-bit LE offset (appears to be placeholder) |
| 0x10 | 4 | Name Length | Length of partition name |
| 0x14 | N | Name | Null-terminated partition name |
| 0x1A+2N | 2 | Padding | Alignment padding |
| 0x1C+2N | 4 | Compression ID | Algorithm identifier (4 = none) |
| 0x20+2N | 4 | Compression Name | Algorithm name (e.g., "none") |
| 0x24+2N | 4 | Flags | Partition flags |
| 0x28+2N | 4 | Signature Algorithm ID | Hash algorithm (4 = sha1) |
| 0x2C+2N | 4 | Signature Algorithm Name | Hash name (e.g., "sha1") |
| 0x30+2N | 4 | Signature Length | Length of SHA1 hash (0x14 = 20) |
| 0x34+2N | 20 | Signature | SHA1 hash of partition data |

### Known Partitions

Based on the manifest and partition table:

| Name | Size | Algorithm | SHA1 |
|------|------|-----------|------|
| `boot` | 0x200000 (2 MB) | none | `77c32868c5da1014d4e7a660ecf4f84ce06a620a` |
| `splash` | 0x400000 (4 MB) | none | `3040d1e4e31e397862283949f3e8b1d706635953` |
| `system` | 0x20000000 (512 MB) | none | `761b3710e51312f9a5253923634b6a4893016f5c` |
| `cache` | 0x2000000 (32 MB) | none | `0000000000000000000000000000000000000000` |
| `recovery` | 0x4000000 (64 MB) | none | `a312316ea89d9397efd0002d9670787661a1b5f4` |
| `misc` | 0x100000 (1 MB) | none | `0000000000000000000000000000000000000000` |
| `firmware` | 0x10000000 (256 MB) | none | `0000000000000000000000000000000000000000` |
| `data` | 0x30000000 (768 MB) | none | `0000000000000000000000000000000000000000` |
| `persist` | 0x2000000 (32 MB) | none | `0000000000000000000000000000000000000000` |

**Note:** The "offset" field in the partition table entries appears to be a placeholder (0x3e8000 for all entries). The actual partition layout is defined by the manifest and U-Boot environment.

## XZ Compressed Filesystem (offset 0x7D0194)

The bulk of the firmware image is an XZ-compressed EXT2 filesystem containing the root filesystem.

### Extraction

```bash
# Using binwalk (recommended - handles incomplete XZ streams)
binwalk -e PRIME4-5.0.0-Update.img
# Extracts to: extractions/PRIME4-5.0.0-Update.img/7D0194/decompressed.bin

# Manual extraction with --single-stream flag
dd if=PRIME4-5.0.0-Update.img bs=1 skip=$((0x7D0194)) | xz -d --single-stream -c > rootfs.ext2

# Mount read-only (requires root)
sudo mount -o loop,ro rootfs.ext2 /mnt

# Or use debugfs for read-only access without mounting
debugfs -R "ls /" rootfs.ext2
```

**Note:** The XZ stream in the firmware image is **incomplete** - it lacks the required Stream Footer (10+ bytes including Footer Magic Bytes `59 5A`). According to the XZ format specification v1.0.4, the footer is **always present** and **MUST be verified**. The Denon firmware uses a lenient parser that omits the footer to save space and speed up decompression. Standard `xz -d` will report "Compressed data is corrupt" - use the advanced `--single-stream` flag (shown with `xz --long-help`) or binwalk instead.

### Filesystem Contents

The decompressed filesystem (515 MB) contains:

```
/boot/
  ├── boot.scr.uimg          # U-Boot script
  ├── zImage                 # Linux kernel (5.6 MB)
  └── rk3288-az01-jc11.dtb   # Device tree blob (53 KB)

/etc/
  ├── az01-release            # Release info
  ├── default/az0x-bootargs   # Kernel command line
  └── fw_env.config           # U-Boot environment config

/usr/
  ├── Engine/                 # Main application (44 MB)
  │   ├── Engine              # Qt application binary
  │   ├── Firmware/           # Controller firmware files
  │   └── Scripts/            # Startup scripts
  ├── SoundSwitch/            # Audio switching daemon
  ├── bin/                    # System binaries
  │   ├── sshd                # SSH daemon
  │   └── ...
  ├── lib/                    # Libraries
  │   ├── libmali.so.14.0     # Mali GPU driver
  │   └── ...
  └── lib/systemd/system/     # Systemd services
      ├── engine.service
      ├── soundswitch.service
      ├── sshd.service
      └── ...
```

## Boot Process

```mermaid
sequenceDiagram
    participant Power as Power On
    participant Uboot as U-Boot
    participant Kernel as Linux Kernel
    participant Systemd as systemd
    participant Engine as Engine App
    participant Sound as SoundSwitch
    
    Power->>Uboot: Bootloader runs
    Uboot->>Uboot: Load boot.scr.uimg
    Uboot->>Kernel: Load zImage + DTB
    Uboot->>Kernel: bootz kernel_addr fdt_addr
    Kernel->>Kernel: Initialize hardware
    Kernel->>Systemd: Start init process
    Systemd->>Systemd: Mount /data partition
    Systemd->>Systemd: Setup overlayfs
    Systemd->>Sound: Start soundswitch.service
    Systemd->>Engine: Start engine.service
    Engine->>Engine: Launch Qt application
```

### 1. U-Boot Bootloader

The device uses U-Boot as the primary bootloader, stored in the `bootloader` partition (not in the update image).

**Boot Script** (`/boot/boot.scr.uimg`, 535 bytes):

```bash
load ${devtype} ${devnum}:${distro_bootpart} ${kernel_addr_r} ${prefix}zImage || exit
load ${devtype} ${devnum}:${distro_bootpart} ${fdt_addr_r} ${prefix}${fdtfile} || exit
if test "${board_name}" = "az01b"
then
	if load ${devtype} ${devnum}:${distro_bootpart} ${loadaddr} ${prefix}rk3288-az01b.dtbo
	then
		fdt addr ${fdt_addr_r}
		fdt resize
		fdt apply ${loadaddr}
setenv bootargs "${bootargs} fsck.repair=yes"
bootz ${kernel_addr_r} - ${fdt_addr_r}
```

The boot script:
1. Loads `zImage` (kernel) from boot partition
2. Loads `${fdtfile}` (DTB) from boot partition
3. If board is "az01b", loads and applies `rk3288-az01b.dtbo` overlay
4. Adds `fsck.repair=yes` to bootargs
5. Boots kernel with `bootz` command

### 2. Linux Kernel

- **Version:** 6.6.119-az01-2025-12-17-rt67 (real-time patch)
- **Architecture:** ARM (32-bit)
- **SoC:** Rockchip RK3288
- **File:** `/boot/zImage` (symlink to `zImage-6.6.119-az01-2025-12-17-rt67`, 5.9 MB)

**Boot Partition Contents:**

| File | Size | Description |
|------|------|-------------|
| `zImage` | symlink | Kernel image (points to zImage-6.6.119-az01-2025-12-17-rt67) |
| `zImage-6.6.119-az01-2025-12-17-rt67` | 5,898,280 bytes | Actual kernel image |
| `rk3288-az01-jc11.dtb` | 53,401 bytes | DTB for Denon PRIME 4 |
| `rk3288-az01-jc11-c.dtb` | 53,477 bytes | DTB for Denon PRIME 4 (variant C) |
| `rk3288-az01-jc16.dtb` | 53,935 bytes | DTB for Denon PRIME 2 |
| `rk3288-az01-jc16-c.dtb` | 53,859 bytes | DTB for Denon PRIME 2 (variant C) |
| `rk3288-az05-nh08.dtb` | 48,236 bytes | DTB for Nakamichi DD-100 |
| `boot.scr.uimg` | 535 bytes | U-Boot script |

**Kernel Command Line** (set in U-Boot environment):
```
console=ttyS2,115200 earlycon=uart8250,mmio32,0xff140000
root=PARTUUID=8f868bbe-d889-f84f-a64d-d077e73b4f09
rootfstype=ext4 rootwait
swiotlb=512
fw_cfg0=0xd0000000,0x20
fw_cfg1=0xd0008000,0x04
fw_cfg2=0xd0008004,0x01
fw_cfg3=0xd0008008,0x00
fw_cfg4=0xd000800c,0x00
fw_cfg5=0xd0008010,0x01
consoleblank=0
loglevel=7
systemd.log_level=info
systemd.log_target=console
systemd.show_status=yes
usbcore.autosuspend=-1
dw_mmc.hs400_freq=200
dw_mmc.max_sectors=2048
```

### 3. Device Tree Blob

- **File:** `/boot/rk3288-az01-jc11.dtb` (53 KB)
- **SoC:** Rockchip RK3288
- **Board:** AZ01 (Denon PRIME 4)

The DTB defines hardware configuration including:
- CPU cores (Cortex-A17 quad-core)
- Memory layout
- Peripheral configuration (USB, Ethernet, Audio, Display)
- GPIO mappings
- Power management

**Multiple DTB Variants:**

| DTB File | Device |
|----------|--------|
| `rk3288-az01-jc11.dtb` | Denon PRIME 4 |
| `rk3288-az01-jc11-c.dtb` | Denon PRIME 4 (variant C) |
| `rk3288-az01-jc16.dtb` | Denon PRIME 2 |
| `rk3288-az01-jc16-c.dtb` | Denon PRIME 2 (variant C) |
| `rk3288-az05-nh08.dtb` | Nakamichi DD-100 |
| `rk3288-az01b.dtbo` | AZ01B overlay (loaded conditionally) |

**DTB Overlay:** The `rk3288-az01b.dtbo` overlay is loaded only when `board_name` is "az01b", allowing hardware variant support without separate firmware images.

### 4. Root Filesystem

The EXT2 filesystem is mounted as root and contains:
- Systemd services
- Qt-based Engine application
- SSH daemon
- Audio subsystem (ALSA, PulseAudio)
- Network configuration
- User applications

## Update Mechanism

### Firmware Update Process

1. **Updater Application** (`/usr/bin/FirmwareUpdater`, 1.4 MB)
   - Receives update image via USB or network
   - Validates image signature
   - Writes partitions

2. **Signature Verification**
   - Tools: `az01-signed-fs`, `az01-bootloader-sig`
   - Algorithm: SHA1
   - Verifies partition integrity before writing
   - Zero hashes (`0000...`) indicate unused partitions

3. **Partition Writing**
   - Each partition is written independently
   - SHA1 hash verified after writing
   - Boot partition contains kernel + DTB
   - System partition contains root filesystem

### Update Image Structure

The update image uses the same container format as the factory firmware:
- Custom header with metadata (version, product codes, descriptions)
- Partition table with SHA1 hashes for each partition
- XZ-compressed filesystem data (515 MB decompressed to 174 MB)

### Update Flow

```
1. User initiates update (USB stick or network)
2. FirmwareUpdater validates image header and signatures
3. Image is decompressed and verified
4. Partitions are written in order: boot, system, etc.
5. Each partition's SHA1 is verified after writing
6. System reboots into new firmware
```

### Update Image Format

The update image uses the same container format as the factory firmware:
- Custom header with metadata
- Partition table with SHA1 hashes
- XZ-compressed filesystem data

## Security

### Signature Verification

The firmware uses SHA1 hashing for integrity verification:
- Each partition has a SHA1 hash in the partition table
- Hashes are verified before and after writing
- Zero hashes (`0000...`) indicate unused partitions

### U-Boot Environment

U-Boot environment is stored at offset 0 on the disk:

**Config File** (`/etc/fw_env.config`):
```
/dev/sda 0 0x2000 0x2000
```

- **Device:** `/dev/sda` (first SATA/USB disk)
- **Offset:** 0 (start of disk)
- **Env Size:** 0x2000 (8 KB)
- **Sector Size:** 0x2000 (8 KB)
- **PARTUUID:** `8f868bbe-d889-f84f-a64d-d077e73b4f09` (root partition)

**Key Environment Variables:**

| Variable | Description |
|----------|-------------|
| `bootargs` | Kernel command line |
| `bootcmd` | Boot command |
| `board_name` | Board identifier (e.g., "az01", "az01b") |
| `devtype` | Device type (usb, sata) |
| `devnum` | Device number |
| `distro_bootpart` | Boot partition number |
| `fdt_addr_r` | FDT load address |
| `fdtfile` | DTB filename |
| `kernel_addr_r` | Kernel load address |
| `loadaddr` | Generic load address |
| `prefix` | Boot directory prefix |

### SSH Access

SSH is enabled by default:

- **Service:** `sshd.service`
- **Binary:** `/usr/bin/sshd` (907 KB)
- **Login Script:** `/usr/bin/az01-ssh-login` (enforces constraints via ForceCommand)
- **Configuration:** `/etc/default/ssh`

The `az01-ssh-login` script uses `fw_printenv` to read U-Boot environment and applies constraints via a ForceCommand embedded in an SSH certificate.

### Partition Layout on Device

The device uses the following partition layout (from manifest):

| Partition | Size | Purpose | Mount Point |
|-----------|------|---------|-------------|
| `bootloader` | - | U-Boot (not in update image) | - |
| `boot` | 2 MB | Kernel + DTB | `/boot` |
| `splash` | 4 MB | Boot splash screen | - |
| `system` | 512 MB | Root filesystem | `/` |
| `cache` | 32 MB | System cache | `/var/cache` |
| `recovery` | 64 MB | Recovery mode | - |
| `misc` | 1 MB | Miscellaneous data | - |
| `firmware` | 256 MB | Firmware storage | - |
| `data` | 768 MB | User data | `/media/az01-internal` |
| `persist` | 32 MB | Persistent data | - |

**Data Partition:**
- **PARTUUID:** `931ad49d-ad59-0849-833a-9bf00af5b60e`
- **Mount Point:** `/media/az01-internal`
- **Purpose:** User storage, recordings, settings
- **Setup:** Formatted by `az01-data-mkfs.service` on first boot

## Build System

The firmware is built using OpenEmbedded/Yocto:

**Release Version:** `20a9f889` (from `/etc/az01-release`)  
**Build Tag:** `jenkins-Planck-Embedded_Yocto_Branch-472`  
**Build Date:** May 7, 2026 (from snapshot ID `SNAPSHOT-20260507060852`)  
**Git Commit:** `12d16a34d428`  
**Repository:** `dj/planck`  
**S3 Bucket:** `prod-inmusicbrands-cdn`

### Build Artifacts

- **Kernel:** Custom Linux 6.6.119-az01-2025-12-17-rt67 with Rockchip and inmusic patches
- **Userland:** Yocto-based with Qt5, systemd, OpenWRT packages
- **GPU Drivers:** Custom Mali T76x drivers (libmali-r1p0.so.14.0)
- **Audio:** Custom ALSA codecs for TAS5805M and ETA5805 DSP

### Release Information

Stored in `/etc/az01-release`:

```
AZ01_VERSION=20a9f889
BUILD_TAG=jenkins-Planck-Embedded_Yocto_Branch-472
```

## Reverse Engineering Notes

### Key Files for Analysis

1. **Bootloader:** `/boot/boot.scr.uimg` (U-Boot script, 535 bytes)
2. **Kernel:** `/boot/zImage-6.6.119-az01-2025-12-17-rt67` (Linux 6.6.119-rt67, 5.9 MB)
3. **DTB:** `/boot/rk3288-az01-jc11.dtb` (Device tree, 53 KB)
4. **Application:** `/usr/Engine/Engine` (Qt binary, 44 MB)
5. **Updater:** `/usr/bin/FirmwareUpdater` (1.4 MB)
6. **Services:** `/usr/lib/systemd/system/*.service`
7. **Release Info:** `/etc/az01-release` (version: 20a9f889)

### Filesystem Structure

```
/
├── boot/
│   ├── boot.scr.uimg          # U-Boot script
│   ├── zImage                  # Kernel symlink
│   ├── zImage-6.6.119-az01-2025-12-17-rt67  # Kernel image
│   ├── rk3288-az01-jc11.dtb    # Device tree
│   ├── rk3288-az01-jc11-c.dtb  # Device tree (variant C)
│   ├── rk3288-az01-jc16.dtb    # Device tree (PRIME 2)
│   ├── rk3288-az01-jc16-c.dtb  # Device tree (PRIME 2, variant C)
│   └── rk3288-az05-nh08.dtb    # Device tree (Nakamichi)
├── etc/
│   ├── az01-release            # Release version
│   ├── fw_env.config           # U-Boot environment config
│   └── default/
│       ├── mountall
│       ├── ssh
│       └── volatiles
├── usr/
│   ├── Engine/                 # Main application (44 MB)
│   │   ├── Engine              # Qt application binary
│   │   ├── Firmware/           # Controller firmware files
│   │   │   ├── JC11 Controller/
│   │   │   ├── JC11 Display/
│   │   │   ├── JC16 Controller/
│   │   │   └── ...
│   │   └── Scripts/
│   │       ├── engine          # Startup script
│   │       ├── runengine       # Run script
│   │       └── engine.service  # Systemd service
│   ├── SoundSwitch/            # Audio switching daemon
│   ├── bin/
│   │   ├── sshd                # SSH daemon
│   │   ├── FirmwareUpdater     # Update tool
│   │   ├── az01-signed-fs      # Signature verification
│   │   └── ...
│   ├── lib/
│   │   ├── libmali.so.14.0     # Mali GPU driver
│   │   ├── libQt5*.so          # Qt5 libraries
│   │   └── ...
│   └── lib/systemd/system/
│       ├── engine.service
│       ├── soundswitch.service
│       ├── sshd.service
│       ├── az01-data-mkfs.service
│       ├── az01-libmali-setup.service
│       └── ...
└── media/
    └── az01-internal/          # Data partition mount point
```

### Systemd Services

Key systemd services enabled at boot:

| Service | Description |
|---------|-------------|
| `engine.service` | Main Qt application |
| `soundswitch.service` | Audio switching daemon |
| `sshd.service` | SSH server |
| `az01-data-mkfs.service` | Format data partition |
| `az01-libmali-setup.service` | GPU driver setup |
| `az01-setup-hostname.service` | Set device hostname |
| `az01-machine-id.service` | Fix machine-id after mount |
| `touch-fw-update.service` | Touchscreen firmware update |
| `xmos-update.service` | XMOS audio firmware update |
| `az01-usbsata-fixer.service` | USB-SATA bridge config |
| `usb-gadget.target` | USB gadget mode |

### Kernel Modules

Custom kernel modules for audio and hardware:

- `snd-soc-rockchip-inmusic-jp07.ko` - Audio codec for JP07
- `snd-soc-rockchip-inmusic-nh08.ko` - Audio codec for NH08
- `snd-soc-tas5805m-inmusic.ko` - TAS5805M amplifier
- `snd-soc-eta5805.ko` - ETA5805 DSP codec
- `ilitek` touch driver modules

### Useful Commands

```bash
# Extract firmware image
dd if=PRIME4-5.0.0-Update.img bs=1 skip=$((0x7D0194)) of=firmware.xz

# Decompress
unxz firmware.xz

# Explore filesystem (read-only)
debugfs -R "ls /" firmware.ext2

# Mount (requires root)
sudo mount -o loop,ro firmware.ext2 /mnt

# Extract specific files
debugfs -R "cat /boot/zImage" firmware.ext2 > zImage

# Disassemble DTB
dtc -I dtb -O dts rk3288-az01-jc11.dtb > rk3288-az01-jc11.dts

# Analyze binaries
arm-linux-gnueabihf-objdump -d /usr/Engine/Engine > Engine.asm
arm-linux-gnueabihf-strings /usr/Engine/Engine | grep -i "version\|license\|copyright"
```

## References

- [Firmware Image Structure](Firmware-image-structure) - This document (AZ01 format)
- [Firmware Formats](Firmware-formats) - Comparison of AZ01, AZ0x, and SC6000 formats
- [Device List](Device-List) - All supported devices and their product codes
- [JC11 Firmware Files](jc11-firmware-files.md) - Detailed file listing and dependencies
- [Buildroot Customizations](../../buildroot-customizations/) - Build system patches
- [Device Tree Sources](../../dts/) - Device tree source files
- [Mali GPU Drivers](../../libmali-rockchip/) - Custom GPU drivers
- [Firmware Analysis](../../firmware-analysis/) - Extracted firmware files
- [Unpacked Images](../../unpacked-img/) - Previous firmware versions

## Related Documents

- `docs/reveng/jc11-firmware-files.md` - Comprehensive file listing with dependencies
- `docs/reveng/computer-mode/10-smexclient-connection-analysis.md` - Network protocol analysis
- `firmware-analysis/firmware/` - Extracted EXT2 filesystem
- `firmware-analysis/firmware.xz` - XZ-compressed filesystem data
- `firmware-analysis/rk3288-az01-jc11.dtb` - Disassembled device tree
