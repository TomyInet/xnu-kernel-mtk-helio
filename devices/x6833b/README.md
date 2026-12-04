# x6833b: Infinix Note 30 4G (X6833B)

| | |
| --- | --- |
| SoC | MediaTek MT6789 / Helio G99; see [soc/mt6789.toml](../../soc/mt6789.toml) |
| Panel | Novatek NT36672E, FHD+ at 60 Hz (dimensions/mode not independently verified) |
| Storage | UFS at `0x11270000`; requires a new driver. No system partition selected. |
| Status | Files-only draft; no port step or driver has been verified working. |

## What works

Nothing has been demonstrated on this device. These files do not claim that the loader, kernel,
display, storage, or any other subsystem works.

## Required work and unknowns

- **Storage:** the phone uses UFS, not eMMC/MSDC0. The Hot 20 `emmc-msdc` path is not applicable.
  A UFS driver is required; none was written.
- **Touch:** Goodix is reported, but its bus, interrupt, and pins are unknown.
- **Memory:** the base tree's memory node is a 1 GiB placeholder; the phone has 8 GB. The real RAM
  map and size available to the loader are unknown.
- **Logging/display:** ramoops zones and the LK framebuffer address are unknown.
- **Boot:** Android A/B slot details and boot ROM download-mode availability are unknown.
- The MT6789 peripheral mapping window, remaining register addresses, and big-cluster PLL/voltage
  table are also unknown. See TODOs in [board.toml](board.toml) and [soc/mt6789.toml](../../soc/mt6789.toml).

## Source and verification limits

The hardware facts in the SoC file are transcribed from the user's supplied summary of the base
DTB in `x6833b-vendor_boot.dtb`. That DTB was not present in the checkout, so this draft could not
be parsed or compared by `tools/boards.py new --dtb`; LK-added live-tree values are not available.
Stock boot-header, load-address, page-size, and cmdline facts are from the user's supplied
BoardConfig summary.

No phone was touched, rooted, or flashed. No driver or boot has been tested. The Hot 20 package is
reference material only: no phone-specific Hot 20 address, feature, memory map, or working status is
copied into this package.

## Next collection steps

1. Make the exact DTB used for this draft available at the repository root, then rerun
   `tools/boards.py new` in a clean destination or compare it with `tools/devicetree.py`.
2. Obtain the live tree with LK's additions and read-only Android data for `/proc/iomem`, CPU order,
   product name, ramoops, and the framebuffer before filling the board's TODOs.
3. Before any future boot experiment, establish the logging and independent recovery prerequisites
   in [docs/porting.md](../../docs/porting.md). This draft does not authorize or perform rooting,
   flashing, or other phone operations.
