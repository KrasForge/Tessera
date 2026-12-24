---
type: concept
title: "Temporal contracts"
description: "The timing model: contract fields, the admission test, what happens at run time, the five overrun policies, and the limits of the guarantee."
tags: ["scheduling", "real-time", "admission", "policy"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-798def8bd006b975f3cf7772
    resource: repo://arch/arm64/temporal.c
  - id: openwiki-source-44f1984ba6451e4f0e1b41e5
    resource: repo://tests/arm64/virt/session_main.c
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Temporal contracts

Time is cut into audio frames. Every job is released at the start of a frame and must finish inside it. That simple model
lets the kernel check the worst frame completely before the graph runs.

## The contract

| Field | Rule |
| --- | --- |
| period | a whole number of frames |
| deadline | from the start of the frame; not longer than one frame |
| budget | CPU time for one block; budget plus overhead must fit before the deadline |
| class | `HARD`, `SOFT` or `BEST_EFFORT` |
| policy | what happens after an overrun |

Connections add rules, checked by `tc_plan_validate`:

- A producer's period must divide its consumer's period.
- A producer may not be less important than its consumer.
- What feeds the DAC runs every frame. So do both ends of a feedback connection.

## Admission

The planner puts the jobs in order: producers before consumers, then `HARD` before `SOFT` before `BEST_EFFORT`, then the
earliest deadline. It then adds up the frame in which **all** jobs are due, with the declared overhead for the
frame and for each job. If a job ends after its deadline, the graph is refused with the ticks that are needed and the ticks
that are there. The running plan is not touched.

`BEST_EFFORT` jobs reserve only their overhead, not their budget. They run when time is left.

The test is on the safe side: it may refuse a graph that would have worked. With more than one core,
[tm_plan_build](graph-scheduling.md) does the same for each core.

## At run time

Before a job starts, the scheduler checks that its whole budget still fits. If not, the job is **shed**: skipped, and
counted as a deadline miss unless it is `BEST_EFFORT`. That is never the plugin's offence, so it cannot get a plugin
ended.

Otherwise the job runs with a timer set to its budget or the latest safe end, whichever comes first.

| Policy (shell name) | This block | Afterwards |
| --- | --- | --- |
| `mute` | silence | nothing |
| `bypass` | the plugin's input | nothing |
| `kill` | silence | the plugin is ended |
| `strikes`, with `kill=N` | silence | ended after N overruns in a row; a good block resets the count |
| `degrade`, with `skip=N` | silence | the next N releases are skipped (1 to 1024); not for `HARD` |

A crash always ends the plugin, whatever the policy.

`stats` shows `runs`, `completed`, `budget`, `deadline`, `shed`, `killed` and `max_ticks` for each plugin.

## Changing a plan

The control core puts an admitted plan in a mailbox, and the worker takes it at the next frame. A second plan before that
gets `TC_EBUSY`. Frames that were missed are counted under the old plan and are not run later.

## Limits of the guarantee

- The guarantee is only as good as the declared overhead. The workstation uses 100 µs for a frame, 40 µs each for a job's
  input and output, and 20 µs for a handoff between cores. These are values for the emulator, **not measured on a
  board**.
- Jobs cannot start at arbitrary times, and a deadline cannot be longer than a frame.
- The budgets are declared by people. Nothing here computes a worst-case execution time.

Tests: `make test-arm-temporal` on your computer, `make test-arm-temporal-all` with QEMU.
