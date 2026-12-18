# Android performance roadmap

This roadmap covers work beyond the immediate Adreno terrain-culling fallback. It is
intentionally a living document: each workstream has its own section with evidence,
experiments and exit criteria, and can move independently.

## Principles

- Prefer measurements on the target device over assumptions. Adreno driver
  behaviour has already invalidated one otherwise reasonable renderer design.
- Keep the current CPU terrain path and the RD16/Auto/100 profile as the safe
  baseline until a replacement is proven better on both correctness and performance.
- Fix root causes upstream where possible. A wgpu/driver workaround belongs in
  wgpu or in a clearly-owned fork, not hidden in Torch's terrain code.
- Make small, reversible changes. Environment switches (`MC_EXEC`, `MC_NO_PERF_HINT`,
  `MC_MESH_THREADS`, etc.) are useful for experiments, but user-facing defaults need
  controlled A/B evidence.
- Update [experiments.md](experiments.md) and [decisions.md](decisions.md) as work
  progresses.

## Phased overview

| Phase | Outcome | Main workstreams |
| --- | --- | --- |
| 0 — Done | Stable, safe 0.1.16 build | Disconnect fix, Adreno terrain fallback, baseline measurements |
| 1 — Measure | Decide which leads are real | Scheduler, ADPF, FSR, HUD/UI quick wins, controlled test protocol |
| 2 — Ship safe wins | Implement confirmed low-risk changes | Selected scheduler/ADPF settings, FSR/default profile, UI labeling |
| 3 — Loading | Faster time-to-render and lower startup cost | Mesh workers, upload budgeting, pregeneration windows, loading feedback |
| 4 — Terrain | Higher render distance without corruption | CPU draw batching, true GPU culling through wgpu, Adreno allowlist |
| 5 — Quality features | More visual distance per frame | `render_lod`, dynamic resolution, device-aware presets |
| 6 — Polish | Better supportability and fewer sharp edges | Diagnostics, known command/input issues, community-reported gaps |

Phases 1 and 4 can overlap: the wgpu investigation has an upstream lead time and
should not block local CPU-side work. Phase 5 starts only after Phase 1 produces a
clear default profile, because LOD and dynamic resolution interact with render
distance and frame-rate targets.

## 1. Scheduler and threading

**Phase:** 1 (measure) → 2 (ship if confirmed)  
**Status:** Active; preliminary A/B only.

### Evidence

