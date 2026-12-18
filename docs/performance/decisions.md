# Decision log

Record decisions that affect the default build or the investigation plan. A
decision marked **proposed** is waiting on a controlled experiment; a decision
marked **accepted** is part of the current fork branch or the recommended profile.

## ADR-001 — Force CPU/direct terrain culling on suspect Adreno Vulkan drivers

**Date:** 2026-12-18  
**Status:** Accepted

**Context:** The GPU terrain path uses indirect draws with a compact count buffer.
On the Adreno 830 in the test device it corrupts terrain, consistent with
[wgpu#11387](https://github.com/gfx-rs/wgpu/issues/11387). Torch's `Auto` mode
already avoided the GPU path on suspect Qualcomm Vulkan devices, but explicitly
selecting GPU bypassed that guard. The alternative of keeping GPU culling with the
count buffer disabled removed the corruption but ran at ~4 FPS at RD32.

**Decision:** Force the CPU/direct tier when the Adreno suspicion is set, even if
the saved setting says GPU. The settings UI shows the GPU choice as unavailable/off
and skips it when cycling. The existing `MC_TERRAIN_DIRECT`/CPU paths remain
available. Revisit only after a fixed wgpu/driver path is validated.

**Consequences:** The GPU terrain option is not usable on affected Adreno devices;
the CPU path is the supported high-performance path there. A future wgpu fix can
relax the guard with a driver allowlist.

## ADR-002 — Reject the non-compact indirect workaround

**Date:** 2026-12-18  
**Status:** Accepted

**Context:** Disabling the count buffer makes the GPU culling path visually correct
but requires drawing a fixed-size command list containing many zero-count commands.
At RD32 this produced ~4 FPS, a ~250 ms frame, a large upload queue and ~1.77 GiB
RAM.

**Decision:** Do not ship or pursue this as a Torch-side workaround. Any real fix
must preserve compact GPU-driven draws and address the Adreno barrier/count issue
or replace the draw strategy.

## ADR-003 — Device profile for the test phone

**Date:** 2026-12-18  
**Status:** Accepted as provisional; revisit if Phase 1/2 results justify a change

**Context:** With CPU/Auto terrain culling, RD16 loaded 1,057 chunks and ~326 MiB
of terrain mesh and held 100 FPS at a ~10 ms average frame; RD32 loaded 3,725
chunks and ~1.13 GiB and dropped to ~55–60 FPS single-threaded. The device default
of 7 chunks is conservative.

**Decision:** Recommend Terrain Culling Auto, RD16, max FPS 100, VSync off for this
device. Leave the global default at 7 for now. If scheduler/ADPF/FSR work produces
a repeatable high-RD profile, add it as a preset or auto-tune option rather than
changing the global default.

**Consequences:** Users of this phone get a much better first experience only if
they discover the setting; a preset or device-aware default is a Phase 2 UX task.

## ADR-004 — Keep the single-threaded executor as the default pending controlled A/B

**Date:** 2026-12-18  
**Status:** Proposed

**Context:** Torch defaults to `SingleThreadedExecutor`. Preliminary RD16 tests
showed no FPS gain from `MC_EXEC=mt` (130 vs 130), while preliminary RD32 fixed-view
tests showed ~55 FPS single-thread/ADPF-on, ~68 FPS single-thread/ADPF-off and
~79 FPS multithreaded/ADPF-off. The RD32 samples are single-sample and confounded.

**Decision (proposed):** Do not change the default until the E-007 matrix confirms
the result under controlled conditions and the multithreaded build passes a
stability and 10–15 minute session test.

## ADR-005 — Do not change the ADPF target yet

**Date:** 2026-12-18  
**Status:** Proposed

**Context:** The ADPF target is hard-coded to 60 Hz and produced a 13 ms target on
the 120 Hz test phone. Preliminary RD32 data suggests disabling hints may improve
FPS, but thermal and multithreading confounds are unresolved.

**Decision (proposed):** Keep the current ADPF behavior as the default until E-008
isolates the effect and measures sustained thermal behavior. Candidate changes:
derive the target from the display refresh and actual cap, and decouple ADPF from
the `MC_EXEC=mt` switch.

## ADR-006 — Pursue the GPU terrain fix upstream before a Torch-only redesign

**Date:** 2026-12-18  
**Status:** Accepted for planning

**Context:** The corruption is a driver/barrier bug; the existing wgpu issue has a
tested wgpu-hal workaround proposal. Torch pins Bevy 0.19.1 / wgpu 29.0.4. A
Torch-only redesign of terrain GPU culling would be a multi-week project with
significant correctness risk.

**Decision:** Track/implement the wgpu-hal barrier workaround first (via an
upstream release or a local fork), and validate the GPU path against the CPU path
on the test device and at least one other Adreno generation before re-enabling it.
If that route is ruled out, revisit CPU-side draw batching as the lower-risk
terrain optimization.

## ADR-007 — Documentation and version-control workflow

**Date:** 2026-12-18  
**Status:** Accepted

**Context:** The investigation produced several environment-driven experiments and
device-specific observations that are easy to lose. A local GitHub fork is not yet
possible because `gh` is unauthenticated in this environment.

**Decision:** Work on the local `android/performance` branch, with functional fixes
and documentation in separate commits. Maintain `docs/performance/` as the living
record. Do not commit APKs, screenshots or raw logs. Create a GitHub fork when
credentials are available and push the branch there.

## Open questions

- Is the single-threaded schedule executor required for GPU submission or game
  correctness on Android, or is it only a performance choice?
- Does the preliminary RD32 multithreading gain survive controlled repeats and
  sustained thermal load?
- Should ADPF be disabled when the multithreaded executor is used, or can the
  performance-hint reporting be adapted to pool threads?
- Can FSR at 75–85% replace lowering render distance for users who prefer a wider
  view?
- Is the `render_lod` feature usable on Android, and what view-distance semantics
  does it require from the server?
- Which Adreno driver versions are affected by wgpu#11387, and what allowlist is
  appropriate once a fix exists?
- Do the command-parser and keyboard-input issues have upstream fixes already, or
  do they need local patches?
