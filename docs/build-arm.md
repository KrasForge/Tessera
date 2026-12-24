---
type: operations
title: "Build and test"
description: "Build the Raspberry Pi image and choose tests: host suites, QEMU gates, strict timing runs, golden audio, and the CI workflows."
tags: ["build", "testing", "ci", "qemu"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-d2566b7a583f6ff275ce044e
    resource: repo://.github/workflows/arm-build.yml
  - id: openwiki-source-c37af44afcc91f342c1e5616
    resource: repo://arch/arm64/main.c
  - id: openwiki-source-012f2c78e3b1446dfc35803f
    resource: repo://Makefile
  - id: openwiki-source-c46a53a06f3cff1379c2abbe
    resource: repo://scripts/run_qemu_timing.py
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Build and test

## The image

```sh
make arm                                       # LLVM; install it with: make arm-install-deps
make arm CROSS_COMPILE=aarch64-linux-gnu-      # or a GNU toolchain
```

The result is `build/arm/kernel8.img` (loaded at `0x80000`) and `kernel8.elf` with symbols. `make clean` removes `build/`.

For a Raspberry Pi 4 or CM4, copy the image and `boot/config.txt` to the boot partition and connect a 3.3 V serial adapter
to GPIO 14 and 15 (115200 8N1). The image prints `Tessera ARM boot OK`, turns on memory protection, tests itself and
blinks the LED. It does **not** run plugins, and nobody has reported a run on a board.

The kernel is compiled with `-mgeneral-regs-only`: C code there cannot use floating point.

## Tests

There are about 150 `test-arm-...` targets. These cover most work:

| Command | Needs | Covers |
| --- | --- | --- |
| `make test-arm-temporal test-arm-sandbox test-sdk` | a C compiler | contracts, sandbox check, SDK |
| `make verify-plugin-abi` | cross compiler | the plugins in the repository follow the ABI |
| `make test-arm-temporal-all` | and QEMU | contracts and policies with real plugins |
| `make test-arm-m11`, `make test-arm-m13` | and QEMU | multicore; shell and saved sessions |
| `make test-arm-session-console` | and QEMU | a full shell session, and a cold start from the saved disk |
| `make test-arm-m12-complete` | and QEMU 7 or newer | the time-safety gate: budgets, contracts, faults, repeats and negative tests; not the shell or multicore session |

Add `CROSS_COMPILE=aarch64-linux-gnu-` where a cross compiler is needed. Do not use `-j` with QEMU targets: they share
files and are sensitive to time.

`make test-arm-golden` compares the sound of the reference plugins with stored references. After a change that is meant to
alter the sound, `make golden-bless` stores new ones.

## Strict timing runs

`scripts/run_qemu_timing.py` runs the budget and latency images. In `deterministic` mode each guest instruction counts as
8 ns, so the load on your computer does not matter. This needs QEMU 7.0 or newer, and older versions are refused.
`QEMU_TIMING_MODE=wallclock` uses real threads and can fail when the computer is busy.

A failed run is never repeated until it passes. Logs are in `build/arm/timing-runs/`. Two tests add a delay on purpose and
must be rejected.

## CI

`arm-build.yml` has the image and the tests of each part, `m11-m13.yml` the workstation, and `m12-timing.yml` the timing
runs. The boot test with QEMU's `raspi4b` machine is skipped when the runner's QEMU is older than 9.0, so it
usually does not run.
