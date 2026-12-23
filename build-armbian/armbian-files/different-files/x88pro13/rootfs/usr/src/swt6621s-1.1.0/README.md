# swt6621s

DKMS source and Debian packaging for the Seekwave SWT6621S (vs6621s) SDIO
WiFi/BT driver stack, as used on the KickPi K2B V2 (Allwinner H618). It can
also be used on other boards, such as the KickPi K3B.

## Contents

| Path | Description |
|---|---|
| `src/` | Driver source, adapted for out-of-tree builds |
| `dkms.conf` | DKMS configuration (three modules) |
| `packaging/build-debs.sh` | Builds the `swt6621s-dkms` package |
| `packaging/RELEASE-NOTES.md` | Release notes, `@VERSION@` is replaced by the tag |
| `contrib/boot-load-order/` | Delayed-load fix for boards where loading at boot wedges the chip |
| `.github/workflows/release.yml` | Builds and publishes the package for a tag |

The three modules built by DKMS are:

- `skw_sdio_lite` - SDIO HAL backend
- `swt6621s_wifi` - cfg80211 WiFi driver
- `skwbt` - Bluetooth HCI driver

Symbols that the in-tree (upstream) build takes from its Kconfig are provided
for the out-of-tree build by `src/swt6621s-config.h`, which is force-included
by the per-directory Makefiles. Keep it in sync with the reference kernel
config when changing the build.

## GPIO configuration

The descriptor-based GPIO interface replaces the old `gpio_host_wake`,
`gpio_chip_wake` and `gpio_chip_en` DT properties with `host-wake-gpios`,
`chip-wake-gpios` and `chip-en-gpios`. Update board DTS files that use the old
names; the GPIO polarity is taken from each `*-gpios` specifier. The old
`chip_enable=<GPIO number>` module parameter is no longer supported. Describe
that signal with `chip-en-gpios` in the device tree instead. Boards without
these GPIO connections need no new properties.

KickPi K3B and K2B V2 do not use these GPIO properties and require no GPIO
configuration changes.

## Firmware

The firmware is not part of this repository. It is in armbian-firmware
(https://github.com/armbian/firmware), under `seekwave/`, which installs into
`/lib/firmware/seekwave/`: generic files plus board-specific ones
(`<name>.<root-compatible>.<extension>`).

## Firmware lookup

With the default (empty) `firmware_dir`, the driver looks in the firmware root
first, then in `seekwave/`, so armbian-firmware (`/lib/firmware/seekwave/`) and
files placed directly under `/lib/firmware/` both work without configuration.
Board-specific files win over generic ones:

1. `<name>.<root-compatible>.<extension>` in the root, then in `seekwave/`
2. `<name>` in the root, then in `seekwave/`

Each of `skw_sdio_lite`, `swt6621s_wifi` and `skwbt` also accepts its own
`firmware_dir` module parameter; a non-empty value restricts both lookups to
that one subdirectory.

## Module loading

`skw_sdio_lite` carries the SDIO IDs (`1ffe:6621`, `3607:6160`) and the
`seekwave,sv6160lite` compatible as module aliases, so udev loads it when the
card enumerates. Once the chip has booted, it creates the `sv6621s_wireless1`
and `btseekwave` platform devices, which load `swt6621s_wifi` and `skwbt` by
alias. No `modules-load.d` entries or softdeps are needed (see the boot-time
note below for boards where early loading fails).

## Building the packages

```
./packaging/build-debs.sh
```

This produces `swt6621s-dkms_<version>_all.deb`. The version is read from
`dkms.conf`.

## Releasing

Bump `PACKAGE_VERSION` in `dkms.conf`, commit, then push a matching tag:

```
git tag 1.0.3
git push origin main 1.0.3
```

`.github/workflows/release.yml` builds the package on the runner, refuses a
tag that does not match `dkms.conf`, and publishes it as a release asset.

## Building the modules manually

```
make -C /lib/modules/$(uname -r)/build M=$PWD/src modules
```

Then load them with the firmware installed (see "Firmware" above):

```
modprobe skw_sdio_lite
modprobe swt6621s_wifi
modprobe skwbt
```

## Boot-time load order

Do not load these modules from `modules-load.d` by default. On the KickPi K2B V2
with mainline 6.18 kernels the module loader runs about one second after boot,
while the SDIO controller is still settling. The first CMD53 block write of the
firmware download then fails with `-EBUSY`, the chip stays wedged
(`sv6160lite probe failed with error -16`) and the boot can stall.

Load the stack ~20 s after boot instead, with udev alias autoload suppressed
(the blacklist in `contrib/boot-load-order/`):

```
sudo contrib/boot-load-order/install.sh
```

See [`contrib/boot-load-order/README.md`](contrib/boot-load-order/README.md)
for the log signatures and the measured timings.

## Provenance

The driver source was extracted from the vendor kernel tree shipped for the
KickPi K2B V2.

The driver is licensed under the GPL-2.0 (see the SPDX headers in the source
files).
