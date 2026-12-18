# Experiment log

This is the running log of measurements. The first entries are the investigation
that produced the current fallback and recommendation; later entries are the
preliminary scheduler/ADPF A/B work. Entries marked **preliminary** are not reliable
enough to justify changing a default.

## Test device and build

- Device: Samsung SM-S938U (Galaxy S25 Ultra), Android 17/API 37, arm64-v8a.
- GPU: Adreno 830, Vulkan `vendor 0x5143 device 0x44050001`.
- CPU/RAM reported by Torch: 8 logical cores, fastest core 4473 MHz, 10.9 GiB RAM.
- Display: 1440×3120, 120 Hz.
- Baseline source: `v0.1.16` (`2f28edd`) plus the fixes on `android/performance`.
- Test builds are signed with the local debug key. Release-profile builds are used
  for steady-state performance; debuggable builds are used where logs or option
  edits are needed. Debug and release builds can differ slightly, so compare like
  with like.
- F3 overlay pages: F3 toggles; F3+2 is the performance page; F3+3 is the world page.

## E-001 — GPU terrain culling corruption (baseline, rejected)

**Setup:** unpatched 0.1.16, `Terrain Culling: GPU`, render distance 32.

**Observed:** terrain holes across the world; logs showed the GPU tier:

```text
terrain tier: indirect=true count=true base_vertex=true (setting)
```

