# Redmi Note 10 Pro (sweet) — Xiaomi stock 4.14.180 + SukiSU Nova

This branch is based on Xiaomi's original `sweet-r-oss` source. The kernel Makefile is verified as Linux **4.14.180** in CI.

## SukiSU integration

- Repository: `SukiSU-Nova/SukiSU-Nova`
- Integration line: `builtin`
- Pinned source commit: `4bec532dd447e2852aa8932afa768255350c103a`
- SukiSU is built into the kernel using its legacy source-hook design, rather than its newer ARM64 syscall-table hook path.
- CI stages SukiSU under `drivers/kernelsu`, wires Kconfig/Makefile, and applies version-matched hooks to Xiaomi's `fs/exec.c`, `fs/open.c`, `fs/stat.c`, and `fs/read_write.c`.
- The source hooks are checked against exact 4.14.180 anchors; CI stops before compilation if an expected anchor is missing.
- The 4.14 tree does not contain `linux/static_call.h`; the builtin SukiSU common header includes it unconditionally, although that API is not used by this integration line. CI removes only that unsupported include and checks the expected header path.

The original Xiaomi defconfig remains unchanged. CI merges `ci/sweet-ksu.config` into `sweet_user_defconfig`.

## Feature choices

- `CONFIG_KSU=y` and `CONFIG_KSU_FEATURE_ADBROOT=y`.
- SUSFS is explicitly disabled because this branch does not apply the separate SUSFS kernel patches or headers.
- KPM is explicitly disabled. No 4.14 `set_memory` backport is included.
- Debug mode is disabled.
- The existing stock kallsyms settings are retained and asserted in CI.

## Build artifact and validation

GitHub Actions uses the AArch64 GCC cross-toolchain, verifies strong stack-protector support, installs UAPI headers for SukiSU preinit, and builds `Image.gz-dtb` plus DTBs.

A successful CI build produces a kernel image artifact; it does **not** produce a flashable `boot.img`, and it does not modify a device. Compilation success alone does not prove runtime compatibility. Treat the image as untested until it is independently reviewed and validated against the exact device and firmware.
