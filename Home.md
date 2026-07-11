## Documentation

- [Firmware Image Structure](Firmware-image-structure) - Detailed analysis of the AZ01 container format, header structure, partition table, and XZ compressed filesystem
- [Firmware Formats](Firmware-formats) - Overview of three different firmware container formats (AZ01, AZ0x, SC6000) across all Engine OS 5.x devices
- [Device List](device-list) - Complete list of supported devices with product codes and formats
- [SSH Persistence Guide](SSH-persistence-guide) - How to maintain SSH access across firmware upgrades using overlayfs and systemd drop-ins
- [Yocto Build Guide](Yocto-build-guide) - How to set up OpenEmbedded/Yocto to build software for the PRIME 4

## Technical Details

### Hardware Platform
- **SoC:** Rockchip RK3288 (Cortex-A17 quad-core @ 1.8 GHz)
- **RAM:** 2 GB DDR3
- **Storage:** 16 GB eMMC + microSD slot
- **Audio:** ESS ES9218Q DAC (24-bit/192 kHz)
- **Connectivity:** WiFi, Bluetooth, USB, Ethernet

### Software Stack
- **Bootloader:** U-Boot (2024.01-dirty)
- **Kernel:** Linux 6.6.119-az01-2025-12-17-rt67 (real-time)
- **Build System:** OpenEmbedded/Yocto (jenkins-Planck-Embedded_Yocto_Branch-472)
- **RootFS:** EXT2 filesystem (515 MB)
- **Application:** Qt-based Engine application (44 MB)

### Firmware Update Mechanism
- **Container Format:** Custom AZ01/AZ0x container with partition table
- **Compression:** XZ (lzma2) for rootfs partition
- **Signing:** SHA1 (AZ01) or SHA256+RSA2048 (AZ0x) signatures
- **Update Method:** USB mass storage or network update

## Related Projects

- [ext4extract](https://github.com/icedream/ext4extract) - Tool for extracting EXT2/EXT3/EXT4 filesystems from firmware images
- [vmlinux-to-elf](https://github.com/icedream/vmlinux-to-elf) - Convert Linux kernel images to ELF format for debugging
