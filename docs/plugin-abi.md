---
type: reference
title: "Plugin ABI"
description: "The frozen version 1 plugin interface: five functions, rules for the audio function, sandbox, budget enforcement, events and versions."
tags: ["abi", "plugin", "sandbox", "events"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-165ce108a788c1f49c59e5cd
    resource: repo://arch/arm64/plugin_mgr.c
  - id: openwiki-source-f853dec46444139737199561
    resource: repo://arch/arm64/syscalls.c
  - id: openwiki-source-b6049a8014d74bea5f80f88e
    resource: repo://include/plugin_abi.h
  - id: openwiki-source-012f2c78e3b1446dfc35803f
    resource: repo://Makefile
  - id: openwiki-source-f83073a2c69df541574ed137
    resource: repo://sdk/tessera.h
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Plugin ABI

The interface is **version 1.3**. Major version 1 is frozen. `include/plugin_abi.h` is the binding text;
`sdk/plugin_abi.h` is an identical copy, and `make verify-sdk-abi-sync` checks that. `sdk/tessera.h` adds parameters,
events and the DSP library.

## Five functions

| Function | When | Rules |
| --- | --- | --- |
| `uint32_t plugin_abi_version(void)` | first, before anything else | return `TESSERA_PLUGIN_ABI_VERSION` |
| `int plugin_init(rate, block)` | once at load | may be slow; 0 is success, a negative value refuses the load |
| `void plugin_process_block(in_l, in_r, out_l, out_r, n)` | every block | real time; 32-bit floats, usually from -1 to 1 |
| `void plugin_set_param(id, value)` | when a parameter changes | real time; ignore unknown ids |
| `void plugin_destroy(void)` | once, before unload | may be slow |

The file is a 64-bit little-endian AArch64 ELF without imports, linked with `sdk/tessera.ld` (or `plugins/plugin.ld`).
Arguments follow the normal Arm calling convention (AAPCS64).

## Rules for the audio function

`plugin_process_block` and `plugin_set_param` must not allocate, block, make a system call, or loop without a limit.

## What a plugin can reach

Its own code, data and stack, the audio buffers, and the parameter and event queues. Kernel memory, devices and other
plugins are not mapped, and no page is both writable and executable. An invalid access ends the plugin, not the audio.

**A system call from plugin code ends the plugin.** The kernel accepts only `SYS_EXIT`, and only from its own entry
page. Jumping into that page with another call number is refused too.

## Loading

1. Find the file and check the ELF.
2. Refuse outside symbols.
3. Refuse a file over the memory limit, if one is set, before any of the plugin's memory is allocated.
4. Map it in a new address space, and close the system call gate.
5. Call `plugin_abi_version` at EL0. Only a compatible plugin gets further.
6. Call `plugin_init`, and add the plugin to the graph if that succeeds.

## Host enforcement

A timer is armed before each block. When the budget ends, the plugin is stopped, even in an endless loop. A block that
returns late counts as an offence too. The output of a stopped block is never used, because it is written to a private
buffer first.

Two enforcement paths exist. `budget.c` is the original one: silence for the first two offences in a row, and the plugin
is ended at the third. The workstation uses [temporal contracts](temporal-contracts.md), where the policy is a choice.
All times are ticks of the generic timer, not CPU cycles.

## Versions

A plugin loads if its major version is the same as the host's and its minor version is not newer. So old plugins keep
working, and a plugin that needs newer features is refused.

### ABI v1.1

Note and controller events, and the musical position, in a queue at a fixed address:

```c
tessera_note_event_t ev;
while (tessera_event_read(TESSERA_EVENT_QUEUE, &ev)) { /* ev.type, ev.data1, ev.data2 */ }
```

`tessera_transport_read` gives tempo, bar, beat and tick.

### ABI v1.2

Pitch bend, pressure and timbre for each note (MPE). `tessera_mpe_*` turns raw MIDI into these events.

### ABI v1.3

`frame_offset` says at which sample in the block an event starts. It uses bytes that were 0 before, so older plugins are
unaffected and the event stays 8 bytes. `tessera_event_split_next` cuts the block at the events for you.

A plugin can also carry presets in its ELF section `.tessera.presets`; `presets.c` reads them.
