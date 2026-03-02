Using file `SYSTEMONE-4.5.0-Update.img` (SHA512: `e96c8bfec1a28bd1b5286f89748e2c2fd93dfb76da76019e9f5f46de2c310d0b9a9ca432c9c77c544bfbda91738437a8663acbc1b6f64a8eb6aa6768c8292d75`).

`binwalk`:

```
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------
DECIMAL                            HEXADECIMAL                        DESCRIPTION
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------
664                                0x298                              Device tree blob (DTB), version: 17, CPU ID: 0, total size: 2568 bytes
1498208                            0x16DC60                           SHA256 hash constants, little endian
1563900                            0x17DCFC                           Device tree blob (DTB), version: 17, CPU ID: 0, total size: 146040 bytes
1709944                            0x1A1778                           XZ compressed data, total size: 12756084 bytes
14466032                           0xDCBBF0                           XZ compressed data, total size: 12758164 bytes
27224200                           0x19F6888                          XZ compressed data, total size: 442753448 bytes
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------
```

```
dd if=SYSTEMONE-4.5.0-Update.img skip=1 bs=664 of=SYSTEMONE-4.5.0-Update_1.img
```

`dumpimage -l SYSTEMONE-4.5.0-Update_1.img`:

```
FIT description: bootupd for rmz2
Created:         Wed Apr  6 01:00:00 2011
 Image 0 (idbloader)
  Description:  idbloader
  Created:      Wed Apr  6 01:00:00 2011
  Type:         Rockchip SD Boot Image
  Compression:  uncompressed
  Data Size:    202752 Bytes = 198.00 KiB = 0.19 MiB
  Hash algo:    sha256
  Hash value:   b40a792357739d3e3d6cd0a0055d25ee0dcfc757c6a0ab638bd6397d5f988aa3
 Image 1 (u-boot)
  Description:  u-boot
  Created:      Wed Apr  6 01:00:00 2011
  Type:         Kernel Image
  Compression:  uncompressed
  Data Size:    1503956 Bytes = 1468.71 KiB = 1.43 MiB
  Architecture: ARM
  OS:           Unknown OS
  Load Address: unavailable
  Entry Point:  unavailable
  Hash algo:    sha256
  Hash value:   1637b14427cd08b40b9ae8c53d85ae813523b4cd44d9b0449e3b08ea9607eae6
 Default Configuration: 'config'
 Configuration 0 (config)
  Description:  image
  Kernel:       unavailable
  Sign algo:    sha256,rsa2048:rane-1
  Sign value:   0ecbd7fb43cddeb4708b6894cfee0b651f3d43d6df0927eb9f3c898b5973c1c32fbe68fd41505d0bff353b0889aa40e64f16251f36ee0602d39852cb7ed32a14aeaf7351bc8bcd439f7f2f153dd997a32addf7e03227032884d09036106ea11edb648d6ec858b1f1c88cb44313ec12ef7cd70d64bdb49d2583bd3f1bbcbe99ce1656ac62816b118d89b14ccd926bd7dc07454ae973b5d0250f692c334d6e0e40af9c6e2965cbee55c208a028e7aad75cbca0e942b29afc395653e6bb2281dc0bde7e1fa6af254ec01d4ad19f9dcb14370aff8b3570b43d561afaf668fe0baca01fa28096d445db61744966e47526971c5368f92876648e903980382c01c6a43f
  Timestamp:    Wed Apr  6 01:00:00 2011
```

