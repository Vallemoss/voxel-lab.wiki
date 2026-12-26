# Benchmark History

Latest: [3.138 hotbar and torch lighting](Hotbar-and-Torches#clean-source-acceptance-and-measurements) adds separately scoped resident/unallocated CPU invalidation controls and a 960×540 cave shader comparison. [Raw evidence](data/torch-lighting-3-138.json) identifies clean source 1bd57ab. These results are not directly comparable to the earlier exploration FPS series.


## Streaming stability - checkpoints 3.109-3.118

[Streaming stability](Streaming-Stability) records reproduced roof-depth errors, clean moving-camera acceptance, vegetation coverage and equivalent-work CPU measurements. Transparent charts and raw metadata distinguish correctness, construction cost and approximate distant LOD from interactive FPS.


## Wide worlds — checkpoint 3.88

[Wide-world captures](Wide-Worlds#final-clean-captures) compare view radii 12, 20 and 32 on the same fixed terrain and camera. Transparent charts show host submission, GPU elapsed time and geometry payload. The data include loading updates and cache shifts. This is an expanded-world rendering fixture and is separate from older terrain, exploration and static-fixture series.


## Tile continuity and atlas batching

[Controlled atlas comparison](Texture-Atlas) records identical-art tests and all raw samples. Effects-off draws decrease from 66 to 30, with 36,868 triangles unchanged. Three runs per renderer use fixed frontier Low16, hidden 960 × 540 and requested swap interval 0. GPU timings are close. This is a render-submission comparison, separate from interactive cadence and terrain streaming.


[3.39 to 3.51 comparisons](Exploration-Comparisons) cover terrain streaming, payload and frame peaks. [Per-checkpoint data](Mesh-Performance) include worker and overlay trials.

Controlled captures, repeated-run charts and preserved historical observations. [Environment](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Environment) · [Measurement scopes](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics) · [3.30 details](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-3-30).

**Reference PC:** i5-9400F · RTX 2060 6 GB · 16 GB DDR4-3200 single channel · 1 TB Kingston FURY Renegade NVMe M.2 · NVIDIA 621.47.

## Loading attribution — checkpoint 3.39

[Host timing components](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics#loading-attribution-checkpoint-339) identify generation, mesh construction, upload calls, publication and swap intervals within the moving-world workload.

## Repeated exploration — checkpoint 3.38

[Scenario definitions and repeated observations](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics#exploration-scenarios-checkpoint-338) extend the moving-world protocol with seeded hills, jumps and edit preservation.

## Automated exploration — checkpoint 3.37

The [exploration protocol](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics#exploration-capture-checkpoint-337) defines a moving flat terrain workload. It exports raw frame and transition data and sampled memory. It is tracked separately from the static rendering history below.

## Terrain loading diagnostic — checkpoint 3.36

[Terrain shift timing](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics#terrain-shift-timing-checkpoint-336) compares per-call peaks and total preparation time across 25 shifts per revision. This local diagnostic is separate from the static rendering series below.

## Latest compatibility control — checkpoint 3.32

The [terrain integration control](https://github.com/Vallemoss/voxel-lab/wiki/Procedural-Terrain#benchmark-compatibility-control) validates one static islands64 capture against all 33,353 raw intervals. Fixture geometry and report scopes are preserved. It does not measure generated terrain and is excluded from the repeated-run charts below.

## Cadence across repeated runs — checkpoint 3.30

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/cadence-repetitions-3-30-dark.png">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/cadence-repetitions-3-30-light.png">
<img alt="Three process-run means per profile, with median and observed minimum–maximum. Release islands64, requested swap zero, GPU timing off." src="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/cadence-repetitions-3-30-light.png">
</picture>

Each profile has three separate Release/islands64/960×540 processes. Round two reverses the fixed order. Markers show individual run means; the diamond is their median and the bar is the observed minimum–maximum, not a confidence interval. Each run targets two seconds of measured warmup and ten sampled seconds. Per-frame rows are not independent repeated experiments.

## Host draw-call wall time — separate scope

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/host-repetitions-3-30-dark.png">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/host-repetitions-3-30-light.png">
<img alt="Host draw-call wall-time means for three process runs per enabled profile, on a separate scale from full-frame cadence." src="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/host-repetitions-3-30-light.png">
</picture>

Host wall time surrounds drawFrame and includes possible driver waits or preemption. It is not exclusive CPU time or utilization. Host-on/off cadence differences change sign across rounds; no reliable instrumentation benefit is claimed. Away/on avoids 192 world draws while all 64 meshes remain resident. These synthetic results do not measure terrain generation or establish a general bottleneck.

## Records

| Record | Contents |
| --- | --- |
| [Checkpoint 3.30](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-3-30) | Eighteen repeated captures, paired differences and one separate combined-timer check. |
| [Checkpoint 3.29](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-3-29) · [Earlier charts](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Charts-3-28-to-3-29) | Original single-trial GPU and version comparisons. |
| [Controlled archive: 3.26–3.28](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Archive-3-26-to-3-28) | Preserved raw summaries, context and limitations. |
| [Interactive archive: 3.15–3.25](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Archive-3-15-to-3-25) | Earlier changing-scene observations and missing metadata. |
| [Capture index CSV](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/benchmarks/capture-index.csv) | All 76 canonical completed/recorded observations; unavailable fields remain blank. |
| [3.30 data JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/benchmarks/checkpoint-3-30.json) | Exact plotted values, run order, summary metadata and raw-file checksums. |

Only matched settings are compared; historical interactive/capped/different-scene profiles are not pooled into one FPS trend. New source links do not rewrite original configure-time metadata or prove a historical binary fingerprint. Full raw streams stay local under ignored benchmark-results/. No controlled Minecraft comparison has been performed. The next development step is deterministic terrain; additional optimization will use representative generated workloads.

## CPU mesh experiments

[Methods, results and per-revision samples](https://github.com/Vallemoss/voxel-lab/wiki/Mesh-Performance) cover the mesh fixtures and the independent surface reference test.

## Terrain profiles and diagonal exploration, checkpoints 3.53 to 3.57

[World generation](World-Generation) records octave terrain, layered materials, caves and the paired sampling optimization. The 3.57 JSON contains three clean Release captures each for classic hills and the new hollows diagonal survey. Their routes, geometry and movement differ, so their frame rates are separate baselines. The survey records submitted indices, memory samples, loading components and retained edits. No Minecraft comparison has been made.

## Visual foundation, checkpoints 3.69 to 3.78

[Visual foundation](Visual-Foundation) includes native Low art, corrected frontier coverage, optional day lighting, sky and fog, raw GPU/host timing scopes and day/night captures. Fixed visual measurements serialize query readback and cannot be read as normal gameplay FPS. Terrain generation fixtures are a separate CPU workload.

## Cave regressions and surface biomes, checkpoints 3.89–3.98

[Cave regressions, diagnostics and biomes](Caves-and-Biomes) records reproducible underground probes, continuous-edit loading, bounded excavation persistence, reorganized suites, Plains/Highlands contracts and clean timing captures. Paired horizon schedules use matching image hashes and mesh payloads. Nominal readiness is derived from update count at 60 updates/s; it is not measured gameplay FPS. Raw compressed per-frame/per-update records remain available alongside transparent light/dark charts.

## Surface material and fluid validation

[Surface materials and fluids](Surface-Materials-and-Fluids) collects the approved atlas decisions, supported vegetation modes, liquid/effect limitations, transparent GPU chart, raw clean captures and three-seed surface coverage audit.

## Runtime optimization, 3.119–3.128

[Runtime performance and movement](Runtime-Performance-and-Movement) separates main-thread construction, asynchronous horizon work, settled draw cost and sprint-speed streaming. Transparent charts, raw frames and configuration provenance preserve timing spikes and pending-work counts. Walking is 6 blocks/s and held-Shift sprint is 10 blocks/s.
