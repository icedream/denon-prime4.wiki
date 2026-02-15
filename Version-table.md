This document provides a mapping of the engine OS releases to the versions of software included in the image. It is an incomplete list but will grow as all firmware versions are unpacked and analyzed.

Cells left empty have not been analyzed yet.

- Buildroot version: discovered via Denon Prime 4 image, via `VERSION` field in `/etc/os-release`
- Kernel version: extracted via https://github.com/marin-m/vmlinux-to-elf from `/boot/zImage`

| engine OS version | Buildroot version string | Kernel version string | Planck version | Planck tag | SoundSwitch ref |
|---|---|---|---|---|---|
| 2.0.1 | | | | | |
| 2.0.2 | | | | | |
| 2.1.0 | | | | | |
| 2.1.1 | | | | | |
| 2.1.2 | | | | | |
| 2.2.0 | | | | | |
| 2.2.1 | `2021.02.9-83-g1f864943a0` | `5.10.109-inmusic-2022-03-30-rt64 (jenkins@cecaff53fbb5) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2021.02.9-83-g1f864943a0) 10.3.0, GNU ld (GNU Binutils) 2.35.2) #1 SMP PREEMPT_RT Wed May 18 00:35:15 UTC 2022` | `` | `` | `0b20b3f96a` |
| 2.2.2 | | | | | |
| 2.3.0 | | | | | |
| 2.3.1 | | | | | |
| 2.3.2 | `2021.02.9-204-g1da559a23d` | `5.10.120-inmusic-2022-06-06-rt67 (jenkins@b73837e76761) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2021.02.9-204-g1da559a23d) 10.3.0, GNU ld (GNU Binutils) 2.35.2) #1 SMP PREEMPT_RT Wed Sep 14 04:26:57 UTC 2022` | `` | `` | `d8ce462007` |
| 2.3.3 | | | | | |
| 2.4.0 | `2022.02-rc1-1197-g5ea8014829` | `5.15.71-inmusic-2022-09-28-rt50 (jenkins@628007ceabbb) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2022.02-rc1-1197-g5ea8014829) 10.4.0, GNU ld (GNU Binutils) 2.36.1) #1 SMP PREEMPT_RT Fri Nov 25 19:46:02 UTC 2022` | `` | `` | `2fe76f04ad` |
| 3.0.0 | `2022.02.7-7-g934a5c01a3` | `5.15.82-inmusic-2022-12-08-rt54 (jenkins@52276f33ff98) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2022.02.7-7-g934a5c01a3) 10.4.0, GNU ld (GNU Binutils) 2.36.1) #1 SMP PREEMPT_RT Fri Feb 24 17:32:27 UTC 2023` | `` | `` | `8629799207` |
| 3.0.1 | | | | | |
| 3.1.0 | `2022.02.11-6-g7da9ea3140` | `5.15.110-inmusic-2023-05-05-rt62 (jenkins@200421e88318) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2022.02.11-6-g7da9ea3140) 10.4.0, GNU ld (GNU Binutils) 2.36.1) #1 SMP PREEMPT_RT Mon May 29 07:21:48 UTC 2023` |  |  | `a40bbddc71` |
| 3.1.1 | `2022.02.11-6-g7da9ea3140` | `5.15.110-inmusic-2023-05-05-p1-rt62 (jenkins@f9bb7e54302d) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2022.02.11-6-g7da9ea3140) 10.4.0, GNU ld (GNU Binutils) 2.36.1) #1 SMP PREEMPT_RT Fri Jun 30 19:11:13 UTC 2023` |  |  | `a40bbddc71` |
| 3.2.0 | `2022.02.12-6-gf52eddeb39` | `5.15.115-inmusic-2023-06-05-rt64 (jenkins@8e8b7f1c66f1) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2022.02.12-6-gf52eddeb39) 10.4.0, GNU ld (GNU Binutils) 2.36.1) #1 SMP PREEMPT_RT Thu Aug 3 12:45:31 UTC 2023` |  |  | `a40bbddc71` |
| 3.3.0 | `2023.02.3-4-g189b0a5875` | `6.1.49-inmusic-2023-08-29-p3-rt13 (jenkins@c3686c67e726) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2023.02.3-4-g189b0a5875) 12.3.0, GNU ld (GNU Binutils) 2.38) # SMP PREEMPT_RT ` |  |  | `f3408726fb` |
| 3.4.0 | `2023.02.3-4-g189b0a5875` | `6.1.49-inmusic-2023-08-29-p3-rt13 (jenkins@cb4ede082a26) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2023.02.3-4-g189b0a5875) 12.3.0, GNU ld (GNU Binutils) 2.38) # SMP PREEMPT_RT ` |  |  | `f3408726fb` |
| 4.0.0 | `2023.02.9-5-gc80b63ff32` | `6.1.78-inmusic-2024-02-16-p2-rt24 (jenkins@c7ee9fd8143d) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2023.02.9-5-gc80b63ff32) 12.3.0, GNU ld (GNU Binutils) 2.38) # SMP PREEMPT_RT ` |  |  | `450ef2c1ab` |
| 4.0.1 | `2023.02.9-5-gc80b63ff32` | `6.1.78-inmusic-2024-02-16-p2-rt24 (jenkins@9fc8c0225d83) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2023.02.9-5-gc80b63ff32) 12.3.0, GNU ld (GNU Binutils) 2.38) # SMP PREEMPT_RT ` |  |  | `450ef2c1ab` |
| 4.1.0 | `2023.02.11-5-gfbf213aa23` | `6.1.92-inmusic-2024-05-28-rt32 (jenkins@8ed0075f533b) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2023.02.11-5-gfbf213aa23) 12.3.0, GNU ld (GNU Binutils) 2.38) # SMP PREEMPT_RT` | | | `b1f9c0c43c` |
| 4.2.0 | | | | | |
| 4.3.0 | | | | | |
| 4.3.1 | `2023.02.11-5-g140647e9b3` | `6.1.111-inmusic-2024-09-19-rt41 (jenkins@d81443f9ee91) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2023.02.11-5-g140647e9b3) 12.3.0, GNU ld (GNU Binutils) 2.38) # SMP PREEMPT_RT` | | | |
| 4.3.2 | `2023.02.11-5-g140647e9b3` | `6.1.111-inmusic-2024-09-19-rt41 (jenkins@d81443f9ee91) (arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2023.02.11-5-g140647e9b3) 12.3.0, GNU ld (GNU Binutils) 2.38) # SMP PREEMPT_RT` | | | |
| 4.3.3 | | | | | |
| 4.3.4 | | | | | |
