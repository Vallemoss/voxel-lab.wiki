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
