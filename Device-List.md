# Supported Devices

This page lists all devices supported by Engine OS 5.0.0 firmware updates.

## Device Table

| Device | Product Code | Format | In-Image Code | USB PID | Image Size | Image File |
|--------|--------------|--------|---------------|---------|------------|------------|
| Denon DJ PRIME 4 | JC11 | AZ01 | `inmusic,jc11` / `inmusic,jc16` / `inmusic,nh08` | `0xD008` | ~174 MB | PRIME4-5.0.0-Update.img |
| Denon DJ PRIME 4 Plus | JC11S | AZ0x | `JC11S`, `JP11S`, `JP20`, `JP21` | — | ~452 MB | PRIME4PLUS-5.0.0-Update.img |
| Denon DJ PRIME GO | JP11 | AZ01 | `inmusic,jp07` / `inmusic,jp08` / `inmusic,jp11` | `0xD006` | ~174 MB | PRIMEGO-5.0.0-Update.img |
| Denon DJ PRIME 2 | JC16 | AZ01 | `inmusic,jc11` / `inmusic,jc16` / `inmusic,nh08` | `0xD00B` | ~174 MB | PRIME2-5.0.0-Update.img |
| Denon DJ SC6000 PRIME | JP13 | SC6000 | `inmusic,jp13` / `inmusic,jp14` | `0xD00D` | ~174 MB | SC6000-5.0.0-Update.img |
| Denon DJ SC6000M PRIME | JP14 | SC6000 | `inmusic,jp13` / `inmusic,jp14` | `0xD00E` | ~174 MB | SC6000M-5.0.0-Update.img |
| Denon DJ SC5000 PRIME | JP07 | AZ01 | `inmusic,jp07` / `inmusic,jp08` / `inmusic,jp11` | `0xD00A` | ~174 MB | SC5000-5.0.0-Update.img |
| Denon DJ SC5000M PRIME | JP08 | AZ01 | `inmusic,jp07` / `inmusic,jp08` / `inmusic,jp11` | `0xD00C` | ~174 MB | SC5000M-5.0.0-Update.img |
| Numark Mixstream Pro | NH08 | AZ01 | `inmusic,jc11` / `inmusic,jc16` / `inmusic,nh08` | `0x203F` | ~174 MB | MIXSTREAMPRO-5.0.0-Update.img |
| Numark Mixstream Pro Go | NH08S | AZ0x | `NH08S`, `NH10` | — | ~443 MB | MIXSTREAMPROGO-5.0.0-Update.img |
| Numark Mixstream Pro Plus | NH10 | AZ0x | `NH08S`, `NH10` | — | ~443 MB | MIXSTREAMPROPLUS-5.0.0-Update.img |
| RANE SYSTEM ONE | RMZ2 | AZ0x | `RMZ2` | — | ~449 MB | SYSTEMONE-5.0.0-Update.img |

## Format Distribution

- **AZ01:** 6 devices (PRIME 4, PRIME GO, PRIME 2, SC5000, SC5000M, Mixstream Pro)
- **AZ0x:** 4 devices (PRIME 4 Plus, Mixstream Pro Go, Mixstream Pro Plus, RANE SYSTEM ONE)
- **SC6000:** 2 devices (SC6000 PRIME, SC6000M PRIME)

## USB Vendor/Product IDs

All AZ01/SC6000 firmware images contain three 32-bit "Extra Values" in the header, each encoding a USB Vendor ID (VID) and Product ID (PID) as `VID << 16 | PID`. All three share the same VID (`0x15E4` = Numark Industries), confirming these are the devices' USB identifiers when connected to a host computer.

| Device Group | USB PIDs |
|--------------|----------|
| PRIME 4 / PRIME 2 / Mixstream Pro | `0xD008`, `0xD00B`, `0x203F` |
| PRIME GO / SC5000 / SC5000M | `0xD006`, `0xD00A`, `0xD00C` |
| SC6000 / SC6000M | `0xD00D`, `0xD00E` |

The AZ0x-format images (PRIME 4 Plus, Mixstream Pro Go/Plus, SYSTEM ONE) do not contain these extra values in their headers.

**Note:** The exact mapping of each PID to its specific device model has not been fully verified, but the grouping above reflects the three distinct sets observed across all AZ01/SC6000 firmware images. The Mixstream Pro PID (`0x203F`) has been confirmed via external USB ID databases.

## Hardware Platform

All devices share the same hardware platform:

- **SoC:** Rockchip RK3288 (Cortex-A17 quad-core @ 1.8 GHz)
- **RAM:** 2 GB DDR3
- **Storage:** 16 GB eMMC + microSD slot
- **Audio:** ESS ES9218Q DAC (24-bit/192 kHz)
- **Connectivity:** WiFi, Bluetooth, USB, Ethernet

## Software Stack

- **Bootloader:** U-Boot 2024.01-dirty
- **Kernel:** Linux 6.6.119-az01-2025-12-17-rt67 (real-time)
- **Build System:** OpenEmbedded/Yocto
- **RootFS:** EXT2 filesystem (515 MB)
- **Application:** Qt-based Engine application (44 MB)

## Firmware Update Mechanism

- **Container Format:** Custom AZ01/AZ0x container with partition table
- **Compression:** XZ (lzma2) for rootfs partition
- **Signing:** SHA1 (AZ01) or SHA256+RSA2048 (AZ0x) signatures
- **Update Method:** USB mass storage or network update

## Related Documentation

- [Firmware Image Structure](Firmware-image-structure) - Detailed analysis of AZ01 format
- [Firmware Formats](Firmware-formats) - Comparison of all three formats
- [SSH Persistence Guide](SSH-persistence-guide) - Maintaining SSH across upgrades
