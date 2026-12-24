---
okf_version: "0.3"
---

# Files

- [Build and test](build-arm.md) - Build the Raspberry Pi image and choose tests: host suites, QEMU gates, strict timing runs, golden audio, and the CI workflows.
- [Building blocks](building-blocks.md) - The tested modules that are not wired into an image: transport, arpeggiator, looper, control map, OLED model, banks, OSC, sample-rate conversion, USB audio.
- [Write your first plugin](getting-started.md) - Install a compiler, build and check the example plugin, run it in QEMU, hear it on a desktop, and start your own.
- [Graph scheduling](graph-scheduling.md) - How the workstation places plugins on cores, hands data between them inside a frame, and swaps a graph without stopping; and the older planner.
- [Hardware](hardware.md) - Pins and parts for the DAC, ADC, MIDI input, CV and gate on a Raspberry Pi CM4, with voltage warnings.
- [Latency and timing evidence](latency.md) - What is measured and how, the results from QEMU, the two-block round trip, and what a hardware measurement still needs.
- [Plugin ABI](plugin-abi.md) - The frozen version 1 plugin interface: five functions, rules for the audio function, sandbox, budget enforcement, events and versions.
- [Tessera quickstart](quickstart.md) - What Tessera is, how to boot the workstation in QEMU, what is and is not proven, and where to read on.
- [Reliability](reliability.md) - What happens when a plugin crashes, hangs or is too big, and the separately tested parts: safe bypass, hot reload, crossfade, crash recorder, signed packages.
- [Serial shell](shell.md) - Every command of the workstation shell, contract syntax with its defaults, error messages, and saved sessions.
- [Temporal contracts](temporal-contracts.md) - The timing model: contract fields, the admission test, what happens at run time, the five overrun policies, and the limits of the guarantee.
