---
title: Firmware Image Format Comparison
description: Analysis of three different firmware container formats across Denon/Numark/Akai devices
---

# Firmware Image Format Comparison

This document compares the three different firmware container formats found across Engine OS 5.x devices.

## Summary

| Format | Header Size | XZ Offset | Image Size | Devices |
|--------|-------------|-----------|------------|---------|
| **AZ01** | 160 bytes (0xA0) | 0x7D0194 | ~174 MB | PRIME 4, PRIME GO, PRIME 2, SC5000, SC5000M, Mixstream Pro |
| **AZ0x** | Variable | Variable | ~444-474 MB | PRIME 4 Plus, Mixstream Pro Go, Mixstream Pro Plus |
| **SC6000** | 136 bytes (0x88) | 0x7D017C | ~174 MB | SC6000 Prime, SC6000M Prime |

## AZ01 Format

**Devices using this format:**
- Denon DJ PRIME 4 (JC11)
- Denon DJ PRIME GO (JP11)
- Denon DJ PRIME 2 (JC16)
- Denon DJ SC5000 PRIME (JP07)
- Denon DJ SC5000M PRIME (JP08)
- Numark Mixstream Pro (NH08)

### Header Structure (160 bytes)

| Offset | Size | Field | Value | Description |
|--------|------|-------|-------|-------------|
| 0x00 | 4 | Magic | `AZ01` | Format identifier |
| 0x04 | 4 | Version | `1` | Header version |
| 0x08 | 4 | Header Size | `0xA0` (160) | Size of header in bytes |
| 0x0C | 4 | Description Length | `0x17` (23) | Length of description string |
| 0x10 | 23 | Description | `SNAPSHOT-20260507060852` | Build snapshot identifier |
| 0x27 | 1 | Padding | `0x00` | Alignment padding |
| 0x28 | 4 | Product Code Count | `3` | Number of supported product codes |
| 0x2C-0x64 | 60 | Product Codes | `inmusic,jc11`, `inmusic,jc16`, `inmusic,nh08` | Supported devices |
| 0x68 | 4 | Count | `3` | Second count field |
| 0x6C-0x77 | 12 | Three 32-bit values | `0x15e4d008`, `0x15e4d00b`, `0x21` | Unknown (possibly version/build info) |
| 0x78 | 4 | Description 2 Length | `0x21` (33) | Length of second description |
| 0x7C | 33 | Description 2 | `Planck AZ01 Console upgrade Image` | Human-readable description |
| 0xA0 | 5 | Partition Table Marker | `PARTP` | Start of partition table |

### Partition Table

The partition table begins at offset 0xA0 and contains entries for each partition in the firmware:

- **Entry Size:** 80 bytes per partition
- **Entry Structure:**
  - 5 bytes: Partition name (null-terminated)
  - 2 bytes: Padding
  - 4 bytes: Algorithm ID
  - 4 bytes: Algorithm name (null-terminated)
  - 4 bytes: Flags
  - 4 bytes: Signature algorithm ID
  - 4 bytes: Signature algorithm name (null-terminated)
  - 4 bytes: Signature length
  - N bytes: SHA1 signature (20 bytes for SHA1)

**Partitions in AZ01 format:**
- `boot` - Bootloader partition
- `splash` - Boot splash screen
- `updatesplash` - Update splash screen
- `kernel` - Linux kernel image
- `rootfs` - Root filesystem (XZ compressed)
- `data` - Data partition (not included in update image)

### Image Layout

```
+------------------+  0x00000000  Header (160 bytes)
|     Header       |  0x000000A0  Partition Table
+------------------+  0x00001080  Padding
|      ...         |
|      ...         |
+------------------+  0x007D0194  XZ Compressed Data (~174 MB)
|   XZ Compressed  |
|      Data        |
+------------------+  0xADC52E0  End of Image
```

**XZ Compressed Data:**
- Starts at offset 0x7D0194
- XZ magic: `fd 37 7a 58 5a 00`
- Decompressed size: ~515 MB (EXT2 filesystem)
- Compression: XZ (lzma2)

## AZ0x Format

**Devices using this format:**
- Denon DJ PRIME 4 Plus (JC11S)
- Numark Mixstream Pro Go (NH08S)
- Numark Mixstream Pro Plus (NH10)

### Header Structure (Variable)

The AZ0x format has a variable-length header with a more complex structure:

