---
type: guide
title: "Tessera quickstart"
description: "What Tessera is, how to boot the workstation in QEMU, what is and is not proven, and where to read on."
tags: ["quickstart", "qemu", "audio", "aarch64"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-d44f9bd459b50d4e7598ccb8
    resource: repo://arch/arm64/audio_session.h
  - id: openwiki-source-012f2c78e3b1446dfc35803f
    resource: repo://Makefile
  - id: openwiki-source-44f1984ba6451e4f0e1b41e5
    resource: repo://tests/arm64/virt/session_main.c
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Tessera quickstart

Tessera is a bare-metal audio runtime for 64-bit Arm. Each plugin is a separate program with its own address space,
at the unprivileged level EL0. A plugin has a **contract**: period, CPU budget, deadline and importance. The kernel
refuses a graph that does not fit in the audio frame, and a timer stops a plugin that uses more than it declared.

## Run it

```sh
sudo apt-get install -y gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu qemu-system-arm
make run-arm-workstation CROSS_COMPILE=aarch64-linux-gnu- \
     SESSION_DEFS="-DSESSION_FRAMES=240 -DSESSION_RATE=12000"
```

Without `SESSION_DEFS` a frame is 64 samples at 48 kHz (1.33 ms), which an emulator on a busy computer often misses.
With it, a frame is 20 ms. At the prompt:

```text
load /sd/SYNTH.ELF
wire 1 dac
start
wait 100
inspect
quit
```

`inspect` shows the last block of samples. There is no sound: QEMU has no I2S device. To hear a plugin, use the
[desktop host](getting-started.md#hear-it-on-a-desktop).

## Four cores, three jobs

| Core | Work in the workstation |
| --- | --- |
| CPU0 | keeps the audio rhythm; never waits for a plugin |
| CPU1, CPU2 | run the plugins |
| CPU3 | shell, files, loading and admission |

## What is proven

Everything runs under QEMU `virt` with real page tables, exceptions and EL0 code, or as host tests with the address and
undefined-behaviour sanitizers. **Nothing has run on a Raspberry Pi yet.** No time in this repository is a hardware
measurement; see [latency](latency.md).

The parts are at different stages. The workstation has contracts, isolation, the shell and saved sessions. Safe bypass,
hot reload and the crash recorder have their own QEMU tests, but are not in the workstation. The looper, transport,
OLED screen and others are [tested building blocks](building-blocks.md). The Raspberry Pi image only boots and tests
itself.

## Where to go

| I want to | Page |
| --- | --- |
| build my first plugin | [Getting started](getting-started.md) |
| know the exact plugin interface | [Plugin ABI](plugin-abi.md) |
| look up a shell command | [Shell](shell.md) |
| understand admission and the policies | [Temporal contracts](temporal-contracts.md) |
| know which core runs what, and how a graph is swapped | [Graph scheduling](graph-scheduling.md) |
| know what happens when a plugin fails | [Reliability](reliability.md) |
| build the kernel, or find a test | [Build and test](build-arm.md) |
| wire a DAC, MIDI or CV | [Hardware](hardware.md) |

Code: the kernel is in `arch/arm64/` and `drivers/`, plugins in `plugins/`, the plugin kit in `sdk/`, tests in
`tests/arm64/` (QEMU images in `virt/`). The repository's `MILESTONES.md` holds the plan and `CHANGELOG.md` the
interface history.
