---
type: guide
title: "Write your first plugin"
description: "Install a compiler, build and check the example plugin, run it in QEMU, hear it on a desktop, and start your own."
tags: ["plugin", "sdk", "tutorial"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-d2566b7a583f6ff275ce044e
    resource: repo://.github/workflows/arm-build.yml
  - id: openwiki-source-8eb520f1ce3b9f109c5b3be6
    resource: repo://arch/arm64/plugin_mgr.h
  - id: openwiki-source-8989c409e3604aaaee42098a
    resource: repo://scripts/build-example-plugin.sh
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Write your first plugin

A plugin needs only the `sdk/` folder and an AArch64 compiler, not the kernel source.

## Build the example

```sh
sudo apt-get install -y gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu qemu-system-arm
CROSS_COMPILE=aarch64-linux-gnu- sh scripts/build-example-plugin.sh
```

The script builds `sdk/examples/sine_plugin/sine_plugin.elf` and checks three things: it is an AArch64 file, it exports
the five plugin functions, and it imports nothing. CI runs the same script. Its default compiler prefix is
`aarch64-none-elf-`, the bare-metal toolchain from Arm.

## Run it in QEMU

```sh
make test-arm-sdk-qemu CROSS_COMPILE=aarch64-linux-gnu-
```

This starts Tessera, loads the file at EL0, and checks its audio and a parameter change. It ends with `SDK: PASS`.

## Hear it on a desktop

```sh
make offline-host          # with the low-pass filter; offline-host-synth and offline-host-sampler also exist
build/arm/offline_host in.wav out.wav automation.csv
```

The offline host compiles a plugin's C code for your computer and calls the same functions as the kernel, block by
block. `python3 scripts/render_demos.py` renders demo clips and pictures with it, into `build/demos/`.

## Write your own

1. Copy `sdk/Makefile.template` next to your source.
2. Include `tessera.h` and write the five functions. `sine_plugin.c` has comments from start to end.
3. Run `make`, then load the file: `load /sd/MINE.ELF` in the [shell](shell.md).

`sdk/libtessera.a` has filters, oscillators, voices, reverb, FFT and more, without a C library or memory allocation.
`sdk/rust/tessera-plugin` is a `no_std` wrapper for Rust. The rules for the audio function are in the
[plugin ABI](plugin-abi.md#rules-for-the-audio-function).

## When a load fails

The kernel's loader returns one of these. The shell shows them all as `plugin load/callback rejected`.

| Code | Cause | Fix |
| --- | --- | --- |
| `PM_ENOENT` -1 | no such file, or it could not be read | check the path: `/sd/` or `/rd/` |
| `PM_EBADELF` -3 | not a 64-bit AArch64 ELF, or no `plugin_init` | check the compiler prefix |
| `PM_EABI` -5 | another major version, or a newer minor version than the host | build with this repository's header |
| `PM_EIMPORT` -6 | the file needs an outside symbol, often `memcpy` or `sinf` | use `libtessera.a`; find it with `readelf -sW FILE \| grep UND` |
| `PM_EQUOTA` -7 | more memory pages than the host allows | shrink static arrays |
| `PM_ETIMEOUT` -9 | a start-up call took too long | do less in `plugin_init` |
