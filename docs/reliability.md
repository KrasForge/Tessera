---
type: concept
title: "Reliability"
description: "What happens when a plugin crashes, hangs or is too big, and the separately tested parts: safe bypass, hot reload, crossfade, crash recorder, signed packages."
tags: ["isolation", "faults", "reliability", "security"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:19:46.718Z
sources:
  - id: openwiki-source-48e8da72cc586b300b5932a0
    resource: repo://arch/arm64/package.h
  - id: openwiki-source-165ce108a788c1f49c59e5cd
    resource: repo://arch/arm64/plugin_mgr.c
  - id: openwiki-source-8eb520f1ce3b9f109c5b3be6
    resource: repo://arch/arm64/plugin_mgr.h
  - id: openwiki-source-e3873850fe60acc554be0006
    resource: repo://arch/arm64/safe_bypass.c
  - id: openwiki-source-f853dec46444139737199561
    resource: repo://arch/arm64/syscalls.c
generated: { by: "claude-code", at: "2026-12-24T00:19:46.718Z" }
---

# Reliability

A plugin can fail; the audio must continue. That works because a plugin cannot reach anything except its own memory.

## In the workstation

| Failure | Result |
| --- | --- |
| invalid memory access, or a system call | the plugin is ended, the block is silent, and the first fault is recorded with its registers |
| too much CPU time | the [policy](temporal-contracts.md#at-run-time) of its contract |
| start-up call too slow | the load is refused and the plugin removed |
| damaged file, outside symbol, wrong version | the load is refused before `plugin_init` runs |

The other plugins continue. Memory is given back on the control core after the workers have finished with it.

`make test-arm-resilience-qemu` loads hostile plugins next to a good one ten times and checks that no memory is lost.
`sandbox_audit` walks a plugin's page tables and reports pages outside the allowed areas, device memory, and pages that are
writable and executable.

## Tested, but not in the workstation

Each has its own test on the computer, and `-qemu` tests with real plugins.

| Part | What it does | Test |
| --- | --- | --- |
| memory limit | refuses a file by its declared pages, before allocating; off (0) unless `pm_set_quota` is called | `test-arm-mem-quota` |
| `safe_bypass.c` | sends a dead effect's input on to its consumer; stays that way until reload | `test-arm-safe-bypass` |
| `xfade.c` | fades from one graph to another without a click | `test-arm-patch-switch` |
| `hot_reload.c` | runs the new version beside the old one and switches at a block; a failed load changes nothing | `test-arm-hot-reload` |
| `blackbox.c` | keeps the last blocks and the cause of the first crash, with a checksum, for reading after a restart | `test-arm-blackbox` |

So in the workstation, a **crashed** effect is silent, and its input does not reach the DAC. `policy=bypass` helps only
with overruns.

## Signed packages

`package.c` checks a plugin package before use: header, lengths, an HMAC-SHA256 over the content, and a list of revoked
keys. HMAC uses one shared secret, so a device that can check packages can also make them. The header file says that a
product should use a public-key signature instead. The shell's `load` takes plain ELF files and does not check packages.

## Untrusted input

`make test-arm-fuzz` sends random and changed bytes to the readers for OSC, USB audio, packages, mailbox messages and
presets, with the sanitizers on. The seed is fixed, so a failure can be repeated.