- Torch forces Bevy's schedules to use `SingleThreadedExecutor` unless
  `MC_EXEC=mt` is set ([systems.rs](../../src/renderer/systems.rs#L3673-L3690)).
- At the final RD16/100 FPS configuration the process used about 0.96 of a core;
  at RD32 it used about 0.92–1.08 cores in single-threaded runs, while the device
  has 8 logical cores.
- Preliminary RD16 A/B: single-threaded and `MC_EXEC=mt` both reached ~130 FPS
  uncapped. `MC_EXEC=mt` raised CPU use from ~1.03 to ~1.56 cores and produced a
  slightly lower P95 (9.59 ms → 8.95 ms), but there was no clear FPS gain at the
  recommended render distance.
- Preliminary RD32, fixed-view day-time samples:
  - single-threaded, ADPF on: ~55 FPS, average 17.73 ms, P95 18.84 ms, ~0.92 core;
  - single-threaded, `MC_NO_PERF_HINT=1`: ~68 FPS, average 15.30 ms, P95 16.36 ms,
    ~1.08 cores;
  - `MC_EXEC=mt` (which also disables ADPF): ~79 FPS, average 12.37 ms,
    P95 13.72 ms, ~1.65 cores.
- These are **single samples**, not a controlled experiment. Time of day, weather,
  thermal state, and the ADPF confound were not fully controlled. Treat the RD32
  numbers as a strong reason to run a proper A/B, not as a decision.

### Why it matters

If the game is limited by one schedule thread at high render distances, using more
of the eight cores could be a larger win than any shader tweak. The RD16 result
suggests the limit at the recommended setting is elsewhere (likely draw submission
or GPU work), while RD32 is a more CPU-bound scenario. Enabling multithreading may
also change frame pacing, stability and power draw.

### Experiments

1. Run a controlled matrix at RD16, RD24 and RD32, with four variants:
   single-thread + ADPF on; single-thread + `MC_NO_PERF_HINT=1`; `MC_EXEC=mt`
   (ADPF off); and, if code allows, `MC_EXEC=mt` with ADPF hints enabled.
2. Use three or more samples per cell, fixed position/view, clear/noon, after the
   chunk and upload queues have settled. Record FPS, average, P95, max, CPU, RAM,
   chunk/draw counts and thermal state.
3. Check for race conditions, panics, chunk corruption and interaction with
   singleplayer/unload. A performance win that introduces intermittent bugs is not
   shippable.
4. If `MC_EXEC=mt` wins, decide whether to enable it globally, per device, or only
   for high render distances. Note that the current code disables ADPF sessions
   when `MC_EXEC=mt`; that coupling should be removed or re-evaluated before
   making it a default.

### Exit criteria

- A repeatable result at a target render distance, with at least three samples per
  variant under matched conditions.
- No crash, visual regression or chunk-loading regression in a 10–15 minute session.
- A documented decision in [decisions.md](decisions.md): keep single-threaded by
  default, enable multi-threaded, or make it conditional.

### Risks

- The single-threaded executor may be deliberate for GPU submission determinism,
  Android stability or game-logic correctness.
- `MC_EXEC=mt` currently disables ADPF, so the measured gain is not attributable to
  threading alone.
- More cores can increase power/heat even when FPS is capped; this matters on a
  phone that is already thermally limited.

## 2. Frame pacing and ADPF

**Phase:** 1 (measure) → 2 (ship if confirmed)  
**Status:** Active; preliminary A/B only.

### Evidence

- Android's performance hint target is hard-coded to 60 Hz:
  `REFRESH_HZ = 60` with a 78% target share ([perf_hint.rs](../../src/platform/perf_hint.rs#L11)),
  so `period_ns` clamps any cap above 60 FPS to 60 Hz. On the 120 Hz phone the
  startup log reports `target 12999999 ns` (13 ms), even with `maxFps = 100`.
- At RD32, single-threaded runs with ADPF on were slower than with
  `MC_NO_PERF_HINT=1` (55 vs 68 FPS in the preliminary samples). The ADPF target
  may be under-driving the scheduler for the actual frame budget, but the sample
  is confounded and must be repeated.
- At RD16/100 FPS the measured P95 was 11.87 ms, close to the 13 ms target.

### Experiments

1. Repeat the controlled matrix from workstream 1, with `MC_NO_PERF_HINT=1`,
   `MC_PERF_HINT_SHARE` values around 60–100, and a code change that derives the
   target from the display refresh rate and/or the actual frame cap.
2. Compare 60, 100 and 120 FPS caps on the 120 Hz display. Measure FPS, P95, CPU,
   temperature and battery drain over a sustained session.
3. Test whether ADPF should remain disabled when the multi-threaded executor is
   used, or whether session reporting needs to be adapted for pool threads.
4. Evaluate whether the ADPF target alone can be improved without increasing
   sustained heat.

### Exit criteria

- Decide whether the current 60 Hz target is intentional and acceptable or a bug.
- If changed, demonstrate better frame pacing or battery/thermal behaviour over at
  least a 10-minute session, not just a single short sample.
- Document any cap/refresh-rate coupling.

### Risks

- A more aggressive target can raise clocks and heat, causing earlier thermal
  throttling; short FPS samples can hide this.
- ADPF tuning is device- and thermal-dependent; a setting that helps the S25 Ultra
  may hurt other phones.

## 3. Resolution scaling and FSR

**Phase:** 1 (measure) → 2 (ship safe wins)  
**Status:** Planned.

### Evidence

- RD16 reaches ~130 FPS uncapped, while RD24 is ~88 FPS and RD32 ~55–60 FPS in
  single-threaded CPU/ADPF-on runs.
- The engine already exposes render scale and upscaling modes (Smooth, Pixelated,
  FSR), but the tested profile used 100% / Smooth, so FSR had no effect.
- There is no automatic resolution scaler; render scale is a static setting.

### Experiments

1. At RD24, compare 100% / Smooth, 85% / FSR and 75% / FSR; record FPS, average,
   P95 and a visual-quality judgement.
2. Check whether FSR at a reduced scale is better than lowering RD16 for the same
   frame budget.
3. If FSR helps, add a documented “balanced” preset and consider a dynamic scale
   that targets the configured FPS cap. That feature is larger than the static
   settings test and should be scoped separately.

### Exit criteria

- A recommended setting for users who want more than 16 chunks.
- A decision on whether dynamic resolution is worth the renderer complexity.

## 4. Loading and streaming

**Phase:** 2–3  
**Status:** Planned.

### Evidence

- Torch starts 2 chunk mesh workers by default ([worker.rs](../../src/client/worker.rs#L203));
  `MC_MESH_THREADS` overrides this.
- At RD32 the client loaded 3,725 chunks and ~1.13 GiB of terrain mesh; at RD16 it
  loaded 1,057 chunks and ~326 MiB. The RD32 load took visibly longer and showed
  an upload queue during startup.
- The singleplayer world library logs a 32×32 chunk pregeneration target with two
  active windows and a dependency halo of 11 chunks, plus a peak unload backlog of
  841 chunks. This is server-side work in SteelMC/torch-world, not the client
  renderer.
- The client-side default render distance for this device was 7, well below the
  16 that ran comfortably at 100 FPS. The default is conservative; changing it
  globally needs broader testing than this device.

### Experiments

1. Time to a settled world at RD16 and RD32 with `MC_MESH_THREADS` = 2, 3, 4 and 6.
   Record time to full chunk count, upload queue depth, first stable FPS and
   memory/CPU, plus thermal impact.
2. Test upload budgeting and mesh budgets if the queue is the limiter. Identify
   whether startup is limited by meshing, upload, server generation or lighting.
3. Investigate the pregeneration windows and unload backlog. Try smaller windows
   on mobile and/or sizing the pregeneration window to the requested render
   distance. This likely needs a SteelMC/torch-world change.
4. Consider a user-visible loading progress indicator using the existing chunk and
   queue counters.

### Exit criteria

- Measured reduction in time-to-first-stable-world for at least one configuration,
  without reducing steady-state FPS or causing dropped chunks.
- A documented server/client split of the startup cost.

### Risks

- More mesh workers can increase heat and compete with rendering; initial loading
  is bursty and may not represent sustained play.
- Pregeneration changes touch a shared world library and can affect spawning,
  save behaviour and memory use.

## 5. CPU terrain submission

**Phase:** 3–4  
**Status:** Planned; GPU culling is the upstream alternative.

### Evidence

- The CPU terrain path submits roughly 1.1k draws at RD16 and 4k draws at RD32.
  The RD32 single-threaded CPU path was ~55–60 FPS; the preliminary multi-threaded
  result was ~79 FPS.
- GPU culling with the count buffer disabled (the simplest Torch-side workaround)
  removed the visible holes but ran at ~4 FPS at RD32 because of the non-compact
  indirect command list. It was rejected.
- The CPU path itself is not obviously broken; its cost is the number of per-section
  draw calls and the per-frame culling/sorting work.

### Experiments

1. Profile where the direct path spends its time: culling, sorting, draw submission
   or GPU wait. Use the existing F3/F9 profiling paths and the `budget` feature if
   useful.
2. Evaluate batching or merging contiguous section draws, or reducing per-run
   draw-call overhead without changing the visible geometry.
3. Test multi-threaded culling/sorting as a lower-risk alternative to a full GPU
   path, if the scheduler workstream shows that more cores are available.
4. Keep the true GPU path workstream independent; if wgpu fixes the Adreno issue,
   it may remove the need for CPU batching at high render distances.

### Exit criteria

- A measurable high-render-distance gain with no visual regressions.
- If the win depends on a wgpu fork, follow the GPU workstream's validation and
  allowlist rules.

## 6. True GPU terrain culling

**Phase:** 4  
**Status:** Blocked on an upstream/Adreno workaround.

### Evidence

- The GPU path is a compute cull writing indirect draw arguments and a count buffer,
  consumed by `multi_draw_indexed_indirect_count`; see
  [cull.wgsl](../../src/renderer/terrain_pool/cull.wgsl) and
  [cull.rs](../../src/renderer/terrain_pool/cull.rs).
- On this Adreno 830 driver the count path corrupts terrain (large holes). The
  known issue is [wgpu#11387](https://github.com/gfx-rs/wgpu/issues/11387):
  a cross-command-buffer barrier is not honoured on Adreno, so the indirect count
  can be stale. Related reports: [wgpu#11388](https://github.com/gfx-rs/wgpu/issues/11388),
  [bevy#26405](https://github.com/bevyengine/bevy/pull/26405).
- Torch's `Auto` path already disables this on suspect Qualcomm Vulkan devices, and
  Torch also sets `NoIndirectDrawing` on Android for Bevy's standard meshes. The
  current fallback is consistent with the intended design.
- The wgpu issue includes a tested `wgpu-hal` workaround proposal. Torch currently
  uses Bevy 0.19.1 / wgpu 29.0.4; integration would require a fork, a patched
  dependency, or a newer wgpu release.

### Experiments / plan

1. Track the upstream issue and any wgpu release containing the barrier workaround.
2. If a fixed wgpu is available, build a Torch test APK against it and compare the
   count path with the CPU path at RD16, RD24 and RD32 using the controlled protocol.
3. If no release exists, prototype the workaround in a local wgpu-hal fork. Keep it
   as an experimental build until validated.
4. Validate on at least one other Adreno generation/driver version before relaxing
   the allowlist. If only this device is available, keep the CPU fallback for
   unvalidated drivers.
5. Re-enable the GPU option only for drivers known to be fixed; keep a clear
   fallback and UI explanation.

### Exit criteria

- Correct terrain with no holes across camera motion, water, cutout leaves, fog and
  multiple views.
- Performance at least as good as the CPU path at the same render distance, with
  acceptable heat/power.
- A failure-mode plan (driver allowlist + automatic fallback) so a bad driver cannot
  silently corrupt the world.

## 7. Terrain LOD

**Phase:** 5 (research)  
**Status:** Research; not built in the Android preset.

### Evidence

- A `render_lod` feature and LOD settings exist ([Cargo.toml](../../Cargo.toml#L137)),
  but the feature is not part of the Android feature set. It is apparently
  experimental.
- The code comments describe full blocks out to render distance and lower-detail
  terrain beyond it, using chunks the server sent in the session.

### Experiments / questions

1. Build an Android test APK with `render_lod` enabled and determine whether it
   works, how it is configured, and whether it needs a larger server view distance.
2. Measure its impact on time-to-load, terrain mesh memory, draw count and FPS at
   RD16 + LOD distance vs full RD24/RD32.
3. Check visual transitions, fog/blending and interaction with the Adreno CPU
   fallback and shader packs.
4. If it is viable, decide whether to enable it on Android or keep it as an opt-in
   feature.

### Exit criteria

- A clear recommendation: enable, keep experimental, or remove from the Android
  build target.

## 8. UX, diagnostics and default profiles

**Phase:** 1 (quick wins) / 6 (polish)  
**Status:** Proposed.

### Evidence

- The HUD reports “CPU 96% of 8 cores,” but the metric is process CPU time: ~0.96
  of one core, not 96% of all eight ([runtime.rs](../../src/diag/runtime.rs#L103),
  [hud.rs](../../src/gui/hud.rs#L750)). This is easy to misread.
- `Auto` does not say that it resolves to CPU on Adreno. The log explains it, but
  the settings screen does not.
- The computed default render distance is 7 on this device while 16 is comfortable
  at 100 FPS. A preset or on-device benchmark would make that discoverable without
  requiring users to read logs.
- The full F3 performance overlay requires a keyboard; the FPS counter is available
  in settings, but the richer diagnostics are not easily reachable on a touch-only
  phone.

### Quick wins

1. Change the CPU readout to “≈0.96 cores” or similar, or show the percentage of
   total capacity if that is what is intended.
2. Label the Auto path, e.g. “Auto (CPU on Adreno),” and add a short tooltip
   explaining the CPU/GPU distinction and why GPU is unavailable on some drivers.
3. Add a “Recommended” or “Balanced” video preset for common device classes, and
   consider a first-run benchmark/auto-tune rather than a fixed formula.
4. Expose a touch-friendly diagnostics panel or a settings toggle for the F3 page.
5. Improve the loading screen with progress from chunk/mesh queue counters.

### Exit criteria

- A user can understand which terrain path is active and choose the tested settings
  without consulting logs.
- No change to the tested safe defaults until the evidence supports it.

## 9. Known functional issues (separate from performance)

These were observed during testing or reported by users. They should be tracked
separately from the performance workstream.

- `/gamerule doWeatherCycle false` and `/gamerule doDaylightCycle false` were
  rejected with “Incorrect argument for command” on 0.1.16; `/weather` and `/time`
  worked. This appears to be in the SteelMC/torch-world command parser.
- The duplicate-disconnect cleanup still leaves a benign “missing state component”
  log line. The crash is fixed; log cleanup is optional.
- Community reports: missing mobs/sounds/blocks on earlier builds
  ([#43](https://github.com/torch-client/torch-client/issues/43)), physical
  keyboard movement not working ([#54](https://github.com/torch-client/torch-client/issues/54)),
  and inventory stack-splitting jank
  ([Lemmy report](https://dev.piefed.blahaj.zone/c/opensource@lemmy.ml/p/1136913/day-3-of-the-f-droid-only-challenge)).
  These were not re-tested here.

## Immediate next steps

1. Finish the controlled scheduler + ADPF matrix (workstreams 1 and 2). This is the
   only lead so far with a potentially large high-render-distance payoff.
2. Run the FSR/RD24 test and the mesh-worker loading test. Both are low-risk and
   answer user-facing questions.
3. Decide whether `MC_EXEC=mt` or a revised ADPF target is safe enough to ship as
   an option; update the recommended profile if so.
4. In parallel, track wgpu #11387 and scope the LOD experiment. Do not start a
   Torch-side GPU-culling redesign unless the wgpu route is ruled out.
