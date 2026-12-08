# Airtel AirFiber AAP4221ZY: OpenWrt PR #26294 builds

Automatic builds of OpenWrt `main` with [openwrt/openwrt PR #26294](https://github.com/openwrt/openwrt/pull/26294) (`mediatek: aap4221zy: merge ubi and ubi2`) applied, for people who want to try the PR before it is merged.

**Unofficial test builds. Not merged upstream. Flash at your own risk.**

## Download

Go to the [Releases](../../releases) page. The newest build is marked **Latest**.

Each release contains:

| File | Use |
|------|-----|
| `...initramfs-kernel.bin` | Boot over TFTP for the first migration |
| `...squashfs-sysupgrade.bin` | Flash with sysupgrade |
| `...squashfs-factory.ubi` | **Do not use.** Not meant for flashing, see below |
| `sha256sums` | Verify your download |
| `config.buildinfo` | Exact package config of the build |

## Build schedule

Builds run twice a day, at **00:00 IST** and **12:00 IST** (18:30 and 06:30 UTC), until the PR is merged. A new release is made only if OpenWrt `main` or the PR changed since the last one. You can also start one by hand from the **Actions** tab (Run workflow).

If the PR stops merging cleanly into `main`, the build fails until the PR author rebases it.

## What the PR changes

The old flash layout has two 128 MiB banks (`ubi`, `ubi2`) and a large `zyubi`. The PR merges them:

| | before | after |
|---|---|---|
| ubi | 128 MiB | 454 MiB |
| ubi2 | 128 MiB | removed |
| zyubi | ~218 MiB | 20 MiB (only `poeconf` kept) |

Overlay grows from about 89 MiB to about 390 MiB. The PR also adds U-Boot env support (`fw_printenv` / `fw_setenv`) and a WAN LED netdev trigger.

## Important: first install needs a migration

These images use **compat version 2.0**. A device on the current layout (compat 1.0) **cannot** sysupgrade directly, `sysupgrade -T` refuses the image.

1. Enter the U-Boot shell (send `ATGU` twice at the `ZHAL>` prompt).
2. Load the initramfs image over TFTP:
   ```
   setenv ipaddr 192.168.1.1
   setenv serverip 192.168.1.2
   tftpboot 0x46000000 openwrt-mediatek-filogic-airtel_aap4221zy-initramfs-kernel.bin
   bootm 0x46000000
   ```
3. Once OpenWrt boots, copy the sysupgrade image to the router and run `sysupgrade -n <image>`.

The full and authoritative steps are in the PR description, check there if anything differs. After the device is on the new layout, normal sysupgrade works.

This changes the partition table (`mtdparts` in U-Boot env). 

### About `factory.ubi`

**Do not use this file.** The PR only defines the `sysupgrade.bin` image for this device. The workflow adds a `factory.ubi` on top (`IMAGE/factory.ubi := append-ubi`) only for the maintainer's own testing. It is not part of the PR and has not been tested on hardware, and flashing it can leave the device unbootable.

Use the initramfs + `sysupgrade -n` route above, or plain sysupgrade once you are on the new layout.


### Need another package?

Please **raise a pull request** that adds it to `EXTRA_PACKAGES` in [`.github/workflows/build.yml`](.github/workflows/build.yml),do not add packages that need hardware this device does not have (for example USB).