The GPU path writes compacted indirect draw arguments and a count buffer, then
draws with `multi_draw_indexed_indirect_count`. This matches the Adreno stale-count
symptom in [wgpu#11387](https://github.com/gfx-rs/wgpu/issues/11387).

**Result:** rejected as a user-facing option on this device. The fix forces the
direct/CPU tier when the existing Adreno suspicion is set, and the settings UI now
shows GPU as unavailable/off there. See [decisions.md](decisions.md).

## E-002 — GPU count buffer disabled (rejected)

**Setup:** GPU path with the indirect count buffer disabled, so a fixed-size
non-compact indirect list was drawn.

**Observed:** the large terrain holes disappeared, but RD32 dropped to **4 FPS**;
the frame was about 250 ms, the upload queue reached ~521 sections, and RAM reached
~1.77 GiB. Zero-count commands were still processed by the driver.

**Result:** rejected. This is not a viable “quick” GPU fix. The count buffer is
what makes the GPU path efficient; the next attempt should fix the barrier/count
behaviour, not draw a mostly empty command list.

## E-003 — Render-distance sweep, CPU/Auto path

**Setup:** 0.1.16 test build, `Terrain Culling: Auto` (CPU/direct on Adreno), F3
performance overlay, uncapped FPS. Single samples; view and time of day were not
fixed, so treat these as approximate.

| Render distance | Chunks | Terrain mesh | FPS | P95 |
| ---: | ---: | ---: | ---: | ---: |
| 16 | 1,057 | ~326 MiB | ~130 | 9.12 ms |
| 24 | — | — | ~88 | 14.69 ms |
| 32 | 3,725 | ~1.13 GiB | ~55–60 | 17.78 ms |

The same pattern held when lowering render distance live: FPS rose as the draw
count fell. This motivated the RD16 recommendation.

## E-004 — Final 16-chunk / 100 FPS verification

**Setup:** final release build, `Auto`, RD16, `maxFps 100`, F3 performance page,
clear weather, noon, after the world had settled. FPS counter was left enabled.

**Observed:**

- FPS 100 (capped), average 9.99 ms, P95 11.87 ms, max 12.80 ms.
- Process CPU ~96% of one core (the HUD labels it “96% of 8 cores”).
- RAM ~932 MiB.
- World page: 1,057 chunks, 326 MiB terrain mesh, 1,396 sections drawn in 1,132
  draws, 0 dropped chunks.
- Terrain tier log: `indirect=false count=false base_vertex=true (auto: Adreno)`
  and `terrain direct (auto: Adreno)`.

**Result:** accepted as the current device profile. This is the fallback to protect
while testing other workstreams.

## E-005 — Scheduler A/B at RD16 (preliminary)

**Setup:** debug test APKs, Auto/RD16, uncapped FPS. Baseline: default single-threaded
executor with ADPF enabled. Variant: `MC_EXEC=mt` in `assets/env.txt`, which uses
the multithreaded executor and disables ADPF hints. The views were similar but not
explicitly fixed for these two runs.

| Variant | FPS | Avg | P95 | Max | CPU (× one core) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Single-thread, ADPF on | 130 | 8.22 ms | 9.59 ms | 26.84 ms | ~1.03 |
| `MC_EXEC=mt` (ADPF off) | 130 | 8.32 ms | 8.95 ms | 9.30 ms | ~1.56 |

**Reading:** multithreading was active (CPU use rose by roughly half a core), but
at RD16 it did not increase FPS. The P95/max differences are within the range of
single-sample noise; the max is also affected by world load. The recommended
profile is not limited by total CPU at this render distance.

## E-006 — Scheduler/ADPF A/B at RD32, fixed view (preliminary)

**Setup:** debug test APKs, RD32, uncapped FPS, position fixed with
`/tp @s ~ ~ ~ 0 0` (6.304847, 72, −25.230563), screen view matching across runs.
Weather was clear. Baseline and `MC_EXEC=mt` runs were in daytime; the
`MC_NO_PERF_HINT=1` sample was taken after `/time set noon` and `/weather clear`.
Each row is **one** sample, not a repeat.

| Variant | FPS | Avg | P95 | Max | CPU (× one core) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Single-thread, ADPF on (baseline) | 55 | 17.73 ms | 18.84 ms | 37.13 ms | ~0.92 |
| Single-thread, `MC_NO_PERF_HINT=1` | 68 | 15.30 ms | 16.36 ms | 35.90 ms | ~1.08 |
| `MC_EXEC=mt` (ADPF off) | 79 | 12.37 ms | 13.72 ms | 14.13 ms | ~1.65 |

**Reading:** at high render distance the game is much more CPU-bound. Both removing
the ADPF hints and enabling multithreading are associated with higher FPS in these
samples. Because `MC_EXEC=mt` also disables ADPF, the gain cannot yet be attributed
to threading alone. A fourth cell, multithreaded with ADPF enabled, requires a code
change and is planned.

**Caveats:**

- Time of day, thermal state and prior load were not fully matched. The CPU/GPU
  frequency and thermal state can move FPS by several percent on this phone.
- Chat/time changes cause significant transients. In one no-hint sample taken 10 s
  after `/time set noon`, the overlay showed FPS 38 / average 26.80 ms; 25 s later
  it had settled to FPS 68 / average 15.30 ms. The table uses settled samples.
- The short-window FPS number and the average frame time can disagree; use Avg/P95
  for comparisons and treat the FPS HUD as a quick sanity check.
- The HUD CPU percentage is process CPU time as a percentage of one core, not a
  percentage of all eight cores.

## Planned experiments

| ID | Experiment | Target question | Output |
| --- | --- | --- | --- |
| E-007 | Controlled scheduler × ADPF matrix, RD16/24/32, 3+ samples per cell | Is the RD32 gain from threading, ADPF, or both? | Decision on `MC_EXEC=mt` default/conditional |
| E-008 | `MC_PERF_HINT_SHARE` sweep and display/cap-derived target | What target gives stable frame pacing without excess heat? | ADPF code change or confirmation |
| E-009 | `MC_MESH_THREADS` 2/3/4/6 at RD16/RD32 | Is startup limited by meshing? | Loading time, upload queue, heat |
| E-010 | FSR / render scale at RD24 (100%, 85%, 75%) | Can 24 chunks hold 100 FPS at good quality? | Optional balanced profile; dynamic resolution go/no-go |
| E-011 | Pregeneration window sizes / unload backlog | How much startup work is server-side? | SteelMC/torch-world tuning candidate |
| E-012 | wgpu-hal barrier workaround build | Does the GPU count path work and outperform CPU? | Experimental APK; upstream/allowlist plan |
| E-013 | `render_lod` Android build | Is far-terrain LOD usable on mobile? | Enable/keep experimental/remove |

## Switches used or proposed

| Switch | Meaning | Notes |
| --- | --- | --- |
| `MC_EXEC=mt` | Use Bevy's multithreaded schedule executor | Disables ADPF hints in the current code |
| `MC_NO_PERF_HINT=1` | Disable ADPF sessions | Useful to isolate the effect of hints |
| `MC_PERF_HINT_SHARE=10..100` | Target work-duration share; default 78 | Current period still clamps to 60 Hz |
| `MC_MESH_THREADS=N` | Number of chunk mesh workers; default 2 | `0` meshes on the render thread |
| `MC_TERRAIN_DIRECT=1` | Force the CPU/direct terrain path | Debug/fallback use |
| `PREGEN_SIZE`, `PREGEN_WINDOW_SIZE` | SteelMC/world pregeneration controls | Read by the world library, not Torch's own env list |

Other existing upload/mesh/timing flags are documented in the source and should be
added here when tested.

## Test protocol

1. **Build.** Use the same source, toolchain and signing key for all variants.
   Prefer a release/profile build for final decisions; use a debuggable build for
   log inspection and `run-as` option edits. Add test switches through
   `assets/env.txt` and remove them from the final artifact.
2. **Reset the scene.** Use the same world and account. For A/B comparisons run
   `/tp @s ~ ~ ~ 0 0`, `/weather clear`, and `/time set noon`; wait for the chunk
   count to reach its target and for lighting/time changes to settle (allow 25–30 s
   at RD32). Do not start sampling while the soft keyboard or chat overlay is up.
3. **Collect at least three samples** per variant, separated by 10 s or more, after
   the first stable FPS reading. Record F3 performance (FPS, Avg, P95, Max, CPU,
   RAM) and, when relevant, the world page (chunks, mesh, slots, drawn, draws,
   dropped) and loading/upload queue.
4. **Record context:** build/commit, env flags, settings, time of day, weather,
   view, thermal/battery state, and whether the device was charging.
5. **Report the result** in this file, including negative or inconclusive outcomes.
   Update [decisions.md](decisions.md) only when the result is repeatable.

### Known measurement traps

- The F3 performance page is a rolling window; a single screenshot can catch a
  transient. A time/weather change and chunk uploads are especially visible.
- Setting time of day is not a performance-neutral action for a few seconds; it can
  cause a large apparent FPS drop and max frame time even after lighting settles.
- The CPU number includes all process threads and is normalized to one core, even
  though the label adds “of 8 cores.”
- Debug builds include extra logging and validation. Use them for diagnosis, not
  for final performance claims.
- Adreno driver/thermal state can vary between runs; repeat and randomize variant
  order if possible.
