---
type: reference
title: "Hardware"
description: "Pins and parts for the DAC, ADC, MIDI input, CV and gate on a Raspberry Pi CM4, with voltage warnings."
tags: ["hardware", "i2s", "midi", "cv", "gpio"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-df2cb4647fd3b1e760977453
    resource: repo://arch/arm64/cvgate.h
  - id: openwiki-source-e74faf056a2e8e2265b66ccc
    resource: repo://include/i2s.h
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Hardware

The target is a Raspberry Pi Compute Module 4 or Pi 4 (BCM2711). The drivers are tested with models and in QEMU.
**This wiring has not been tried on a board.** The first bring-up is issue
[#105](https://github.com/KrasForge/Tessera/issues/105).

**GPIO pins accept 3.3 V only.** A 5 V or 10 V signal can destroy the module.

## Audio (I2S)

| Signal | GPIO | Goes to |
| --- | --- | --- |
| bit clock | 18 | DAC and ADC |
| word clock | 19 | DAC and ADC |
| data in | 20 | from the ADC |
| data out | 21 | to the DAC (PCM5102) |

DAC and ADC share both clocks, so input and output cannot drift apart. Most ADCs, for example the PCM1808, also need a
master clock from an oscillator; the PCM5102 does not. If the capture buffer is full, the oldest block is dropped and
counted, and the clock keeps running.

## MIDI input

A 5-pin DIN socket, an opto-isolator (6N138 or H11L1) and UART3, at 31250 baud (`drivers/midi_uart.c`). Do not connect the
cable shield to ground at the input.

## CV and gate

- **Gate:** through a level shifter or divider to a GPIO pin. Rising is note on, falling is note off.
- **Pitch (1 V per octave):** through an op-amp that fits the range, to an MCP3208 converter on SPI0 (GPIO 7 to 11).

Calibrate with `cv_cal_t`: the code at 0 V, the codes for each volt, and the lowest note. A 12-bit converter over 5 V gives
about 819 codes for each volt.

MIDI and CV produce the same events, so a plugin cannot tell them apart.
