---
type: reference
title: "Latency and timing evidence"
description: "What is measured and how, the results from QEMU, the two-block round trip, and what a hardware measurement still needs."
tags: ["latency", "jitter", "measurement", "evidence"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-eb8fcc24cfdba85df0147246
    resource: repo://arch/arm64/latency.h
  - id: openwiki-source-c46a53a06f3cff1379c2abbe
    resource: repo://scripts/run_qemu_timing.py
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Latency and timing evidence

**There are no hardware numbers yet.** QEMU shows that the mechanism works: no block is lost, and a hanging plugin is
stopped. It cannot show how fast or how regular a Cortex-A72 is.

## Callback rhythm

`latency.c` reads the timer at the start of each audio callback and keeps the last 1000 intervals. A different core prints
the result, because writing to the serial port takes longer than a block:

```text
audio_latency: min=Xus max=Yus mean=Zus stddev=Wus overruns=N
audio_wakeup:  max=Pus mean=Qus
```

`make test-arm-latency-qemu` runs 3000 callbacks and requires that none is late or lost. In an earlier wall-clock run the
mean was 1000 µs, as intended, while single intervals reached 6.8 ms. That spread comes from the computer that runs QEMU.

## Round trip

The way from input to output is two blocks: one in the capture buffer and one in the output buffer. With the test's
256 samples at 48 kHz that is 10.67 ms. `make test-arm-roundtrip-qemu` checks the count of blocks. On a board, the
delays of the converters are added.

This is the simple graph on one core. The [older planner](graph-scheduling.md#the-older-planner) adds a block for each
connection between cores; the workstation does not.

## Reading a timing test

| Mode | Shows | Does not show |
| --- | --- | --- |
| `deterministic` | the logic is right, and the same each time | speed: every instruction costs 8 ns |
| `wallclock` | cores really run side by side | a clean result on a busy computer |

## Still to be measured

Issue [#108](https://github.com/KrasForge/Tessera/issues/108): a CM4, idle and with load on CPU1 to CPU3. The target is
less than 500 µs of jitter and no overrun. Start the callback from the I2S interrupt, and compare the numbers with a logic
analyser on a GPIO pin.

The same run must give real values for the overhead in [contracts](temporal-contracts.md#limits-of-the-guarantee). Until
then, an admitted graph is not a promise on hardware.
