# Torch Android performance workstream

This directory is the living record for Android performance investigation on Torch
Client. The current test target is a Samsung SM-S938U (Galaxy S25 Ultra, Adreno 830,
Android 17, 120 Hz, 10.9 GiB RAM), but findings should be treated as device-specific
until they are validated on other Android GPUs and driver versions.

The goal is not only a faster build for this phone. It is a repeatable process:
measure on hardware, change one thing at a time, keep the safe path working, and
record enough evidence that a maintainer can reproduce the result.

## Current state

- Source baseline: `v0.1.16` (`2f28edd`).
- Working branch: `android/performance` (local).
- Functional fixes already on the branch:
  - fix the Azalea disconnect panic;
  - force CPU/direct terrain culling on suspect Adreno Vulkan drivers and make the
    GPU choice visibly unavailable on those devices.
- Recommended profile for this test device, as of the latest verification:
  - **Terrain Culling: Auto** (resolves to CPU on Adreno 830)
  - **Render Distance: 16** chunks
  - **Max Framerate: 100** (120 is possible; 100 leaves more thermal headroom)
  - VSync off, FPS counter on for testing.
- The manual GPU terrain-culling path is still considered unusable on this driver.
  See the [roadmap](roadmap.md) and [wgpu issue #11387](https://github.com/gfx-rs/wgpu/issues/11387).

## Status board

| Area | Phase | Status | Next step |
| --- | --- | --- | --- |
| Safety fixes and baseline | 0 | Done | Keep as the fallback path |
| Scheduler and threading | 1 | Active, preliminary A/B only | Repeat the A/B with fixed time, weather, view and thermal state |
| Frame pacing / ADPF | 1 | Active, preliminary A/B only | Isolate the effect of `MC_NO_PERF_HINT` from multithreading; test target values |
| Resolution scaling / FSR | 1–2 | Planned | Measure FSR at 24 chunks; evaluate automatic resolution scaling |
| Loading and streaming | 2–3 | Planned | Test mesh worker count, upload budgeting and pregeneration windows |
| CPU terrain submission | 3–4 | Planned | Profile draw submission; investigate batching/merging |
| True GPU terrain culling | 4 | Blocked on upstream driver workaround | Track wgpu #11387; prototype a wgpu-hal patch |
| Terrain LOD | 5 | Research | Build with `render_lod` and evaluate on Android |
| UX and diagnostics | 1 / 6 | Proposed | Small fixes: CPU label, Auto caption, performance preset, mobile diagnostics |
| Known functional issues | Parallel | Tracked separately | Gamerule parsing, duplicate disconnect log, known community reports |

## Documents

- [Roadmap](roadmap.md) — phased plan and one section per workstream.
- [Experiment log](experiments.md) — measurements taken so far, including the
  preliminary scheduler/ADPF A/B results and the test protocol.
- [Decision log](decisions.md) — decisions already made and questions still open.

## Working rules

1. **Keep the safe path safe.** The CPU terrain path and the current recommended
   profile remain the fallback. An experimental flag must not become the default
   until it is validated on this device and, ideally, on a second Adreno device.
2. **Change one variable at a time.** In particular, `MC_EXEC=mt` also disables the
   ADPF performance hints, so it cannot be compared directly against a baseline
   that has hints enabled.
3. **Use fixed conditions.** Fix position and view, time of day, weather and render
   distance; wait for chunk loading and lighting updates to settle; take more than
   one sample. Chat commands and time changes produce short transients.
4. **Record the conditions.** The experiment log should contain the build, env
   flags, settings, device thermal state and what was measured. A single FPS number
   is not enough; keep average, P95, CPU, RAM, chunk count and draw count where
   available.
5. **Do not commit APKs, screenshots or logs.** Keep binary evidence in the lab
   workspace and record its location/hash in the log. The repository holds source
   and the written record only.

## Version control

Local work is on `android/performance` with source fixes and documentation in
separate commits.

- Upstream: `torch-client/torch-client` — remote `origin`
- Personal fork: `MaryTheadoor/torch-client` — remote `fork` (SSH)
- Branch: `android/performance`, pushed to `fork`

The commits are authored as the local agent identity (`DSH Agent`); amend the
author/committer before publishing if desired. The fork remote uses SSH, so
configure your SSH key or agent before fetching/pushing from a new shell.

```sh
git fetch fork
git push -u fork android/performance
```

## Reproducing the measurements

The full protocol is in [experiments.md](experiments.md). The short version:

- Use a debug build for logs and `run-as` option edits, and a release/profile build
  for decisions about defaults.
- Put temporary environment switches in `assets/env.txt` inside the test APK, e.g.
  `MC_EXEC=mt` or `MC_NO_PERF_HINT=1`. Only test APKs should contain this file.
- Join the same world, run `/tp @s ~ ~ ~ 0 0` for a fixed view, set weather/time to
  clear/noon, wait for the chunk and upload queues to settle, then read the F3
  performance page.
- Keep the final release build free of test env files.