| Offset | Size | Field | Value | Description |
|--------|------|-------|-------|-------------|
| 0x00 | 4 | Magic | `AZ0x` | Format identifier (note: 'x' not '01') |
| 0x04 | 4 | Version | `1` | Header version |
| 0x08 | 4 | Header Size | `0x00` | Variable length (not fixed) |
| 0x34 | 4 | Description Length | `0x38` (56) | Length of description string |
| 0x38 | 56 | Description | `SNAPSHOT-20260507062221` | Build snapshot identifier |
| 0x70 | 4 | Description 2 Length | Variable | Length of second description |
| 0x74 | Variable | Description 2 | `EngineOS upgrade image` | Human-readable description |
| ... | Variable | Product Codes | `JC11S`, `JP11S`, `JP20`, `JP21` | Supported devices (null-separated) |
| ... | Variable | Partition Names | `splash`, `updatesplash`, `kernel`, `rootfs`, `denon-1` | Partition names (null-separated) |
| ... | Variable | Partition Table | PARTP entries with SHA256 signatures | Full partition metadata |

### Key Differences from AZ01

1. **Magic byte:** `AZ0x` instead of `AZ01` (the 'x' indicates a different format version)
2. **Header size:** Variable (not fixed at 160 bytes)
3. **Partition table:** Contains more detailed metadata including:
   - SHA256 signatures (instead of SHA1)
   - Generation numbers
   - UUIDs for each partition
   - Partition sizes and offsets
   - Signing algorithm details (`inmusic,az01-secure`)
4. **Image size:** Much larger (444-474 MB vs 174 MB) due to:
   - More detailed partition metadata
   - Larger signatures (SHA256 vs SHA1)
   - Additional bootloader components (SPL, U-Boot)
5. **XZ offset:** Variable (not fixed at 0x7D0194)

### Partition Table Structure

The AZ0x partition table is more comprehensive:

**Partitions:**
- `spl1` - First stage bootloader (544K start, 480K size)
- `spl2` - Second stage bootloader (1056K start, 480K size)
- `info1` - Information partition (512K size)
- `info2` - Information partition (512K size)
- `uboot1` - U-Boot bootloader (4M size)
- `uboot2` - U-Boot bootloader backup (4M size)
- `splash` - Boot splash screen (4M size)
- `updatesplash` - Update splash screen (4M size)
- `kernel` - Linux kernel (16M size)
- `rootfs` - Root filesystem (1024M size)
- `data` - Data partition (remaining space)

**Partition Metadata:**
Each partition entry includes:
- UUID (GUID)
- Partition type UUID
- Size
- SHA256 signature with RSA2048 encryption
- Signing key identifier (`denon-1` or `numark-1`)

### Image Layout

```
+------------------+  0x00000000  Variable Header
|   Variable       |
|    Header        |
|  (PARTP entries) |
+------------------+  Variable  Partition Table
|      ...         |
|      ...         |
+------------------+  0x08FE2D0  XZ Compressed Data (~444 MB)
|   XZ Compressed  |
|      Data        |
+------------------+  End of Image
```

**XZ Compressed Data:**
- Starts at variable offset (0x08FE2D0 for Mixstream Pro Go, 0x11FD508 for PRIME 4 Plus)
- XZ magic: `fd 37 7a 58 5a 00`
- Decompressed size: ~1.5-2 GB (larger filesystem)
- Compression: XZ (lzma2)

## SC6000 Format

**Devices using this format:**
- Denon DJ SC6000 PRIME (JP13)
- Denon DJ SC6000M PRIME (JP14)

### Header Structure (136 bytes)

| Offset | Size | Field | Value | Description |
|--------|------|-------|-------|-------------|
| 0x00 | 4 | Magic | `AZ01` | Same magic as AZ01 format |
| 0x04 | 4 | Version | `1` | Header version |
| 0x08 | 4 | Header Size | `0x88` (136) | Size of header in bytes (smaller than AZ01) |
| 0x0C | 4 | Description Length | `0x17` (23) | Length of description string |
| 0x10 | 23 | Description | `SNAPSHOT-20260507060852` | Build snapshot identifier |
| ... | Variable | Remaining header fields | - | Shorter than AZ01 format |

### Key Differences from AZ01

1. **Header size:** 136 bytes (0x88) instead of 160 bytes (0xA0)
2. **XZ offset:** 0x7D017C instead of 0x7D0194 (24 bytes earlier)
3. **Missing fields:** Some fields present in AZ01 header are absent or shorter
4. **Image size:** Slightly larger (~174 MB vs ~174 MB) due to different partition layout

### Image Layout

```
+------------------+  0x00000000  Header (136 bytes)
|     Header       |  0x00000088  Padding/Extensions
+------------------+  0x00000090  Additional Data
|      ...         |
|      ...         |
+------------------+  0x007D017C  XZ Compressed Data (~174 MB)
|   XZ Compressed  |
|      Data        |
+------------------+  End of Image
```

