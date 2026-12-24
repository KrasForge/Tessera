---
type: reference
title: "Building blocks"
description: "The tested modules that are not wired into an image: transport, arpeggiator, looper, control map, OLED model, banks, OSC, sample-rate conversion, USB audio."
tags: ["modules", "transport", "midi", "osc", "sample-rate"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-0d50b113b04dc5b58ceedc80
    resource: repo://arch/arm64/sched.c
  - id: openwiki-source-4def2b8b06d8b02411b15613
    resource: repo://arch/arm64/transport.h
  - id: openwiki-source-359d9808db4e78faa788332c
    resource: repo://tests/arm64/transport_test.c
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Building blocks

These modules in `arch/arm64/` are portable C with tests on your computer. The workstation does not use them yet.
The `.c` files use whole numbers only, because the kernel is compiled without floating point. `morph.h` uses floats.

| Module | Purpose | Test: `make test-arm-...` |
| --- | --- | --- |
| `transport.c` | tempo, bar, beat and tick without drift; MIDI clock in and out | `transport` |
| `tempo_sync.c` | note values as samples or ms; tap tempo | `tempo-sync` |
| `arp.c` | arpeggiator: up, down, up-down, random | `arp` |
| `looper.c` | record and overdub, aligned to the bar, in fixed memory | `looper` |
| `morph.h` | move between parameter scenes | `morph` |
| `mixer.c`, `limiter.c` | mixing and output limiter | `mixer`, `limiter` |
| `ctlmap.c` | footswitch, encoder, pedal and MIDI controllers to parameters, with learning | `ctlmap` |
| `oled_ui.c` | the text of a 21 × 8 screen: home, patches, parameters, spectrum, tuner | `oled-ui` |
| `bank.c` | MIDI Bank Select and Program Change to patch files | `bank` |
| `osc.c` | Open Sound Control messages from an editor on a computer | `osc` |
| `profiler.c` | CPU load of each plugin | `profiler` |
| `src.c`, `src_fir.c` | sample-rate conversion: linear, or better and slower with a filter | `src`, `src-fir` |
| `multiio.c` | more than two device channels, with routing | `multiio` |
| `usbaudio.c` | read USB audio formats, and share samples over USB frames | `usbaudio` |

`denorm.h` is different: the scheduler uses it. Very small numbers can make floating point slow, so every task starts
with flush-to-zero switched on.

## Example: transport

A beat has 96 ticks in 4/4. The position is computed with a carried remainder, so one second at 120 BPM is exactly two
beats, however the blocks are cut. MIDI clock has 24 pulses per quarter note, which is every fourth tick.

## Adding one to the workstation

Connect it on the right side: anything that waits, reads files or parses input belongs on the control core. The audio path
takes only fixed, short work. Parameters go through the plugin's queue (`param_queue.c`), as `set-param` does.
