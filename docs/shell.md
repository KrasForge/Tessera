---
type: reference
title: "Serial shell"
description: "Every command of the workstation shell, contract syntax with its defaults, error messages, and saved sessions."
tags: ["shell", "commands", "sessions"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-57f965e08caf082ae0f1eb22
    resource: repo://arch/arm64/audio_session.c
  - id: openwiki-source-89a7b9ea46d638ab830ce793
    resource: repo://arch/arm64/session_shell.c
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Serial shell

| Command | Meaning |
| --- | --- |
| `help` | list the commands |
| `load <path>` | load a plugin; prints its pid |
| `unload <pid>` | remove a plugin |
| `wire <src> <dst\|dac> [feedback]` | connect; `connect` is the same. `feedback` uses the previous frame's data |
| `unwire <src> <dst\|dac>` | disconnect |
| `set-param <pid> <id> <value>` | decimal number, or the raw bits as `0x...` |
| `contract <pid> hard\|soft\|best ...` | set the [contract](temporal-contracts.md) |
| `cores <1..3>`, `pin <pid> <1..3\|auto>` | number of plugin cores, and a fixed core for one plugin |
| `ls` (`contracts`) | graph, cores and contracts, with times in ticks |
| `stats` | counters of each plugin |
| `start` (`run`), `pause` | start, or stop and wait until the cores are idle |
| `clear` | unload all plugins; files stay |
| `patch save\|load <path>`, `patch ls` | saved sessions |
| `wait <frames>`, `inspect`, `quit` | only in the QEMU image |

The workstation has two plugin cores, CPU1 and CPU2. The third is used by the automatic test image.

## Contracts

```text
contract 1 hard 4ms deadline=15ms policy=mute
contract 4 best 5ms period=2blocks policy=degrade skip=2
```

After the class come `budget=`, `deadline=`, `period=`, `policy=`, and `kill=N` or `skip=N`. The first value may be the
budget without its name. Times end in `us`, `ms`, `blocks` or `ticks`. What you leave out keeps its value. Each
option may appear once.

A newly loaded plugin is `soft`, with a period and deadline of one frame, a budget of an eighth of a frame, and
`policy=strikes kill=3`.

## Errors

Every error is one line, and the running graph stays as it was.

| Message | Meaning |
| --- | --- |
| `not admitted: pid=.. required_ticks=.. available_ticks=..` | the graph does not fit; the two numbers show by how much |
| `incompatible dependency, rate, or criticality` | for example, a `soft` plugin that feeds a `hard` one |
| `plugin load/callback rejected` | see [load errors](getting-started.md#when-a-load-fails) |
| `invalid session file; previous graph retained` | the file is damaged |
| `boundary swap accepted; completion pending` | the change was handed to the audio core, which has not confirmed it yet |

## Saved sessions

A session file (`.TSP`) holds the plugin paths, parameters, wiring, contracts and fixed cores. It does **not** hold the
plugins, so their files must still be there.

Saving writes a temporary file first and then renames it. The names `/sd/TESS_TMP.TSP` and `/rd/TESS_TMP.TSP` are
therefore reserved. Loading checks the file, then the schedule, and only then loads the plugins beside the running
graph. If a step fails, the old graph continues. A file made with another sample rate, frame size or timer frequency is
refused.

`make test-arm-session-console` saves a session, starts a second QEMU with only the disk image, and expects exactly the
same samples.

In QEMU `/sd` is a disk image in memory, so it is lost when you quit.

The older `shell_graph.c` has a similar command set for the first test images, without contracts.