**XZ Compressed Data:**
- Starts at offset 0x7D017C
- XZ magic: `fd 37 7a 58 5a 00`
- Decompressed size: ~515 MB (similar to AZ01)
- Compression: XZ (lzma2)

## Format Detection Algorithm

To determine which format a firmware image uses:

```python
def detect_firmware_format(image_path: Path) -> str:
    with open(image_path, 'rb') as f:
        header = f.read(256)
    
    magic = header[0:4].decode('ascii', errors='replace')
    header_size = struct.unpack('<I', header[8:12])[0]
    
    if magic == 'AZ0x':
        return 'AZ0x'
    elif header_size == 0x88:  # 136 bytes
        return 'SC6000'
    else:
        return 'AZ01'
```

## Security and Signature Verification

### AZ01 Format (SHA1)
- **Signature Algorithm:** SHA1
- **Key Identifier:** Not explicitly documented
- **Verification:** Partition hashes verified before writing
- **Custom Firmware:** Theoretically possible if SHA1 key is obtained or bypassed

### AZ0x Format (SHA256 + RSA2048)
- **Signature Algorithm:** SHA256 with RSA2048 encryption
- **Key Identifier:** `denon-1` (Denon devices), `numark-1` (Numark devices)
- **Verification:** Cryptographic signature verification before decompression
- **Custom Firmware:** **Effectively impossible** without:
  - InMusic's private signing key
  - A vulnerability to bypass verification
  - A bootloader exploit to flash directly

### Secure Boot Chain

```
Power On → U-Boot → SPL → U-Boot (dual A/B) → Kernel → RootFS
                ↓           ↓              ↓
           Verify     Verify        Verify
           SPL sig    U-Boot sig    RootFS sig
```

The AZ0x format implements a **multi-stage secure boot**:
1. **SPL** (Second Program Loader) is verified by ROM bootloader
2. **U-Boot** (dual A/B) is verified by SPL
3. **Kernel** is verified by U-Boot
4. **RootFS** is verified by FirmwareUpdater before writing

## Implications for Custom Firmware

### AZ01 Format
- **Modified header:** Variable size due to string fields and PARTP entries
- **XZ extraction:** Search for XZ magic bytes (variable offset)
- **Repack:** Update partition table with new SHA1 hashes
- **Feasibility:** Challenging but possible with key access or exploit

### AZ0x Format
- **Modified header:** Variable size due to string fields and PARTP entries
- **XZ extraction:** Search for XZ magic bytes (variable offset)
- **Repack:** Requires SHA256+RSA2048 signatures (impossible without private key)
- **Feasibility:** **Not feasible** through normal update mechanism

### SC6000 Format
- **Modified header:** Variable size due to string fields and PARTP entries
- **XZ extraction:** Search for XZ magic bytes (variable offset)
- **Repack:** Similar to AZ01 but with 136-byte header
- **Feasibility:** Similar to AZ01

## References

- [Firmware Image Structure](./firmware-image-structure.md) - Detailed analysis of AZ01 format
- [Partition Table](./partition-table.md) - Partition layout and UUIDs
- [Boot Process](./boot-process.md) - U-Boot and kernel initialization

## Appendix: Device-to-Format Mapping

| Device | Product Code | Format | Image File |
|--------|--------------|--------|------------|
| Denon DJ PRIME 4 | JC11 | AZ01 | PRIME4-5.0.0-Update.img |
| Denon DJ PRIME 4 Plus | JC11S | AZ0x | PRIME4PLUS-5.0.0-Update.img |
| Denon DJ PRIME GO | JP11 | AZ01 | PRIMEGO-5.0.0-Update.img |
| Denon DJ PRIME 2 | JC16 | AZ01 | PRIME2-5.0.0-Update.img |
| Denon DJ SC6000 PRIME | JP13 | SC6000 | SC6000-5.0.0-Update.img |
| Denon DJ SC6000M PRIME | JP14 | SC6000 | SC6000M-5.0.0-Update.img |
| Denon DJ SC5000 PRIME | JP07 | AZ01 | SC5000-5.0.0-Update.img |
| Denon DJ SC5000M PRIME | JP08 | AZ01 | SC5000M-5.0.0-Update.img |
| Numark Mixstream Pro | NH08 | AZ01 | MIXSTREAMPRO-5.0.0-Update.img |
| Numark Mixstream Pro Go | NH08S | AZ0x | MIXSTREAMPROGO-5.0.0-Update.img |
| Numark Mixstream Pro Plus | NH10 | AZ0x | MIXSTREAMPROPLUS-5.0.0-Update.img |
