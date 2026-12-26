# Runtime performance and movement

Component timings use a deterministic natural-terrain camera survey, independent of player physics and the overlay. Hidden-framebuffer cadence and asynchronous GPU queries are distinct from interactive display FPS. Physics and native cave coverage retain their own acceptance tests.

## 3.119 — Add natural-world runtime attribution with asynchronous GPU timing

A deterministic natural-terrain camera survey now exercises the current exact visual window, physical streaming, distant terrain, vegetation and water presentation. Per-frame CSV separates construction, rendering and swap costs. Asynchronous GPU queries avoid serialized readback inside measured frames. The fixture does not simulate player physics or an interactive desktop overlay.

All 11 registered suites passed, covering 92 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [e6af091](https://github.com/Vallemoss/voxel-lab/tree/e6af091d13cfea76288c333688c8d6135eb717ff).

## 3.120 — Increase walking speed and add held Shift sprint

Walking now covers six blocks per second and sprint covers ten. Either Shift enables sprint while movement is captured. A shared normalized horizontal input helper prevents diagonal acceleration and keeps speed independent of pitch or render frequency. Physics validates the sprint limit and retains swept collision.

All 11 registered suites passed, covering 93 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [d9c27ac](https://github.com/Vallemoss/voxel-lab/tree/d9c27ac7b073d2632a864403ced98b92ab40b3ff).

## 3.121 — Cache stable ground-cover placements across anchor changes

The measured vegetation refresh repeated procedural height/support queries for the entire view footprint. A bounded four-block-cell placement cache now retains overlapping results, regenerates entering cells and invalidates local edits. Cached and uncached placements are compared across signed boundaries and water-support edits.

All 11 registered suites passed, covering 94 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [8fa8fc0](https://github.com/Vallemoss/voxel-lab/tree/8fa8fc09fa6ddd173cabeaa2584e871608f50ffe).

## 3.122 — Avoid neighbor generation for empty opaque targets

Native visual meshing now classifies the target before loading six neighbor chunks. Air and fluid-only targets return an empty ready opaque mesh immediately. A regression verifies one source read for empty targets and correct faces after an authoritative block edit.

All 11 registered suites passed, covering 95 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [c9e1035](https://github.com/Vallemoss/voxel-lab/tree/c9e10353b7cf734bf02b8da76bbd74f19c090111).

## 3.123 — Skip fluid neighborhood work for dry chunks

Dry chunks no longer load six fluid neighbors or scan the target separately for both liquid species. Target-first classification preserves water/lava interface ownership and the existing opaque neighbor contract. Tests cover generated dry terrain and an edited isolated water cell.

All 11 registered suites passed, covering 96 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [9f12a63](https://github.com/Vallemoss/voxel-lab/tree/9f12a63a64c42e7209257116c5201c3c41ec9657).

## 3.124 — Prepare native vertical columns with shared terrain fields

The native mesh cache can now generate all signed vertical slices from prepared column fields, reusing the range sampler already checked against all thirteen generators. Stored active and retained edits override generated cells before publication. The batching mode is enabled only for native rendering, retaining the bounded chunk cache and independent plant behavior.

All 11 registered suites passed, covering 97 C++ cases and 2 Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [b6146f1](https://github.com/Vallemoss/voxel-lab/tree/b6146f10acc5e7540bf2405506252f88a2c8f6e7).

## 3.125 — Sample plant support cells without generating complete voxel chunks

Entering vegetation cells now read authoritative stored support directly or classify just the required generated cells using the known column height. This removes full-chunk generation from plant refresh. The redundant plant voxel cache is removed; the bounded placement cache remains. Independent full-chunk queries verify pointwise support across terrain profiles and edits.

All 11 registered suites passed, covering 98 C++ cases and 2 Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [53e29a0](https://github.com/Vallemoss/voxel-lab/tree/53e29a071aa1a4454d51532e7ef12136b6cb3b35).

## 3.126 — Add a bounded persistent CPU worker for horizon geometry

A persistent worker accepts at most two horizon jobs or uncollected results. Each job owns a filtered immutable snapshot of relevant stored regions and a generation revision. Surface and cave geometry stay CPU-only; OpenGL remains on the main thread. Queue bounds, snapshot isolation and synchronous equivalence are tested before gameplay integration.

All 11 registered suites passed, covering 99 C++ cases and 2 Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [9ac8adf](https://github.com/Vallemoss/voxel-lab/tree/9ac8adf5ecd21684e155169d7a13123104192b9e).

## 3.127 — Build distant geometry asynchronously with revision-safe publication

Gameplay now submits bounded horizon jobs to the persistent worker and uploads only current-revision results on the OpenGL thread. Camera, settings and edit revisions reject stale work. Native work can process eight cached slices under a soft one-millisecond budget. The runtime survey follows the same policy; live cave/native coverage remains a separate GPU acceptance check.

All 11 registered suites passed, covering 100 C++ cases and 2 Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [40ceaea](https://github.com/Vallemoss/voxel-lab/tree/40ceaeabaa5be32a9052fdae0a8f918aa55c2c32).

## 3.128 — Validate runtime capture analysis and sprint-speed streaming

The durable runtime analyzer validates source provenance, matching configurations, frame ordering and finite timings. Missing GPU results remain distinct from valid zero samples; tail percentiles are retained. Physical-region generation reuses prepared vertical fields, verified against independent chunk sampling. Visual-history limits include sprint speed. An exact-resolution offscreen target avoids desktop work-area clipping during captures. The full GPU battery and a ten-block-per-second camera survey verify the optimized path.

All 12 registered suites passed, covering 102 C++ cases and 3 Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [81be994](https://github.com/Vallemoss/voxel-lab/tree/81be9945622c712043379c5ffbebd78e39565e62).

## Current movement and work contracts

Walking covers 6 blocks/s. Hold either Shift with captured movement for 10 blocks/s sprint; release Shift to return to walking. Digital diagonals share one speed budget. Shift+F12 remains a distance shortcut. Fixed-tick gravity, jump trajectories, swept collisions and camera interpolation have dedicated tests.

The exact visual radius remains four chunks around the camera: nine-by-nine full-height columns. Completed columns keep ownership until the replacement target is ready. The native live work budget is eight slices and a soft one millisecond per frame; a single slice or cache fill may exceed that time. This is not a hard real-time guarantee.

Vegetation placements retain overlapping four-block-cell results and invalidate local edits. Support queries consult stored cells first and otherwise classify individual generated cells. The separate full-chunk plant cache was removed.

The distant horizon uses one persistent CPU worker and at most two outstanding jobs/results. Jobs own immutable snapshots of only spatially relevant stored regions. Revisions reject results from earlier camera windows, settings or edits. Main-thread publication and GPU upload stay bounded; worker elapsed build time and rejected-result counts are recorded separately. Native geometry, collision and editing remain authoritative.

## Capture commands

Build Release from the project root, including runtime_benchmark and terrain_gpu_tests. Each capture needs a new output directory:
```powershell
.\build\release\runtime_benchmark.exe benchmark-results/runtime-01 --width 1920 --height 1080 --radius 12 --frames 480
.\build\release\runtime_benchmark.exe benchmark-results/runtime-sprint-01 --width 1920 --height 1080 --radius 32 --speed 10 --frames 480 --pace60
python tools/summarize_runtime.py benchmark-results/runtime-01 --require-clean --output benchmark-results/runtime-01-summary.json
python tools/run_regressions.py --build-dir build/release --gpu --require-clean --output benchmark-results/runtime-validation-01
```

The runtime fixture moves a deterministic camera above natural terrain, runs physical streaming and all visual updates, and uses asynchronous OpenGL queries. An RGBA8/depth24 framebuffer fixes the render resolution independently of the desktop work area. It does not measure player physics, the desktop overlay or interactive input. Effects and volumetric vegetation are enabled by default; --plants 0/1/2 selects off/flat/volumetric. --static holds the camera. --sync-horizon retains a synchronous reference. --pace60 leaves time between updates for background work; its sleep interval is excluded from frame_ms.

Unpaced captures are a work-pressure test: they advance one simulated 1/60-second route step for each rendered frame, regardless of wall time. Their pending work and geometry counters must be inspected before comparing timings. They cannot establish interactive FPS or fully equivalent per-frame geometry. GPU results may be unavailable when the query ring is busy; missing values are retained rather than replaced with zero.

A clean capture records the source/build revision after reconfiguration. Editing documentation later does not invalidate the captured historical code revision. GPU and host durations overlap; they must not be added together.

## Final clean captures

Source [81be994](https://github.com/Vallemoss/voxel-lab/tree/81be9945622c712043379c5ffbebd78e39565e62). The three before/after repetitions alternate executable order. Each unpaced run records 960 frames after 32 warm-up frames, following the same 128-block simulated route at 8 blocks/s. The before engine is checkpoint 3.119, rebuilt in an isolated detached worktree with only the same exact-resolution offscreen instrumentation. Its local capture revision is recorded in the data; [the complete instrumentation-only patch](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/runtime-baseline-instrumentation-3-119.patch) makes that reference reproducible. No engine logic is changed in that reference. Optimized synchronous runs use current code with --sync-horizon; worker runs use the default current policy. Physical and native loading budgets differ by design.

All runs use Natural seed 1337, Low textures, effects enabled, volumetric vegetation and a hidden 1920×1080 framebuffer with requested swap interval zero. The initial window-sized diagnostics were excluded because desktop work-area constraints made the actual framebuffer smaller than requested. This is component attribution and a work-pressure test, not a measured maximized-desktop FPS result. The pace of unpaced simulated traversal differs from wall-clock traversal. Pending geometry and submissions are therefore reported alongside timing.

| Configuration | Mean work, ms | Median work, ms | P99 work, ms | Peak work, ms |
| --- | ---: | ---: | ---: | ---: |
| Before (3.119) | 6.241 | 5.542 | 22.480 | 28.752 |
| Optimized / synchronous | 3.000 | 1.343 | 14.052 | 14.892 |
| Optimized / worker | 1.805 | 1.142 | 10.765 | 14.024 |

Values are medians of each run statistic. Percentiles use nearest-rank selection, preserving spikes; they are not averages of instantaneous FPS.

![Main-thread work](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/runtime-3-128-work.svg)

| Stage | Before mean, ms | Optimized sync mean, ms | Optimized worker mean, ms |
| --- | ---: | ---: | ---: |
| Physical loading | 0.2141 | 0.1742 | 0.1814 |
| Native meshes | 2.5579 | 0.4273 | 0.4436 |
| Distant horizon | 0.9612 | 0.9272 | 0.0245 |
| Vegetation | 0.3455 | 0.0125 | 0.0127 |
| Water effects | 0.0134 | 0.0131 | 0.0138 |
| Draw submission | 0.4913 | 0.3921 | 0.4307 |

| Stage | Before P99, ms | Worker path P99, ms | Before peak, ms | Worker path peak, ms |
| --- | ---: | ---: | ---: | ---: |
| Physical loading | 4.535 | 8.527 | 19.346 | 9.587 |
| Native meshes | 5.801 | 6.103 | 6.634 | 8.694 |
| Distant horizon | 4.037 | 0.252 | 7.116 | 1.059 |
| Vegetation | 11.377 | 0.397 | 22.203 | 0.456 |
| Water effects | 0.486 | 0.485 | 0.526 | 0.907 |
| Draw submission | 1.518 | 1.284 | 4.323 | 3.693 |

Prepared native batches reduce average work but can concentrate it into a cache-fill frame; the native P99 is not assumed to improve. Physical loading also changes the distribution of its work. Remaining native/cache-fill and physical-generation peaks are visible here and are candidates for a later measured scheduling change. No hard one-millisecond ceiling is claimed.

![Attribution](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/runtime-3-128-components.svg)

### Work completeness and geometry

| Run | Final far queue | Native columns, min–max | Draws, min–max | Triangles, min–max | Worker completions / stale results |
| --- | ---: | --- | --- | --- | --- |
| Before (3.119), run 1 | 56 | 81–119 | 145–222 | 125983–206787 | synchronous |
| Before (3.119), run 2 | 56 | 81–119 | 145–222 | 125983–206787 | synchronous |
| Before (3.119), run 3 | 56 | 81–119 | 145–222 | 125655–206787 | synchronous |
| Optimized / synchronous, run 1 | 56 | 81–90 | 167–222 | 140865–206787 | 0 / 0 |
| Optimized / synchronous, run 2 | 56 | 81–90 | 167–222 | 140865–206787 | 0 / 0 |
| Optimized / synchronous, run 3 | 56 | 81–90 | 167–222 | 140865–206787 | 0 / 0 |
| Optimized / worker, run 1 | 58 | 81–90 | 167–222 | 140865–206787 | 414 / 0 |
| Optimized / worker, run 2 | 59 | 81–90 | 167–222 | 140865–206787 | 413 / 0 |
| Optimized / worker, run 3 | 59 | 81–90 | 167–222 | 140865–206787 | 413 / 0 |

The dynamic workload does not claim identical per-frame submissions. Native correctness remains governed by the source-ray and moving-coverage tests. Static captures below finish geometry construction before measurement and provide an equivalent-pose rendering reference. Collected background-result build elapsed time is included in raw summaries, overlaps main-thread work and is not CPU-cycle accounting. Jobs still queued/running at capture end are not included in that elapsed sum; pending counts remain visible.

### Settled distance scaling

| Radius | Executable | Mean host work, ms | Mean GPU draw, ms | Draws | Triangles |
| --- | --- | ---: | ---: | --- | --- |
| 12 | before | 1.189 | 0.796 | 222–222 | 206787–206787 |
| 12 | after | 1.086 | 0.718 | 222–222 | 206787–206787 |
| 32 | before | 2.857 | 1.319 | 930–930 | 427879–427879 |
| 32 | after | 2.599 | 1.153 | 930–930 | 427879–427879 |

Each static capture contains 240 measured frames. Draw and triangle ranges agree between executables at each radius. These short single captures are scaling observations rather than a repeated-run speedup claim.

### Paced sprint survey

Radius 12: 1200 updates at simulated 10 blocks/s, paced to leave approximately 1/60 second between updates; mean work 1.678 ms, P99 10.080 ms, peak 12.234 ms, final distant queue 0. Sleep is excluded from frame_ms. The survey runs visual and physical streaming, not player-body physics.

Radius 32: 1200 updates at simulated 10 blocks/s, paced to leave approximately 1/60 second between updates; mean work 4.185 ms, P99 12.235 ms, peak 141.073 ms, final distant queue 65. Sleep is excluded from frame_ms. The survey runs visual and physical streaming, not player-body physics.

Clean durable acceptance passed all 8 CPU/GPU battery entries, including 281 source-ray/material checks, zero missing native-neighborhood updates along the sprint-speed cave route, stale-result rejection after rapid edits, ceiling ownership, liquid/material animation and vertical continuity. The previously documented approximate far-grid difference remains 1; this series does not claim to eliminate every distant LOD approximation.

### Reproducibility and limits

name, driver_version, temperature.gpu, utilization.gpu [%]; NVIDIA GeForce RTX 2060, 621.47, 53.40, 0 %

Captures ran on the reference PC recorded in Benchmark-Environment. CPU frequency and background applications were not controlled. Three alternating repetitions reduce ordering bias but do not establish a controlled comparison with Minecraft or a universal hardware speedup. No texture resolution or near-world coverage was reduced.

[Raw frames, configuration and source provenance](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/runtime-3-128.json) · [Computed statistics](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/runtime-3-128-summary.json)

## Follow-up on the 32-chunk tail event

The first paced 32-chunk run contained a 141.073 ms frame. Its recorded host components include 42.267 ms of physical loading and 95.532 ms of draw submission; GPU draw time for that sample is 7.285 ms. This attributes elapsed intervals, not a root cause. Scheduling, driver behavior and in-process work were not isolated sufficiently to assign causality.

Two additional clean runs use the same executable, seed, 1920×1080 target, 1,200-frame route and paced 10-block/s traversal. No sample is removed.

| Run | Mean work, ms | P99 work, ms | Peak work, ms | Final far queue |
| --- | ---: | ---: | ---: | ---: |
| 1 | 4.185 | 12.235 | 141.073 | 65 |
| 2 | 6.424 | 15.289 | 27.461 | 65 |
| 3 | 6.661 | 15.996 | 45.605 | 65 |

The repeats measure session variability. They do not erase the first event, establish an operating-system cause or certify stutter-free play at radius 32. Large physical/native cache fills and render-submission stalls remain explicit profiling targets. A nonzero final far queue includes unfinished requested LOD work and is separate from native neighborhood correctness.

## 3.145 - Lighting-aware runtime attribution

The deterministic natural-world camera survey now runs the real LocalLighting update and TorchRenderer passes, in addition to physical region streaming and all existing visual updates. It excludes fixed-tick player physics, HUD and statistics overlays. The measured frame interval starts after event polling/query collection and ends after swap; optional pacing sleeps outside it. GPU elapsed queries remain asynchronous, and missing samples stay distinct from zero.

Use `runtime_benchmark.exe benchmark-results/new-route --radius 12 --speed 6 --frames 480 --events`; repeat at 16/24/32 and speed10. Seed1337, FOV45, Low texture atlas, 960x540 offscreen RGBA8/depth24, swap interval0 and camera path are fixed. The event schedule removes/restores one exact source cell at frames90/91 modulo180, toggles held light every120 frames and fully invalidates at frame240 modulo240. Edits check writes, restore the original material and invalidate volume/plant/water/horizon/prepared streaming data and mesh changes. This is a camera-route fixture, not a player interaction recording.

CSV includes independent lighting host time, cache-miss roof acquisition, field construction excluding roof acquisition, GL upload calls, rebuild/column/propagation counts and complete far coverage. Field packing, cache eviction and bookkeeping remain within lighting host time outside those subscopes. CPU scopes do not measure GPU upload completion. Cache-hit roof lookups do not call the attribution clock; two clock reads per acquired column still add instrumentation overhead. Startup, invalidation and steady phases retain separate p95/p99/max distributions. Initial terrain/mesh preparation is outside the row series; row0 includes cold lighting.

The prior runtime tool omitted local lighting and torch passes. Historical partial captures are not equivalent to these rows. The summarizer rejects different lighting, event, scope, horizon scheduling, seed and FOV contracts. The new clean3.145 scope will be the reference for3.146/147. Existing clean0a1b849 lighting microbenchmark provenance remains archived locally under ignored benchmark-results/checkpoints-3-145-154/baseline-0a1b849. Its roof volume/footprint is unchanged.

Validation: Release13 CTest groups and dedicated HUD/torch GPU fixtures are required, along with repeated captures and clean configure-time source metadata. Raw captures remain local and ignored; this record makes no speedup claim.

Clean Release source `b91c4d8` produced24 launches (3 per radius/speed),480 samples each, on the recorded RTX2060 driver4.6.0 NVIDIA621.47. [Compact summaries and raw-file hashes](data/runtime-lighting-3-145.json) retain provenance and separate phase tails. Other user applications remained open; timings include host scheduling. The pooled all-phase results below deliberately retain cold/full-light invalidation stalls; startup is cold light over already prepared geometry. GPU values are separate elapsed-draw medians and must not be subtracted from host totals.

| Radius | Speed | Frame p95 ms | Frame p99 ms | Frame max ms | Light p99 ms | Light max ms | Minimum far coverage | GPU median ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 12 | 6 | 7.665 | 16.896 | 427.009 | 14.035 | 389.996 | 11 | 0.2190 |
| 12 | 10 | 11.422 | 18.288 | 380.599 | 14.995 | 363.942 | 10 | 0.2662 |
| 16 | 6 | 9.649 | 18.481 | 384.263 | 14.175 | 369.190 | 15 | 0.2441 |
| 16 | 10 | 12.513 | 19.301 | 394.590 | 16.896 | 378.265 | 14 | 0.2543 |
| 24 | 6 | 8.722 | 17.688 | 389.828 | 13.949 | 384.739 | 21 | 0.2478 |
| 24 | 10 | 12.485 | 17.224 | 382.687 | 14.733 | 367.047 | 19 | 0.3625 |
| 32 | 6 | 11.608 | 23.438 | 388.050 | 14.871 | 370.331 | 31 | 0.3093 |
| 32 | 10 | 14.449 | 23.786 | 406.346 | 19.489 | 388.332 | 28 | 0.3163 |

Walking/sprinting routes request6/10 blocks per simulated second. Complete rings trail requested radius during motion, so requested radius is not proof of ready geometry. Lighting peaks remain synchronous and are the optimization target, not an accepted frame budget. A soft1ms roof-acquisition budget will be evaluated separately; completion latency, field cost and valid publication remain acceptance conditions. The13 ReleaseCTest groups and dedicated HUD/torchGPU checks passed.
