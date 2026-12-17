# dybd-icast-hd2312-cvb-

CHINA-DTMB USB receiver drivers (Linux 6.18, `dvb-usb` / `dvb-usb-v2`), final
versions as synced from the 1002 box (verified on HiSilicon 6.12, re-built for
6.18 on airoha an7581/an7583 + x86_64).  All three drivers are independent
dongles — do not mix them up:

| driver | chip / dongle | USB VID:PID | bus | kernel module(s) |
|---|---|---|---|---|
| `icast` | iCast / SMIT DTMB+DVBC | `29df:0001` | dvb-usb (v1) | `dvb-usb-icast-fe.ko`, `dvb-usb-icast-smit.ko` |
| `hd2312` | HDIC HD2312 DTMB | `04b4:1004` | dvb-usb-v2 | `dvb-usb-hd2312.ko` |
| `lme2510` | LME2510C DTMB (LGS8GL5 + MAX2165) | `3344:1111/1120/1122/22d0/22d8/e388`, OEM `1b80:e388` | dvb-usb-v2 | `dvb-usb-lme2510-dtmb.ko` |

## Directory layout

```
icast/      icast-fe.c/.h, icast-smit.c, smit.c/.h, Makefile (kbuild), openwrt-Makefile
hd2312/     hd2312.c/.h, Makefile (kbuild), openwrt-Makefile
lme2510/    lme2510-dtmb.c, Makefile (kbuild), openwrt-Makefile,
            firmware/ (3 firmware bins -> /lib/firmware/)
patches/    kernel patches
```

## icast (SMIT iCast DTMB/DVBC)

* `dvb-usb` (v1) driver; frontend in `icast-fe.c`, USB glue in `icast-smit.c`,
  shared SMIT transport in `smit.c`.
* Includes the 1002 QAM-switch auto relock fix (`971-icast-fe-qam-relock.patch`
  / `972-icast-fe-qam-relock-1002.patch`): after the modulator changes QAM or
  constellation, the SMIT firmware does not re-acquire on its own and
  tvheadend does not re-tune (mux config unchanged) — the driver re-issues
  `cmd9 TUNE` after a confirmed unlock.
* `icast-fe.c` md5 `f5c5529fbec55646269f9c754a934fa2`

## hd2312 (HDIC HD2312 DTMB)

* `dvb-usb-v2` single-module driver (`dvb-usb-hd2312.ko`), USB ID `04b4:1004`.
* Replaces the legacy hanwckf `hd2312.ko` + `hd2312-fe.ko` pair from the 1002
  final source.
* `hd2312.c` md5 `cb7d6edb87bf16b1229e698d612ed27f`,
  `hd2312.h` md5 `36a268ea8810404e0b38b6241313ebe1`

## lme2510 (LME2510C DTMB)

* `dvb-usb-v2` driver (`dvb-usb-lme2510-dtmb.ko`), LGS8GL5 + MAX2165.
* Includes the 1002 fixes: stable TS streaming, unlock recovery, and the
  QAM-switch auto relock (`970-lme2510-dtmb-qam-relock.patch`), plus the
  `stream_complete` streaming hook from the 1002 kernel.
* Firmware (install to `/lib/firmware/`):
  * `dvb-usb-lme2510c-dtmb-win-rom.bin` (512 B)
  * `dvb-usb-lme2510c-dtmb-win-fw.bin` (4836 B)
  * `dvb-usb-lme2510c-dtmb-win-fw-pid0xd0.bin` (3143 B)
* `lme2510-dtmb.c` md5 `d09d3a6bf27386da6a6e2a93e4bdfb86`

## Kernel patches (`patches/`)

| file | purpose |
|---|---|
| `972-media-dvb-usb-v2-stream-complete.patch` | **required** for `lme2510` on Linux 6.18: adds the `stream_complete` callback (and `struct usb_data_stream;` forward declaration) to `drivers/media/usb/dvb-usb-v2` — the hook exists in the 1002 6.12 kernel but not in 6.18 mainline. Apply with `patch -p1` in the kernel tree (`target/linux/<target>/patches-6.18/` in OpenWrt). |
| `970-lme2510-dtmb-qam-relock.patch` | 1002 original patch — already merged into `lme2510/lme2510-dtmb.c` |
| `971-icast-fe-qam-relock.patch` | 1002 original patch — already merged into `icast/icast-fe.c` |
| `972-icast-fe-qam-relock-1002.patch` | 1002 port of 971 for its tree layout — already merged into `icast/icast-fe.c` |

## Build (OpenWrt external kernel module)

The `openwrt-Makefile` in each directory is the OpenWrt package wrapper
(`KernelPackage`); the kbuild `Makefile` is used by `M=... modules`.
Out-of-tree build needs kernel headers for `dvb-usb` / `dvb-usb-v2` /
`dvb-core` and:

```
CONFIG_DVB_USB=y            # icast
CONFIG_DVB_USB_V2=y         # hd2312, lme2510
```

## Related

* GPIO2 reset rescue for rtl28xxu + CXD2837ER (different stick family):
  https://github.com/zzm420363793/rtl2832u-cxd2837er
