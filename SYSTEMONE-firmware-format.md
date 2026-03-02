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

dts:

```
/dts-v1/;

/ {
        timestamp = <0x4d9b9ef0>;
        description = "bootupd for rmz2";
        compatible = "inmusic,rmz2", "inmusic,az04";
        inmusic,product-code = "RMZ2";

        images {

                idbloader {
                        data-size = <0x31800>;
                        data-offset = <0x00>;
                        description = "idbloader";
                        type = "rksd";
                        arch = "arm";
                        compression = "none";

                        hash-1 {
                                algo = "sha256";
                        };
                };

                u-boot {
                        data-size = <0x16f2d4>;
                        data-offset = <0x31800>;
                        description = "u-boot";
                        type = "kernel";
                        arch = "arm";
                        compression = "none";

                        hash-1 {
                                algo = "sha256";
                        };
                };
        };

        configurations {
                default = "config";

                config {
                        description = "image";
                        spl = "idbloader";
                        u-boot = "u-boot";
                        inmusic,generation-number = <0x01>;
                        inmusic,partitions = "uuid_disk=8298f2af-84f6-59ad-aee0-08df4262ed89;name=spl1,start=544K,size=480K,type=baafa14b-964b-53b5-8ffe-0223e56924a6,uuid=23c69e0b-a8cf-5706-b569-cf6a7f8b75ca;name=spl2,start=1056K,size=480K,type=baafa14b-964b-53b5-8ffe-0223e56924a6,uuid=6206f186-032f-505d-8b8e-28d414e1d88b;name=env1,size=512K,type=u-boot-env,uuid=60849ce3-fa20-5e5a-a67c-402552cfaf44;name=env2,size=512K,type=u-boot-env,uuid=56d8d0dc-3948-5370-8960-8dcdc38e43a5;name=uboot1,size=4M,type=aaa01589-8cd3-5f10-8785-832ffbc41d64,uuid=3ade6d1f-0527-555c-988c-4489a97d4135;name=uboot2,size=4M,type=aaa01589-8cd3-5f10-8785-832ffbc41d64,uuid=71c60ca6-d542-5d84-ad24-3c20dfc41123;name=factory,size=64M,uuid=f2a055c0-1536-5020-a0c9-3944f89ba52b;name=boot,bootable,size=128M,uuid=72a55024-7d84-5f30-9e7e-92366ace0627;name=recovery,bootable,size=128M,uuid=b209cb1d-e99a-552c-8eda-d59515bcbeab;name=rootfs,size=4096MiB,uuid=fb5ae791-1e9d-53f5-a923-9f6ce79dcaf6;name=data,size=-,uuid=d6a62570-4c37-4a42-ae77-8f45bcbfda65;";

                        signature-1 {
                                hashed-strings = <0x00 0xb6>;
                                hashed-nodes = "/", "/configurations/config", "/images/idbloader", "/images/idbloader/hash-1", "/images/u-boot", "/images/u-boot/hash-1";
                                timestamp = <0x4d9b9ef0>;
                                signer-version = "2024.01-dirty";
                                signer-name = "mkimage";
                                algo = "sha256,rsa2048";
                                key-name-hint = "rane-1";
                                sign-images = "spl", "u-boot";
                        };
                };
        };
};
```
