---
type: architecture
title: "Graph scheduling"
description: "How the workstation places plugins on cores, hands data between them inside a frame, and swaps a graph without stopping; and the older planner."
tags: ["multicore", "graph", "scheduling", "handoff"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-57f965e08caf082ae0f1eb22
    resource: repo://arch/arm64/audio_session.c
  - id: openwiki-source-367784ea1a445277034c17a1
    resource: repo://arch/arm64/graph_sched.h
  - id: openwiki-source-5101f29589a46b8da49dea0c
    resource: repo://arch/arm64/temporal_multicore.c
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Graph scheduling

A graph has at most 16 nodes and 32 connections. The DAC is a node, so there is room for 15 plugins. If several plugins
feed one, their outputs are added. There are **two planners**, and they treat connections between cores
differently.

| | `temporal_multicore.c` | `graph_sched.c` |
| --- | --- | --- |
| Used by | the workstation | the first multicore test images |
| Chooses a core by | the earliest finish, from contracts | an even number of plugins |
| Connection between cores | same frame; the consumer waits for a limited time | one block later; no waiting |
| Can refuse a graph for time | yes | no |

## Placement in the workstation

`tm_plan_build` takes the jobs in contract order and gives each the allowed core where it finishes first. If a producer
is on another core, the handoff time is added. A fixed core from `pin` is respected. This is a simple method: it can
refuse a graph for which a cleverer placement exists.

It then goes backwards and gives each job a latest end, so that a late job cannot use the time of the jobs after it.
At run time this limit replaces the job's own deadline.

## One frame

1. CPU0 collects the output of the previous frame.
2. If a new graph is ready and all workers are idle, CPU0 switches to it.
3. CPU0 starts the workers. If one is still busy, the frame is counted as skipped. CPU0 does not wait.
4. Each worker runs its jobs in order. For a producer on another core it waits until that has published, or until its own
   budget would no longer fit. In that case the block is silent and counts as a miss, not as an offence.

Each node has two output buffers. One is written while the other is read, so an unfinished block is never heard.

The DAC output is therefore one frame behind the plugins.

## Changing a running graph

Shell commands work on a copy. The control core loads and admits it while the old graph plays. CPU0 then only changes an
index at a frame boundary. Plugins that stay keep their state and counters, even on another core. Removed plugins are
unloaded later on the control core, never on the audio path.

If CPU0 has not taken the new graph in time, it is cancelled. If CPU0 has just taken it, the result is "completion
pending".

## The older planner

`graph_sched.c` keeps a chain on one core until that core has its share, and then uses the least busy core. A new
connection between cores starts with one block of silence. Only the newest plan is applied.

Tests: `make test-arm-m11` for the workstation path, `make test-arm-gsched` for the older one.
