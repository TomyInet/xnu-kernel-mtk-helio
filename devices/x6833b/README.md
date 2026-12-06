# x6833b: Infinix Note 30 4G (X6833B)

| | |
| --- | --- |
| SoC | MediaTek Helio G99 (`soc/mt6789.toml`), 2x Cortex-A76 + 6x Cortex-A55, Mali-G57 MC2 |
| Storage | UFS (host `ufshci@11270000`); the loader and kernel of this tree read eMMC only |
| PMIC | MT6366 (the template's drivers are for the MT6358) |
| Panel | Novatek NT36672E, FHD+, 60 Hz, video mode (name from the base tree's videolfb node; not checked on the phone) |
| Touch | Goodix (bus and pins are not in the base tree) |
| Android | XOS 14 (from the recovery build's name; Android version not checked); boot image header v4, ramdisk and DTB in vendor_boot |
| Status | DRAFT, files only. Nothing has been run on this phone. |

## What works

Nothing. No code of this tree has run on this phone.

## What is missing before a first run

- Root under Android, and the values only a rooted phone gives: `[loader]`, `[ramoops]`, `[display]` (commented out in `board.toml`).
- A UFS storage driver (the tree's `emmc-msdc` reads an eMMC behind MSDC0).
- A boot image packer that handles header v4 with vendor_boot (the first phone's is header v2; not checked in the packer).
- A way back that does not need `boot_a`: boot ROM download mode with mtkclient, not yet tried on this phone.
- Drivers for this phone's own parts: MT6366 keys and fuel gauge, Mali-G57, Goodix touch, its camera and radios.

## Where the values are from

`soc/mt6789.toml` is read from the base device tree of this phone (the DTB inside a vendor_boot image of a recovery build). That file is not in this repository: `make lint` refuses vendor data. Values marked "judgment" in the SoC file were not read from a node of that tree. The boot image facts (header v4, 4096-byte pages, base 0x3fff8000, stock cmdline) come from the phone's LineageOS BoardConfig.mk.
