# Tessera

**A bare-metal AArch64 audio runtime where every DSP plugin is an isolated EL0 process, admitted against a temporal contract (period, CPU budget, deadline, criticality) and held to it by the generic timer.** You load, wire and contract plugins from a serial shell, and the kernel refuses any graph it can't schedule, stating the shortfall in ticks.

[![ARM build and tests](https://github.com/KrasForge/Tessera/actions/workflows/arm-build.yml/badge.svg?branch=main)](https://github.com/KrasForge/Tessera/actions/workflows/arm-build.yml)
[![M11/M13 workstation](https://github.com/KrasForge/Tessera/actions/workflows/m11-m13.yml/badge.svg?branch=main)](https://github.com/KrasForge/Tessera/actions/workflows/m11-m13.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Plugin ABI](https://img.shields.io/badge/plugin%20ABI-v1.3-informational)](CHANGELOG.md)

[See It](#see-it) · [Quick Start](#quick-start) · [Architecture](#architecture) · [Verification](#capabilities--verification) · [Benchmarks](#benchmarks) · [Limits](#limits--non-goals) · [Docs](docs/quickstart.md)

---

## See It

The integrated 4-core image under QEMU `virt`, driven over its serial console. This
excerpt comes from one unedited session ([full log](https://github.com/KrasForge/Tessera/blob/64dc361/docs/media/workstation-session.log)):

```text
tessera> contract 1 hard 4ms deadline=15ms policy=mute
ok
tessera> contract 2 hard 16ms deadline=18ms policy=mute
error: not admitted: pid=2 required_ticks=1266250 available_ticks=1125000
tessera> contract 2 hard 3ms deadline=18ms policy=mute
ok
tessera> contract 1 soft 4ms deadline=15ms policy=mute
error: incompatible dependency, rate, or criticality
tessera> contract 3 soft 2ms deadline=19ms policy=bypass
ok
tessera> contract 4 best 5ms period=2blocks policy=degrade skip=2
ok
tessera> start
ok
tessera> wait 300
tessera> stats
audio: frames=300 skipped=0 pause_silence=2
plugin pid=1 cpu=1 runs=300 completed=300 budget=0 deadline=0 shed=0 killed=0 max_ticks=48935
plugin pid=2 cpu=1 runs=300 completed=300 budget=0 deadline=0 shed=0 killed=0 max_ticks=28097
plugin pid=3 cpu=1 runs=299 completed=3 budget=296 deadline=0 shed=0 killed=0 max_ticks=153966
plugin pid=4 cpu=2 runs=150 completed=150 budget=0 deadline=0 shed=0 killed=0 max_ticks=25551
```

*Four plugins are wired synth (1) → filter (2) → `HOG.ELF` (3) → DAC, with a half-rate
side job (4). The filter's 16 ms request is refused: it runs back to back with the synth
in the same frame, which needs 20.26 ms against 18 ms available. Demoting the synth to
SOFT is refused, because a SOFT producer can't feed a HARD consumer. `HOG.ELF` spins
forever after three blocks, so the timer preempts it on every block (`budget=296`) and
its dry input reaches the DAC, while synth and filter complete 300 of 300 blocks.*

| Temporal contracts | Fault containment |
| :---: | :---: |
| [![Serial session: a 16 ms filter contract is refused with required and available ticks, a soft-before-hard contract is refused, then synth and filter complete 300 of 300 blocks while the overrunning effect is bypassed 296 times.](https://raw.githubusercontent.com/KrasForge/Tessera/64dc361/docs/media/temporal-contracts.png)](https://raw.githubusercontent.com/KrasForge/Tessera/64dc361/docs/media/temporal-contracts.png) | [![The same session: a plugin that writes through a NULL pointer is killed with its fault record while the other plugins keep running.](https://raw.githubusercontent.com/KrasForge/Tessera/64dc361/docs/media/fault-containment.png)](https://raw.githubusercontent.com/KrasForge/Tessera/64dc361/docs/media/fault-containment.png) |
| Admission, criticality flow and `policy=bypass`, as above. | `CRASH.ELF` writes through NULL on its fourth block and is killed (`esr=0x92000046`, `far=0`). Synth and filter reach 602 of 602 blocks, with `missing=0` at the DAC. |

Reproduce it by typing the [same commands](https://github.com/KrasForge/Tessera/blob/64dc361/docs/media/workstation-session.log) into:

```sh
make run-arm-workstation CROSS_COMPILE=aarch64-linux-gnu- \
     SESSION_DEFS="-DSESSION_FRAMES=240 -DSESSION_RATE=12000"
```

This uses the 12 kHz / 240-sample (20 ms) frame profile of the console acceptance test.
Emulated time depends on the host, so on some runs a descheduled vCPU shows up as a few
skipped frames. That's QEMU, not a Cortex-A72 measurement.

### Hear it

QEMU has no I2S block, so nothing here was recorded from the emulator or a board. The
clips below come from the reference plugins' own DSP. The [offline host](tools/offline_host.c)
compiles the plugin C for the desktop and calls the same ABI entry points the kernel
calls, block by block. The audio was only normalised to −1 dBFS peak and encoded, with
no EQ, compression or reverb.

**Bell.** [`synth_fm`](plugins/synth_fm)'s factory Bell preset (2-operator FM, ratio
3.5, index 5), playing an arpeggio on the SDK's 8-voice engine.
[MP3](https://raw.githubusercontent.com/KrasForge/Tessera/64dc361/docs/media/demo-bell.mp3)

https://github.com/user-attachments/assets/9f67efe6-2a36-4450-8c1e-e174edcf0ec7

<details>
<summary>Two more clips: an automated FM bass, and synth → filter in series</summary>

**Bass.** The factory Bass preset (ratio 1), with the FM index automated
0.5 → 6 → 0.5 through `plugin_set_param`.
[MP3](https://raw.githubusercontent.com/KrasForge/Tessera/64dc361/docs/media/demo-bass.mp3)

https://github.com/user-attachments/assets/808c9d8f-ba5a-4a8e-b516-f6bee7280504

**Synth → filter.** An FM pad into [`effect_filter`](plugins/effect_filter)'s resonant
SVF low-pass, with the cutoff swept 180 Hz → 6 kHz → 180 Hz.
[MP3](https://raw.githubusercontent.com/KrasForge/Tessera/64dc361/docs/media/demo-chain.mp3)

https://github.com/user-attachments/assets/73a4a4d1-e42f-43f9-9b64-6dab528d7881

</details>

`python3 scripts/render_demos.py` renders every clip, image and video into `build/demos/`, and contains
the exact notes and automation. It needs a host C compiler, ffmpeg, numpy and
matplotlib. GitHub only plays videos uploaded through its web editor, so the players
above are uploads of the script's `build/demos/*.mp4`.

<details>
<summary>Contents</summary>

- [Why This Exists](#why-this-exists)
- [Quick Start](#quick-start)
- [Architecture](#architecture)
- [Capabilities & Verification](#capabilities--verification)
- [Benchmarks](#benchmarks)
- [Limits & Non-Goals](#limits--non-goals)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Roadmap](#roadmap)
- [Documentation, References & License](#documentation-references--license)

</details>

---

## Why This Exists

Embedded audio hosts usually run every plugin in one address space under one scheduler
that takes plugins on trust. A plugin that faults takes the engine with it, and a plugin
that overruns makes every other plugin late. Tessera treats plugins as untrusted processes
instead. Each one is an ordinary AArch64 ELF with its own translation tables at EL0. It
declares a contract, the kernel checks the whole graph against the worst-case frame
before running it, and a per-job timer enforces the budget. The cost is a frame-synchronous
scheduling model, a project-specific plugin ABI, and, so far, evidence from emulation only.

| Approach / Tool | Core Mechanism | Strength | Where Tessera Differs |
| :--- | :--- | :--- | :--- |
| **Real-time Linux audio host** (e.g. Elk Audio OS with Sushi) | Plugins are loaded as shared libraries into one host process on a real-time Linux | Mature drivers, VST/LV2 ecosystem, shipping hardware | A plugin fault or overrun is contained to that plugin's process and contract, not shared by the whole engine |
| **Bare-metal MCU firmware** (e.g. Electro-Smith Daisy) | One statically linked image, with DSP running directly in the audio callback | Small, simple, very low latency | Plugins are separately built ELFs, loaded and wired at runtime and isolated from each other and from the kernel |
| **Desktop DAW plugin sandboxing** (e.g. Bitwig Studio) | Plugins in separate OS processes, scheduled by a general-purpose OS | Crash isolation over a huge plugin catalogue | CPU time is reserved: unschedulable graphs are refused up front, and overruns get a declared per-block policy |
| **Tessera** | Per-plugin EL0 address spaces, contract admission and timer enforcement on bare metal | Plugin misbehaviour is bounded by what the plugin declared | Not yet run on real hardware, with its own ABI and no VST/LV2/CLAP |

---

## Quick Start

### Prerequisites

- Linux (CI runs Ubuntu 22.04 and 24.04) with `make` and a host C compiler (`gcc` or `clang`) for the host test suites.
- For QEMU runs: `gcc-aarch64-linux-gnu`, `binutils-aarch64-linux-gnu` and `qemu-system-arm` (which provides `qemu-system-aarch64`).
- For the Pi image: LLVM (`clang`, `lld`, `llvm`), installed by `make arm-install-deps`, or the GNU cross-toolchain above.
- Optional: Rust for the [`no_std` plugin wrapper](sdk/rust/tessera-plugin), plus Python 3 with numpy, matplotlib and ffmpeg to re-render the demos.

### Install / Run

```bash
git clone https://github.com/KrasForge/Tessera.git && cd Tessera
sudo apt-get install -y gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu qemu-system-arm
make run-arm-workstation CROSS_COMPILE=aarch64-linux-gnu-
```

At the `tessera>` prompt, type `help`. `inspect` shows real PCM samples and a block
hash, and `quit` exits. `/sd` is a RAM-backed FAT volume preloaded with the bundled
plugin ELFs. In this image `SYNTH.ELF` is a 440 Hz sine test plugin.

### Primary Interfaces

**The serial shell** builds and drives the graph without compiling a control program
(full reference: [`docs/shell.md`](docs/shell.md)):

```text
load /sd/SYNTH.ELF                                  # → pid 1, in its own EL0 address space
wire 1 dac                                          # edge to another pid or to the DAC
contract 1 hard 4ms deadline=15ms policy=mute       # admitted or refused with numbers
pin 1 2                                             # core affinity
set-param 1 0 0.5                                   # live, through a lock-free queue
start · pause · wait <frames> · stats · inspect
patch save /sd/LIVE.TSP · patch load /sd/LIVE.TSP   # plugins, params, contracts, wiring
```

**The plugin SDK** needs only [`sdk/`](sdk/) and a stock AArch64 toolchain:

```bash
make -C sdk/examples/sine_plugin CROSS_COMPILE=aarch64-linux-gnu-   # → sine_plugin.elf
make test-arm-sdk-qemu CROSS_COMPILE=aarch64-linux-gnu-             # boot Tessera, load it at EL0, check its audio
make offline-host                                                   # desktop WAV host: offline_host in.wav out.wav [automation.csv]
```

Start with [`docs/getting-started.md`](docs/getting-started.md).

<details>
<summary>Build targets and variables</summary>

| Option / Target | Default | Description |
| :--- | :--- | :--- |
| `CROSS_COMPILE` | LLVM toolchain | GNU cross prefix, e.g. `aarch64-linux-gnu-` or `aarch64-none-elf-` |
| `CC` | `gcc` | Host compiler for the unit suites, built with ASan and UBSan |
| `SESSION_DEFS` | *(empty)* | Workstation frame profile, e.g. `-DSESSION_FRAMES=240 -DSESSION_RATE=12000` |
| `QEMU_TIMING_MODE` | `deterministic` | Timing fixtures: an instruction-counted clock, or `wallclock` as a host-scheduled diagnostic |
| `QEMU_ICOUNT_SHIFT` | `3` | Guest instruction cost in the deterministic mode (`3` = 8 ns per instruction) |
| `make arm` | | Pi image → `build/arm/kernel8.img` |
| `make arm-install-deps` | | Install the LLVM toolchain on Ubuntu/Debian |
| `make run-arm-workstation` | | Boot the 4-core workstation under QEMU on stdio |
| `make sdk-example` | | Build the SDK's example plugin |
| `make offline-host` | | Build the desktop WAV host against the reference low-pass |
| `make verify-plugin-abi` | | Check the in-tree plugins against the frozen ABI |
| `make test-arm-<subsystem>` | | About 150 per-subsystem gates, see [Testing](#testing) |

</details>

See [`docs/build-arm.md`](docs/build-arm.md) for the CM4 boot layout and
[`docs/hardware.md`](docs/hardware.md) for DAC, MIDI and CV wiring.

---

## Architecture

![Tessera runtime structure: CPU3 admits contracts and hands an admitted plan through a single-writer mailbox to CPU0, which kicks DSP workers on CPU1 and CPU2. The workers run EL0 plugin jobs, each in its own address space, under per-job budget timers, and the output reaches the DAC sink through host-mapped buffers.](https://raw.githubusercontent.com/KrasForge/Tessera/64dc361/docs/media/architecture.svg)

* **Admission (CPU3, control plane):** before a graph runs, the kernel replays the
  worst simultaneous-release frame in exactly the order the workers will execute it,
  including same-frame dependencies and declared kernel overhead. It checks every
  completion against its deadline. A refused change leaves the running plan untouched.
  This is a conservative sufficient test, not a maximally permissive solver.
* **Dispatch and enforcement (CPU1–2, workers):** jobs run HARD before SOFT before
  BEST_EFFORT, earliest deadline first within a class, and producers before consumers.
  The generic timer fires at the earlier of the job's budget and its absolute cutoff.
  Output stays private until the job is classified, so an interrupted block never ships.
  An overrun gets the policy the plugin declared:

  | Policy | What happens to that block, and after |
  | :--- | :--- |
  | `mute` | The block is replaced with silence. |
  | `bypass` | The block is replaced with the plugin's dry input. |
  | `kill` | Silence, and the plugin is terminated on its first offence. |
  | `strikes` | Silence, and the plugin is terminated after N consecutive offences. |
  | `degrade` | Silence, then the plugin skips its next N releases. Not allowed for HARD. |

* **Cadence (CPU0):** CPU0 owns the frame and never waits on a worker. A job dispatched
  too late to fit is shed and logged as a deadline miss, not blamed on the plugin as a
  budget offence. Missed kicks are counted, never replayed in a burst. A new plan arrives
  through a single-writer mailbox and is adopted only at a drained frame boundary, and a
  contending writer gets `EBUSY`.
* **Isolation (EL0):** each plugin has its own translation root. Kernel memory, MMIO
  and other plugins are unmapped, and code and data are W^X. An `SVC` from the plugin
  body is fatal, because kernel transitions go through a host-controlled trampoline and
  the DSP path makes no syscalls. A fault always kills, whatever the overrun policy, and
  a killed process's memory is freed only after the workers drain.
* **Frozen ABI:** five C exports at major version 1, grown by compatible minors to
  **v1.3** (note/CC events, transport snapshot, MPE, sample-accurate event offsets).
  See [`docs/plugin-abi.md`](docs/plugin-abi.md) and [`CHANGELOG.md`](CHANGELOG.md).

Deep-dive design notes: [`docs/temporal-contracts.md`](docs/temporal-contracts.md)
(the model and its limits), [`docs/graph-scheduling.md`](docs/graph-scheduling.md)
(placement and plan handoff), [`docs/reliability.md`](docs/reliability.md) (safe-mode
bypass, hot-reload, black-box).

---

## Capabilities & Verification

Everything below runs on QEMU `virt` (4× Cortex-A72, MMU on, real exception vectors)
or in host suites under ASan and UBSan. Nothing here has run on BCM2711 silicon yet.

* **Temporal admission and enforcement:** all five overrun policies, independent periods,
  EDF ordering, absolute-deadline aborts and live contract updates through the real
  syscall, on real EL0 plugins. The host side covers 1,500 generated contract sets and
  10,000 concurrent plan handoffs.
* **Fault containment:** null-access, kernel-write, illegal-SVC and CPU-hog plugins are
  killed while a good plugin keeps producing, with no leaks over 10 cycles, and on
  every worker core.
* **Multicore:** three EL0 jobs spread across CPU1–3 with zero missed frames. In the
  workstation, a consumer on another core waits a bounded time inside the same frame.
* **Workstation and persistence:** a console-built graph produces real plugin audio.
  `patch save`, then a cold boot of a *second* QEMU process with only the FAT image
  restored, then `patch load` reproduces bit-identical PCM.
* **Plugin SDK and DSP library:** `libtessera.a` is allocation-free and libc-free. It
  provides filters, oscillators, a voice engine, dynamics, delay, reverb, FFT,
  partitioned convolution, a phase vocoder, a modulation matrix and an MPE decoder.
  Golden-audio references pin the reference plugins' output.
* **Untrusted input:** ELF images are bounds-checked and ABI-checked before anything is
  mapped, and a failed load rolls back completely. The OSC, USB-audio, package, mailbox
  and preset parsers run under a seeded fuzz harness (`make test-arm-fuzz`).

<details>
<summary>Main CI gates</summary>

Almost every subsystem has its own `make test-arm-*` target.
[`.github/workflows/`](.github/workflows/) runs them on every push to `main` and on pull
requests.

| Gate | Verified By | What it proves |
| :--- | :--- | :--- |
| Temporal contracts | `make test-arm-temporal-all` | Admission, all policies, periods, EDF, deadline aborts and live updates on EL0 plugins, plus a two-core fixture at 48 kHz / 64 samples |
| Full M12 time safety | `make test-arm-m12-complete` | The above, plus sandbox and fault regressions and two injected-delay **negative controls** that must be rejected |
| Resilience | `make test-arm-resilience-qemu` | Hostile plugins killed while a good plugin keeps producing, with no leaks over 10 cycles |
| Multicore | `make test-arm-m11` | Three EL0 jobs on CPU1–3 with zero missed frames, and fault containment on each worker core |
| Shell and patches | `make test-arm-m13` | Shell safety, a console-built graph, and patch save/reload with an identical DAC hash |
| Workstation session | `make test-arm-session-console` | A full serial session, persistence, and a true two-process cold boot |
| ABI conformance | `make verify-plugin-abi` | In-tree plugins conform to the frozen ABI |
| Third-party plugin | `make test-arm-sdk-qemu` | A plugin built with only `sdk/` loads at EL0 and produces correct audio |

</details>

---

## Benchmarks

**Tessera has no hardware timing numbers yet.** Every figure below was measured on QEMU
`virt` (Cortex-A72, `CNTFRQ` = 62.5 MHz), where emulated time depends on the host's vCPU
scheduling. The figures show the *mechanism* working (cadence held, preemption firing
inside its window, nothing lost). They are not latency or jitter claims about a
Cortex-A72.

| Workload / Metric | Target | Measured on QEMU `virt` | Reproduce |
| :--- | :--- | :--- | :--- |
| Audio callback cadence, 1 kHz block rate, 3,000 callbacks | 1,000 µs mean, 0 underruns or overruns | Mean **1,000 µs**, 3,000/3,000 serviced, **0** underruns, **0** overruns | `make test-arm-latency-qemu` |
| Callback jitter (same run) | < 500 µs max on an idle CM4 | Per-window σ 103–265 µs and max 6.8 ms, from host vCPU interleaving, **not meaningful** | as above |
| Budget preemption, 2 cores, 1 kHz | Every offending run stopped between its budget and the block interval | Preempted at **350–447 µs**, 100/100 good-plugin blocks, 0 underruns | `make test-arm-budget-qemu` |
| Strict timing repeatability (instruction-counted clock) | No failing repeat, and no retries | Budget **20/20** (100/100 good blocks each), latency **20/20** (3,000 callbacks, 0 underruns each) | `make test-arm-timing-stability` |
| Raspberry Pi CM4, idle and loaded | < 500 µs max jitter, 0 overruns | **Not measured.** Tracked in [#108](https://github.com/KrasForge/Tessera/issues/108) | see [`docs/latency.md`](docs/latency.md) |

Methodology: [`docs/latency.md`](docs/latency.md) and [`docs/build-arm.md`](docs/build-arm.md).

---

## Limits & Non-Goals

| Question | Answer |
| :--- | :--- |
| Does it run? | **Yes, under QEMU `virt`**, with 4× Cortex-A72, the MMU on, real exception vectors and real EL0 plugins. |
| Does it run on a Raspberry Pi / CM4? | **Not yet.** Nothing has been validated on BCM2711 silicon ([#105](https://github.com/KrasForge/Tessera/issues/105)–[#108](https://github.com/KrasForge/Tessera/issues/108)). |
| Can I hear it? | **Not from QEMU, which has no I2S block, and not from a board yet.** The workstation renders PCM into memory, and tests check it by sample value and hash. The [clips above](#hear-it) are the plugins' DSP rendered on a desktop. |
| Are the timing guarantees real? | **The mechanism is, but the numbers aren't yet.** Admission, EDF dispatch and timer enforcement run on emulated cores, so no deadline, latency or jitter figure here is hardware evidence. |
| Is the isolation real? | **Yes.** Each plugin has its own translation tables at EL0, faults take the real exception path, and QEMU tests exercise every fault class. |

* **Frame-synchronous model:** every job is released at a frame boundary and must finish
  within its frame. This is not a general sporadic-task scheduler
  ([`docs/temporal-contracts.md`](docs/temporal-contracts.md)).
* **Overhead allowances are emulator values:** admission is only a guarantee on hardware
  once the kernel-overhead terms are replaced with conservative measured values from a
  board.
* **CI uses a slower frame:** the QEMU scheduling fixtures run at 12 kHz / 240 samples
  (20 ms), not the product's 48 kHz / 64 samples, so that a descheduled host vCPU isn't
  mistaken for a deadline miss. The assertions stay strict. The 48 kHz profile is a
  separate diagnostic.
* **Non-goals:** Tessera isn't a POSIX OS, has no libc or dynamic linker, and doesn't host
  VST, LV2 or CLAP binaries. It isn't a finished pedal, and it makes no claims about
  measured hardware latency.

<details>
<summary>How mature each part is</summary>

| Tier | What's in it |
| :--- | :--- |
| **Integrated: runs in the workstation image** (`make run-arm-workstation`) | Temporal admission, EDF dispatch, budget enforcement and overrun policies, multicore workers, the audio graph, MMU and processes, exception vectors, the ELF loader, the SVC gate, the sandbox audit, lock-free parameter queues, the plugin manager, FAT/VFS, patches and sessions, and the shell. |
| **Proven in dedicated QEMU fixtures** (real kernel code on QEMU `virt`, not yet linked into the workstation) | Per-plugin memory quota at load time, safe-mode dry bypass, crossfaded patch switching, plugin hot-reload, the crash black-box, live parameter IPC, MIDI and CV/Gate input, audio-input graph nodes, an input → effect → output round trip, and callback latency and jitter measurement. The BCM2711 I2S and DMA drivers get only an API smoke test against scratch RAM. |
| **Host-tested building blocks** (portable C under ASan/UBSan, not wired into any running image) | Master transport, tempo sync and tap tempo, arpeggiator, looper, scene morphing, mixer, limiter, profiler, patch banks with Program Change, MIDI-learn control mapping, an OSC codec, multichannel routing, linear and polyphase-FIR sample-rate conversion, I/O-rate quota accounting (the kernel hook is a no-op by default), and OLED UI layout (no display driver). **USB audio** is UAC1 descriptor parsing and isochronous framing only, with no host controller driver. **Plugin packages** is an HMAC-SHA256 and revocation verifier that isn't in the load path. **Secure/measured boot** is image verification and a PCR-style hash chain that isn't in the boot path. |
| **Pi image** (`make arm` → `kernel8.img`) | Boots, prints the UART banner, enables the MMU, runs the M1–M4 self-tests and blinks the CM4 LED. It doesn't run the plugin host or the workstation yet, and it hasn't been booted on real hardware. |

</details>

---

## Testing

```bash
make test-arm-temporal test-arm-sandbox test-sdk               # host suites, ASan + UBSan, no cross-toolchain needed
make test-arm-temporal-all CROSS_COMPILE=aarch64-linux-gnu-    # temporal gate: host + EL0 fixtures on QEMU virt
make test-arm-m12-complete CROSS_COMPILE=aarch64-linux-gnu-    # full time-safety gate, including negative controls
make test-arm-session-console CROSS_COMPILE=aarch64-linux-gnu- # workstation session + two-process cold boot
```

CI builds the Pi image and runs the per-subsystem host suites (ASan + UBSan) and the QEMU
`virt` fixtures on every push to `main` and on pull requests. The timing runner never
retries a failing execution. It requires one exact PASS verdict, no FAIL or PANIC in the
transcript, and an unchanged binary hash, and its two negative controls inject real guest
delays that must be rejected. The badges at the top show the current state of `main`.

---

## Project Structure

```text
Tessera/
├── arch/arm64/   # kernel: MMU/processes, ELF loader, sandbox, audio graph, temporal scheduler,
│                 #   session and shell, plus the host-tested building blocks
├── boot/         # AArch64 boot entry and the Pi config.txt
├── drivers/      # PL011 UART, GIC, GPIO, mailbox, BCM2711 I2S/DMA, MIDI UART, SPI
├── audio/        # sine generator used by bring-up and test plugins
├── include/      # public plugin ABI header
├── plugins/      # reference plugins (synth_fm, sampler, effect_filter, gain…) and adversarial ones
├── sdk/          # standalone plugin SDK: libtessera DSP library, C example, Rust wrapper
├── tests/        # host unit suites, QEMU virt fixtures, golden-audio references
├── tools/        # offline WAV plugin host, golden-audio checker
├── scripts/      # QEMU timing and workstation acceptance runners, README demo renderer
└── docs/         # wiki made with OpenWiki: ABI, shell, temporal model, reliability, hardware, tests
```

---

## Roadmap

* [ ] **Pi 4 / CM4 bring-up** ([#105](https://github.com/KrasForge/Tessera/issues/105)): BCM2711 interrupts, serial, mailbox and EMMC2/SD. Everything else has to be shown on real silicon.
* [ ] **48 kHz I2S + DMA to the PCM5102** ([#106](https://github.com/KrasForge/Tessera/issues/106)): sustained zero-underrun playback, the first audio you can actually hear from Tessera.
* [ ] **QEMU `raspi4b` as a required CI gate** ([#107](https://github.com/KrasForge/Tessera/issues/107)): exercise the BCM2711 code paths in CI before and alongside hardware.
* [ ] **Published CM4 latency and jitter, and a recorded fault-containment demo** ([#108](https://github.com/KrasForge/Tessera/issues/108)): replace the emulator's overhead allowances with measured ones, so that admission means a guarantee on the board.
* [ ] **Wire the building blocks into the workstation:** move the QEMU-fixture and host-tested tiers above into the integrated image.

History and done-when criteria: [`MILESTONES.md`](MILESTONES.md).

---

## Documentation, References & License

* **Docs:** [`docs/quickstart.md`](docs/quickstart.md) is the way in. Good starting points are
  [`docs/temporal-contracts.md`](docs/temporal-contracts.md),
  [`docs/getting-started.md`](docs/getting-started.md),
  [`docs/plugin-abi.md`](docs/plugin-abi.md) and [`docs/shell.md`](docs/shell.md).
* **Lineage:** Tessera started as a fork of [IKOS](https://github.com/Ikey168/ikos), an
  x86 teaching OS. That tree has been removed, though its history remains in Git. What
  carried over is the small-kernel, process-isolation mindset. The AArch64 kernel, audio
  engine, plugin platform, scheduler and SDK are Tessera's own.
* **Background:** earliest-deadline-first scheduling (Liu & Layland, *JACM* 1973) and
  mixed-criticality scheduling (Vestal, *RTSS* 2007). Tessera's admission test is a
  deliberately conservative, frame-synchronous use of both ideas.
* **License:** Licensed under the [MIT License](LICENSE).
