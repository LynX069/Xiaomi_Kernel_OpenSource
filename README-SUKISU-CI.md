# Redmi Note 10 Pro (sweet) — stock 4.14.180 + SukiSU Nova

This branch is based on Xiaomi's original `sweet-r-oss` source branch. The kernel Makefile is pinned to Linux **4.14.180**.

## SukiSU integration

- SukiSU Nova driver: `SukiSU-Nova/SukiSU-Nova`
- Pinned release: `v3.0.0`
- Pinned source commit: `c60f21b9e00e35e898f8d21e0612465b76b9beec`
- Integrated into `drivers/kernelsu`, with Kconfig and Makefile wiring.
- Built-in mode: `CONFIG_KSU=y`
- Required hook support: `CONFIG_KPROBES=y`
- Existing stock `CONFIG_KALLSYMS_ALL=y` is retained and asserted during CI.

The workflow uses the stock `sweet_user_defconfig` plus `ci/sweet-ksu.config`; the original Xiaomi defconfig is not edited.

## KPM setting

KPM is deliberately **disabled** in the first compatibility build. SukiSU Nova's documentation says kernels below 4.19 need a `set_memory.h` backport for KPM. This 4.14.180 baseline does not add that backport. Enabling KPM without it would make the first test less reliable.

## Build and artifact

The CI uses the Ubuntu AArch64 GCC cross-compiler and verifies `-fstack-protector-strong` before compiling. This preserves the stock `CONFIG_CC_STACKPROTECTOR_STRONG=y` setting instead of disabling stack protection to bypass a compiler check.


Open **Actions → Build SukiSU Nova (sweet 4.14.180)** and run the workflow, or push changes to this branch.

The artifact contains the built `Image.gz-dtb`, the resolved kernel config, and build metadata/logs. It is **not a flashable boot.img**; no ramdisk is repacked and no device is modified by CI. Treat the image as an untested build until it has been independently reviewed and validated on the matching device.
