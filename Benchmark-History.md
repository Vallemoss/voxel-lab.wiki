# Benchmark History

These observations were migrated from the project README without changing the recorded summaries or their context. Different scenes, window states and sample durations are not controlled comparisons. For counter/timing definitions, see [Performance Diagnostics](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics).

### Initial VSync-enabled observation

A run of the 27-block scene with VSync requested produced this recorded summary:

```text
Performance summary (active sampled intervals): Voxel Lab | 60.0 FPS | avg 16.69 ms | max 127.37 ms | blocks 27 | draws 79 | tris 324 | samples 3062
```

The maximum of 127.37 ms shows at least one longer interval despite the near-60 average; this result does not establish uniform frame pacing. The maximum alone does not identify its cause or frequency.

The quoted line is retained as recorded. Its rounded 16.69 ms mean implies about 59.9 FPS with the current N/T formula, so the 60.0 FPS field requires verification against a fresh unchanged capture. Build configuration, actual framebuffer resolution, driver, warm-up procedure and camera route were not recorded with this sample. It is an initial diagnostic observation rather than a reproducible cross-version or cross-game benchmark.

### Multi-region observation

The same 27-block fixture distributed across four regions, with VSync requested, produced these recorded summary fields:

```text
Voxel Lab | 59.9 FPS | avg 16.68 ms | max 98.45 ms | blocks 27 | draws 79 | tris 324 | samples 3073
```

FPS and milliseconds are rounded independently. The maximum of 98.45 ms indicates at least one longer active interval; its cause and frequency are not determined by this summary. This run does not establish a performance improvement over the earlier capture simply because its maximum is lower.

Build configuration, actual framebuffer resolution, driver, warm-up procedure and camera route were not recorded with this line. The reading confirms the expected diagnostic counters for the current fixture; controlled cross-version benchmarking remains planned.

### CPU-surface checkpoint observation

Debug and Release were executed using the code-defined default window size of 960 × 540. This single recorded summary was not labeled with its originating build, so it remains one measurement rather than separate results for both configurations. main.cpp still requests swap interval 1.

```text
Voxel Lab | 60.1 FPS | avg 16.64 ms | max 17.08 ms | blocks 27 | draws 79 | tris 324 | samples 901
```

The 901 intervals represent about 15.0 seconds of sampled active time, estimated from the rounded mean rather than a measured wall-session duration. Earlier captures contained roughly three thousand intervals, so their maxima are not directly comparable to this shorter capture. Actual framebuffer size, hardware/driver, warm-up procedure and route were not recorded with the line.

The submitted counts remain 27/79/324 because CPU surface extraction is not consumed by the runtime renderer yet. This reading does not measure extraction cost or establish a performance gain from face removal. Future records will retain the checkpoint, raw summary and available settings, with unknown metadata left explicit. Separate labeled captures for Debug and Release will support later comparisons.

### Textured chunk-mesh checkpoint observations

Separate summaries were recorded for Debug and Release in 960 × 540 windows. main.cpp requests swap interval 1; actual framebuffer dimensions and driver presentation behavior were not recorded for these runs.

Debug, launched with `.\build\debug\voxel.exe`:

```text
Voxel Lab | 59.9 FPS | avg 16.69 ms | max 146.93 ms | blocks 27 | draws 12 | tris 156 | samples 3361
```

Release:

```text
Voxel Lab | 60.0 FPS | avg 16.66 ms | max 16.94 ms | blocks 27 | draws 12 | tris 156 | samples 1622
```

| Build | FPS | Mean interval | Maximum interval | Samples | Estimated sampled active time |
| --- | ---: | ---: | ---: | ---: | ---: |
| Debug | 59.9 | 16.69 ms | 146.93 ms | 3,361 | 56.10 s |
| Release | 60.0 | 16.66 ms | 16.94 ms | 1,622 | 27.02 s |

Estimated active time is sample count multiplied by the rounded mean, not measured wall-session duration. Both readings confirm the expected 27/12/156 submission counts. The prior 27/79/324 counts remain documented above as historical observations.

The Debug maximum shows at least one longer interval; the summaries do not reveal its cause, frequency or percentile distribution. Different sample counts, run lengths and unrecorded routes/warm-up prevent attributing the difference in maxima to the build configuration alone. The near-60 averages with requested VSync do not establish an increase in processing throughput. Hardware/driver metadata for these specific runs was not recorded. The measured cadence includes presentation waits, rather than isolating CPU or GPU work.

### Selective-reconstruction checkpoint observations

Three separate summaries were recorded, all with the window maximized. Actual window/client and framebuffer dimensions were not recorded; these readings must not be labeled 960 × 540 or treated as directly matching the previous fixed-window runs. main.cpp still requests swap interval 1; actual driver behavior was not measured.

Debug:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 79.43 ms | blocks 27 | draws 12 | tris 156 | samples 1748
```

Release:

```text
Voxel Lab | 59.9 FPS | avg 16.69 ms | max 113.77 ms | blocks 27 | draws 12 | tris 156 | samples 2789
```

mesh-demo:

```text
Voxel Lab | 59.9 FPS | avg 16.68 ms | max 109.08 ms | blocks 27 | draws 12 | tris 156 | samples 3522
```

| Profile | FPS | Mean interval | Maximum interval | Samples | Estimated sampled active time |
| --- | ---: | ---: | ---: | ---: | ---: |
| Debug | 60.0 | 16.67 ms | 79.43 ms | 1,748 | 29.14 s |
| Release | 59.9 | 16.69 ms | 113.77 ms | 2,789 | 46.55 s |
| mesh-demo | 59.9 | 16.68 ms | 109.08 ms | 3,522 | 58.75 s |

Times are estimates from sample count × rounded mean, not measured wall-session duration. The inspected build/mesh-demo cache currently selects Debug and enables VOXEL_ENABLE_MESH_EDIT_DEMO. The numerical demo reading was supplied under its profile name; it did not explicitly state its build configuration or which edit actions occurred during sampling. The 27/12/156 fields identify only the last sampled frame, not the complete workload of the session. Route, warm-up, exact peak location and run-specific hardware/driver details remain unrecorded.

#### Sample count and longer frame intervals

There is no 3,000-sample threshold in the statistics implementation. It increments scalar totals and retains one running maximum; it does not append frame records to a growing list or begin a wait when that count is reached. With roughly 60 FPS, 3,000 samples correspond to about 50 seconds of sampled active time.

Longer observation can increase the opportunity to capture rare slow intervals, but these captures already show 79.43 ms at a final count of 1,748 and 113.77 ms at 2,789. A final count does not locate the maximum: a run ending at 3,522 could have reached its peak much earlier. The summary therefore neither establishes a trigger at 3,000 nor identifies a cause such as reconstruction, rendering, presentation or other system work.

VSync-related presentation waiting can be part of ordinary intervals too; the maximum is not a separate measurement of waiting time. These near-60 averages do not imply uniform frame pacing or isolate CPU/GPU execution. Different durations, window states, workloads and configurations prevent causal comparison of the maxima. Equal-duration repeated runs with the same recorded framebuffer size, scene, camera route and VSync setting would provide a better comparison. Locating a peak will require future per-frame index/timestamp and duration records; those are not recoverable from these summaries.

### Camera-ray selection observations before the visual corrections

These three maximized-window runs were recorded before the shared-outline-edge correction, the data-fixture move to Y=8 and outline suppression for an initial solid cell. They describe the earlier uncommitted source snapshot and must not be attributed to the final corrected source. No replacement benchmark summary has been recorded for that final state yet.

Debug:

```text
Voxel Lab | 60.1 FPS | avg 16.64 ms | max 98.12 ms | blocks 27 | draws 13 | tris 156 | line verts 4 | samples 5172
```

Release:

```text
Voxel Lab | 60.1 FPS | avg 16.65 ms | max 85.29 ms | blocks 27 | draws 13 | tris 156 | line verts 4 | samples 2079
```

mesh-demo:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 76.23 ms | blocks 27 | draws 13 | tris 156 | line verts 4 | samples 2013
```

| Profile | FPS | Mean interval | Maximum interval | Samples | Estimated sampled active time |
| --- | ---: | ---: | ---: | ---: | ---: |
| Debug | 60.1 | 16.64 ms | 98.12 ms | 5,172 | 86.06 s |
| Release | 60.1 | 16.65 ms | 85.29 ms | 2,079 | 34.62 s |
| mesh-demo | 60.0 | 16.67 ms | 76.23 ms | 2,013 | 33.56 s |

Estimated times use the rounded mean, not measured wall-session duration. Exact maximized framebuffer dimensions, warm-up, route, peak location, run-specific hardware/driver and demo edit activity were not recorded. The demo profile was supplied by name; the inspected cache selected Debug, which is configuration context rather than independent historical run verification. main.cpp requests swap interval 1.

All three last sampled frames submitted only the crosshair: 13 draws and four line vertices. This does not describe every earlier frame. The Debug maximum came from a longer observation than the other two; the different maxima do not identify the cause of a delay or establish a throughput comparison. The shorter Release/demo captures also contain long intervals before 3,000 samples. The visual regressions were reproduced and corrected separately from these timing summaries.

After the fixes, data and visual acceptance checks were repeated, including the inside-block rule. Those checks establish functional behavior; they do not create new performance measurements or recover missing metadata from the earlier runs.

### Ray-based editing checkpoint observations

The following checkpoint 3.21 summaries were recorded after the break/place tests passed. Debug and Release used maximized windows; their actual framebuffer dimensions were not recorded. The mesh-demo window state and framebuffer size were not recorded. The source requests swap interval 1; actual driver presentation behavior was not measured.

Debug:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 78.87 ms | blocks 59 | draws 13 | tris 408 | line verts 4 | samples 3686
```

Release:

```text
Voxel Lab | 60.0 FPS | avg 16.68 ms | max 86.91 ms | blocks 42 | draws 13 | tris 340 | line verts 4 | samples 3159
```

mesh-demo:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 57.45 ms | blocks 53 | draws 13 | tris 336 | line verts 4 | samples 3171
```

| Profile | FPS | Mean interval | Maximum interval | Samples | Last represented blocks / triangles | Estimated sampled active time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Debug | 60.0 | 16.67 ms | 78.87 ms | 3,686 | 59 / 408 | 61.45 s |
| Release | 60.0 | 16.68 ms | 86.91 ms | 3,159 | 42 / 340 | 52.69 s |
| mesh-demo | 60.0 | 16.67 ms | 57.45 ms | 3,171 | 53 / 336 | 52.86 s |

The time estimates use sample count multiplied by the rounded mean; they are not measured wall-session durations. The mesh-demo cache currently selects Debug and enables its development controls, which records configuration context rather than proving the historical run's build type. Warm-up, camera route, edit sequence, scene evolution and the location of the maximum were not recorded.

The final represented-block/triangle counts are 59/408, 42/340 and 53/336. These differ from the 27/156 initial fixture and from one another, so the runs do not share a controlled geometry workload. The summary keeps the last sampled frame's submission counters, not the number of edits, all occupied cells or a session-wide geometry average. Thirteen draws and four line vertices indicate only the crosshair was submitted in that last frame, not that no outline appeared earlier.

All three rounded averages are near 60 FPS, while the maxima show longer individual active intervals. These summaries do not establish uniform frame pacing, measure GPU throughput, isolate mesh-rebuild cost or rank Debug against Release. A final sample count above 3,000 does not locate or explain a peak. Comparable baseline captures require a fresh unchanged fixture; edited scenarios require separate captures with a specified edit sequence.

### CPU player-volume and collision-query checkpoint observations

These checkpoint 3.22 summaries were recorded after the tests passed, all with the window maximized. Actual framebuffer dimensions, warm-up, camera route and edit sequence were not recorded. The current source requests swap interval 1; actual driver presentation behavior was not measured. The collision APIs are not called from the game loop yet, so these are edited-scene runtime observations rather than timings of collision queries.

Debug:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 77.46 ms | blocks 49 | draws 13 | tris 332 | line verts 4 | samples 9195
```

Release:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 54.09 ms | blocks 49 | draws 14 | tris 332 | line verts 28 | samples 2654
```

mesh-demo:

```text
Voxel Lab | 59.9 FPS | avg 16.68 ms | max 81.46 ms | blocks 49 | draws 14 | tris 332 | line verts 28 | samples 2434
```

| Profile | FPS | Mean interval | Maximum interval | Samples | Last draws / line vertices | Estimated sampled active time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Debug | 60.0 | 16.67 ms | 77.46 ms | 9,195 | 13 / 4 | 153.28 s |
| Release | 60.0 | 16.67 ms | 54.09 ms | 2,654 | 14 / 28 | 44.24 s |
| mesh-demo | 59.9 | 16.68 ms | 81.46 ms | 2,434 | 14 / 28 | 40.60 s |

Estimated times use the rounded mean and sample count, not measured wall-session duration. The mesh-demo cache currently selects Debug with development controls enabled; the summary's profile name is not independent verification of that historical build configuration.

All three last sampled frames have 49 represented blocks and 332 triangles, rather than the initial fixture's 27/156. Equal geometry totals do not establish the same arrangement, camera route or complete session workload. Debug's final frame has only the crosshair (13 draws/four line vertices); Release and demo also have an exterior outline (14/28). Those fields describe the last sample, not outline use throughout the session or an average geometry load.

The rounded means are near 60 FPS, with longer individual intervals reflected in the maxima. Debug spans about 153 seconds of sampled active time, while the other captures span about 44 and 41 seconds. These different durations and unrecorded workloads do not support a throughput ranking or identify a cause for the maxima. A final count above or below 3,000 does not locate the peak. An unchanged baseline and a documented edit sequence remain separate future capture workloads; collision-query cost needs its own measurement scope.

### Checkpoint 3.23: colliding flight and body-aware placement

The three runs below were recorded after checkpoint acceptance, all with the window maximized. Actual framebuffer dimensions, warm-up, camera route, edit sequence and peak sample indices were not recorded. The source requests swap interval 1; actual driver presentation behavior was not measured. Unlike checkpoint 3.22, body collision queries now participate in runtime movement. These summaries measure overall cadence rather than isolated controller cost.

Source baseline: [checkpoint 3.23, 1b3aeee](https://github.com/Vallemoss/voxel-lab/tree/1b3aeee166da6fd7305a2c97fd2d91ae4dd097dc). This association verifies the accepted source snapshot against the committed files; it is not a binary fingerprint of the historical runs.

Debug:

```text
Voxel Lab | 60.0 FPS | avg 16.68 ms | max 96.39 ms | blocks 41 | draws 14 | tris 204 | line verts 28 | samples 2159
```

Release:

```text
Voxel Lab | 60.0 FPS | avg 16.66 ms | max 47.24 ms | blocks 41 | draws 14 | tris 204 | line verts 28 | samples 2341
```

mesh-demo:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 52.35 ms | blocks 41 | draws 14 | tris 204 | line verts 28 | samples 1880
```

| Profile | FPS | Mean interval | Maximum interval | Samples | Estimated sampled active time |
| --- | ---: | ---: | ---: | ---: | ---: |
| Debug | 60.0 | 16.68 ms | 96.39 ms | 2,159 | 36.01 s |
| Release | 60.0 | 16.66 ms | 47.24 ms | 2,341 | 39.00 s |
| mesh-demo | 60.0 | 16.67 ms | 52.35 ms | 1,880 | 31.34 s |

The time estimates multiply sample count by the rounded mean; they are not measured wall-session durations. The current mesh-demo cache is Debug with development controls enabled, which supplies configuration context without independently establishing the historical run's build type.

All three final samples contain 41 represented blocks, 14 draws, 204 triangles and 28 line vertices. These describe edited scenes with an exterior outline and crosshair in the last sampled frame, compared with the unchanged fixture's 27 represented blocks and 156 triangles. Equal final counters do not establish identical block arrangements, camera routes, collision-query counts or complete-session workloads.

Rounded means remain near 60 FPS; individual intervals reach 96.39, 47.24 and 52.35 ms. These maxima do not identify their cause or support a Debug/Release throughput ranking. None of these runs exceeds 3,000 samples, yet each has a longer maximum interval; the final sample count does not locate a peak. Controlled baseline/edit sequences and separate collision timing remain future measurement work.

### Checkpoint 3.24: gravity, grounded jumps and the player arena

The three runs below were recorded after checkpoint acceptance. All windows were maximized, as separately confirmed. Actual framebuffer dimensions, warm-up, camera route, edit sequence and peak sample indices were not recorded. The source requests swap interval 1; the capture-specific VSync state and actual driver presentation behavior were not separately confirmed.

Source baseline: [checkpoint 3.24, 1c2ff90](https://github.com/Vallemoss/voxel-lab/tree/1c2ff9034855a2d9c2e4a3e7005823a358b3187f). This associates the accepted source snapshot with committed files, not a fingerprint of the historical executables. The intact new arena has 1,055 represented blocks, 4,540 submitted triangles and 12 indexed world draws before line passes. It replaces the earlier 27/156 runtime workload; the original CPU fixture is preserved separately.

Debug:

```text
Voxel Lab | 59.9 FPS | avg 16.68 ms | max 118.04 ms | blocks 1077 | draws 13 | tris 4660 | line verts 4 | samples 3787
```

Release:

```text
Voxel Lab | 59.9 FPS | avg 16.68 ms | max 103.82 ms | blocks 1055 | draws 13 | tris 4628 | line verts 4 | samples 3518
```

mesh-demo:

```text
Voxel Lab | 59.9 FPS | avg 16.70 ms | max 69.62 ms | blocks 1056 | draws 13 | tris 4520 | line verts 4 | samples 2651
```

| Profile | FPS | Mean interval | Maximum interval | Samples | Last represented blocks / triangles | Estimated sampled active time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Debug | 59.9 | 16.68 ms | 118.04 ms | 3,787 | 1,077 / 4,660 | 63.17 s |
| Release | 59.9 | 16.68 ms | 103.82 ms | 3,518 | 1,055 / 4,628 | 58.68 s |
| mesh-demo | 59.9 | 16.70 ms | 69.62 ms | 2,651 | 1,056 / 4,520 | 44.27 s |

Estimated active times use sample count multiplied by the rounded mean, not measured wall-session duration. The current mesh-demo cache selects Debug with development controls enabled; that supplies configuration context without independently proving the historical executable configuration.

The final counters differ from the intact arena: Debug has 1,077/4,660 represented blocks/triangles; Release has 1,055/4,628; demo has 1,056/4,520. In particular, Release's baseline-sized block count does not establish an unchanged scene because its triangle count differs. Edit history and arrangements were not supplied, so these captures are not labeled clean-fixture measurements. Equal counts would not by themselves establish an identical full-session workload either.

All final frames have 13 draws and four line vertices: the crosshair was submitted without an outline in the last sampled frame. This does not describe outline use throughout each session. Back-face culling changes rasterization work rather than these submission counters. The larger arena, differing final geometry and unrecorded movement/edit routes prevent attributing timing differences solely to gravity, collision or culling, or ranking Debug against Release.

Rounded means remain near 60 FPS, while maxima reach 118.04, 103.82 and 69.62 ms. Final sample totals do not locate the maxima or explain them; the demo also has a longer interval below 3,000 samples. Physics accepts limited active time, but cadence statistics remain uncapped. A maximum cadence interval cannot reconstruct the simulation's discarded-time field because the timing scopes differ. An unchanged arena baseline and a separate documented edit/movement workload remain necessary for controlled comparisons.

### Checkpoint 3.25: safe visual interpolation and matching view rays

All three captures used maximized windows and VSync ON, as reported. Interpolation was enabled with momentary OFF tests; the placement and duration of those checks within each capture were not recorded. The third profile was confirmed as mesh-demo after initially being labeled mesh-data. Actual framebuffer dimensions, warm-up, camera route, edit sequence and peak sample indices were not supplied. Driver presentation behavior was not measured independently.

Source baseline: [checkpoint 3.25, ade91ef](https://github.com/Vallemoss/voxel-lab/tree/ade91ef00685b5544af55d30a856ddb8436f7708). This associates the accepted source snapshot with committed files, not a fingerprint of the historical executables. The intact arena remains 1,055 represented blocks and 4,540 submitted triangles.

Debug:

```text
Voxel Lab | 60.0 FPS | avg 16.68 ms | max 90.18 ms | blocks 1024 | draws 13 | tris 4352 | line verts 4 | samples 2488
```

Release:

```text
Voxel Lab | 60.1 FPS | avg 16.64 ms | max 88.19 ms | blocks 1024 | draws 13 | tris 4352 | line verts 4 | samples 2202
```

mesh-demo:

```text
Voxel Lab | 60.1 FPS | avg 16.64 ms | max 75.79 ms | blocks 1024 | draws 14 | tris 4352 | line verts 28 | samples 2055
```

| Profile | FPS | Mean interval | Maximum interval | Samples | Last draws / line vertices | Estimated sampled active time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Debug | 60.0 | 16.68 ms | 90.18 ms | 2,488 | 13 / 4 | 41.50 s |
| Release | 60.1 | 16.64 ms | 88.19 ms | 2,202 | 13 / 4 | 36.64 s |
| mesh-demo | 60.1 | 16.64 ms | 75.79 ms | 2,055 | 14 / 28 | 34.20 s |

Estimated active times multiply sample count by the rounded mean; they are not measured wall-session durations. The current mesh-demo cache selects Debug with development controls enabled, supplying configuration context without independently proving the historical executable configuration.

Each final frame has 1,024 represented blocks and 4,352 triangles, differing from the intact arena's 1,055/4,540. The totals are compatible with a complete 32 × 32 single-layer floor, but the arrangement/materials were not explicitly confirmed. Equal totals do not establish identical geometry, camera routes, edit histories or whole-session workloads. These captures are not labeled untouched-arena measurements.

Debug and Release end with 13 draws/four line vertices, indicating only the crosshair in their last sampled frame. Demo ends with 14/28, also submitting an exterior outline. These counters describe final frames rather than outline use throughout the sessions. Neither the difference nor the similar geometry totals isolate interpolation cost.

The rounded averages remain near the requested synchronized cadence, while maxima reach 90.18, 88.19 and 75.79 ms. Aggregate summaries do not identify a peak's location or cause, prove uniform frame pacing, quantify visual smoothness or establish a throughput ranking. No capture exceeds 3,000 samples, and all retain longer individual intervals. Without mode segmentation, these observations do not establish an ON-only baseline or an ON/OFF comparison. Controlled captures require separate stable-mode sessions, matching geometry/routes and actual framebuffer dimensions; the presentation layer's additional queries and nominal one-tick delay have distinct measurement scopes.

### Checkpoint 3.26: controlled render captures and tight mesh bounds

All four captures are **Release**. The original chat called the overview pair Debug and the away pair Release; local metadata and a follow-up confirmation establish that these labels describe the camera cases instead. The window and framebuffer were 960 × 540 in every report. Each completed capture used a two-second warmup target and a ten-second sampled-duration target. overview and away share render-space eye (32,36,40), with opposite look directions; physics, gameplay edits and ray selection are excluded.

Accepted source baseline: [checkpoint 3.26, 798cb9c](https://github.com/Vallemoss/voxel-lab/tree/798cb9c62230224d205b794d010420c62fcdb856). The reports themselves retain source_revision_at_configure=ade91ef00685b5544af55d30a856ddb8436f7708 and source_tree_at_configure=dirty. This records configuration-time context during implementation; the later source link associates checked accepted files and does not prove historical executable identity.

Release / overview / requested swap 1:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 16.92 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | samples 600
```

Release / overview / requested swap 0:

```text
Voxel Lab | 4471.9 FPS | avg 0.22 ms | max 1.17 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | samples 44720
```

Release / away / requested swap 1:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 17.25 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | samples 600
```

Release / away / requested swap 0:

```text
Voxel Lab | 4447.9 FPS | avg 0.22 ms | max 1.21 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | samples 44480
```

| Case | Requested swap | FPS | Mean interval | Maximum interval | Samples | Sampled duration | Peak sample (zero-based) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| overview | 1 | 60.0 | 16.66838 ms | 16.92380 ms | 600 | 10.001026 s | 418 |
| overview | 0 | 4471.9 | 0.22362 ms | 1.17320 ms | 44,720 | 10.000172 s | 38,894 |
| away | 1 | 60.0 | 16.66835 ms | 17.25180 ms | 600 | 10.001009 s | 366 |
| away | 0 | 4447.9 | 0.22482 ms | 1.20920 ms | 44,480 | 10.000194 s | 20,302 |

All CSVs were reconciled against their summaries: row counts, summed interval durations, maximum intervals and constant per-frame counters agree. Every sample submits 1,055 represented blocks, 13 draws, 4,540 triangles and four line vertices. The local frames.csv and summary.txt artifacts are preserved; their machine-specific paths and checksums remain in the private measurement record rather than the public Wiki.

GL identification from the reports: NVIDIA Corporation; NVIDIA GeForce RTX 2060/PCIe/SSE2; 3.3.0 NVIDIA 621.47. A GL renderer string identifies the reported graphics context, not complete CPU/system hardware or independent driver behavior.

Requested swap 1 runs average near 60 FPS; requested swap 0 runs average about 4,450 FPS. These are return-to-return application cadence measurements in this small static workload, not isolated GPU durations, normal gameplay throughput or a Minecraft comparison. Driver presentation overrides were not independently measured. Similar overview/away throughput does not establish a bottleneck or optimization gain, and one capture per case/setting is insufficient for a reliable ranking.

The CSV now locates the sample containing each maximum; its timing alone does not identify a scheduling, driver, presentation or hardware cause. These shorter controlled runs exclude physics, edits and routes present in older interactive summaries, so their smaller maxima are not evidence that previous spikes were fixed. No frustum culling has been applied: away still sends the world meshes even though its visible image contains only the background and crosshair. Future frustum work must preserve visible geometry and repeat the same protocol before performance conclusions.

### Checkpoint 3.27: conservative frustum culling and same-executable controls

Eight completed version-2 reports cover Release overview/away, frustum on/off and requested swap intervals 1/0. Every window/framebuffer is 960 × 540; the arena, fixed camera cases, two-second warmup target and ten-second sampled target are unchanged. Back-face culling remains enabled in both frustum modes. Every CSV was checked against its summary for row count, duration, mean/FPS/maximum and constant expected geometry/decision counters.

Accepted source: [checkpoint 3.27, c21bb4d](https://github.com/Vallemoss/voxel-lab/tree/c21bb4d2a2921bfe65341b6705d9acfe9c65fe6f). Reports retain source_revision_at_configure=798cb9c62230224d205b794d010420c62fcdb856 and source_tree_at_configure=dirty. This is expected pre-commit implementation context. Before 3.27, four additional 3.26 reruns were separately verified with 798cb9c/clean metadata and retained locally; those are not the runs in this table. The final accepted main call explicitly passes its existing default BenchmarkPlan after these captures to address an editor diagnostic. Settings are unchanged, but the accepted commit link is not a historical executable fingerprint.

| Case | Frustum | Requested swap | FPS | Mean interval | Maximum interval | Samples | Sampled duration | Peak sample (zero-based) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| overview | on | 1 | 60.0 | 16.66839 ms | 16.98240 ms | 600 | 10.001035 s | 176 |
| overview | off | 1 | 60.0 | 16.66848 ms | 17.01110 ms | 600 | 10.001089 s | 219 |
| overview | on | 0 | 4486.7 | 0.22288 ms | 1.35110 ms | 44,867 | 10.000006 s | 16,087 |
| overview | off | 0 | 4498.6 | 0.22229 ms | 1.06910 ms | 44,987 | 10.000173 s | 20,259 |
| away | on | 1 | 60.0 | 16.66850 ms | 16.90280 ms | 600 | 10.001100 s | 180 |
| away | off | 1 | 60.0 | 16.66817 ms | 16.91430 ms | 600 | 10.000903 s | 499 |
| away | on | 0 | 4664.6 | 0.21438 ms | 1.23080 ms | 46,646 | 10.000011 s | 18,420 |
| away | off | 0 | 4429.4 | 0.22577 ms | 1.33880 ms | 44,294 | 10.000069 s | 39,053 |

| Workload | Blocks / draws / triangles / line vertices | Meshes considered / submitted / culled |
| --- | --- | --- |
| overview on/off; away off | 1055 / 13 / 4540 / 4 | 4 / 4 / 0 |
| away on | 0 / 1 / 0 / 4 | 4 / 0 / 4 |

All samples, not just final frames, match the table. The four meshes remain resident; rejection changes submissions rather than World contents or GPU resource ownership. The unchanged away image is background/crosshair in both modes. Visual correctness is supported by the owner's passed acceptance tests; numeric counters alone do not prove image equivalence.

With requested swap 0, overview reports 4486.7 FPS enabled versus 4498.6 disabled, and away reports 4664.6 enabled versus 4429.4 disabled. Those are observations from one run per combination, not a reliable general gain or regression estimate. Overview avoids no draws while adding classification; away removes twelve indexed draws and all submitted world triangles in this small fixture. Repeat matched trials and larger documented workloads before a throughput ranking or bottleneck conclusion. Requested swap 1 stays near 60 FPS without isolating a resource saving. Driver overrides, GPU duration, utilization and physical display timestamps were not measured.

The maximum's sample index is now available, but its cause remains unknown. Prior long interactive sessions and these short static render-only captures have different scopes and durations, so smaller maxima do not establish that earlier spikes were fixed. Local raw files and checksums are preserved privately; benchmark-results remains Git-ignored.

Raw formatted summaries:

overview / frustum on / requested swap 1:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 16.98 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | meshes 4/4 | culled 0 | samples 600
```

overview / frustum off / requested swap 1:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 17.01 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | meshes 4/4 | culled 0 | samples 600
```

overview / frustum on / requested swap 0:

```text
Voxel Lab | 4486.7 FPS | avg 0.22 ms | max 1.35 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | meshes 4/4 | culled 0 | samples 44867
```

overview / frustum off / requested swap 0:

```text
Voxel Lab | 4498.6 FPS | avg 0.22 ms | max 1.07 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | meshes 4/4 | culled 0 | samples 44987
```

away / frustum on / requested swap 1:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 16.90 ms | blocks 0 | draws 1 | tris 0 | line verts 4 | meshes 0/4 | culled 4 | samples 600
```

away / frustum off / requested swap 1:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 16.91 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | meshes 4/4 | culled 0 | samples 600
```

away / frustum on / requested swap 0:

```text
Voxel Lab | 4664.6 FPS | avg 0.21 ms | max 1.23 ms | blocks 0 | draws 1 | tris 0 | line verts 4 | meshes 0/4 | culled 4 | samples 46646
```

away / frustum off / requested swap 0:

```text
Voxel Lab | 4429.4 FPS | avg 0.23 ms | max 1.34 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | meshes 4/4 | culled 0 | samples 44294
```

### Checkpoint 3.28: deterministic 8/64-mesh workloads

Ten completed version-2 captures cover two legacy arena regressions and eight synthetic workload/camera/frustum combinations. All are Release at 960 × 540 window/framebuffer. Arena requested swap 1; islands8/islands64 requested swap 0. The two-second warmup target, ten-second sampled target, driver/context identification and raw cadence protocol are retained. Back-face culling remains enabled in both frustum modes.

Accepted source: [checkpoint 3.28, d85a7bd](https://github.com/Vallemoss/voxel-lab/tree/d85a7bd08a46e4615974556e4cab868edf78d126). Reports retain source_revision_at_configure=c21bb4d2a2921bfe65341b6705d9acfe9c65fe6f and source_tree_at_configure=dirty, representing implementation-time configuration. The accepted source link checks committed file identity but does not independently prove the historical executable. Raw reports are preserved without replacing their context.

| Workload | Case | Frustum | Requested swap | FPS | Mean interval | Maximum interval | Samples | Sampled duration | Peak sample (zero-based) |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| arena | overview | on | 1 | 60.0 | 16.66837 ms | 17.01500 ms | 600 | 10.001021 s | 542 |
| arena | away | on | 1 | 60.0 | 16.66831 ms | 16.84220 ms | 600 | 10.000988 s | 58 |
| islands8 | overview | on | 0 | 4355.1 | 0.22962 ms | 1.43180 ms | 43,551 | 10.000014 s | 5,844 |
| islands8 | overview | off | 0 | 4359.9 | 0.22936 ms | 1.26920 ms | 43,600 | 10.000200 s | 43,442 |
| islands8 | away | on | 0 | 4533.3 | 0.22059 ms | 1.33800 ms | 45,334 | 10.000168 s | 43,695 |
| islands8 | away | off | 0 | 4298.3 | 0.23265 ms | 1.36480 ms | 42,984 | 10.000195 s | 9,302 |
| islands64 | overview | on | 0 | 3302.7 | 0.30278 ms | 1.20500 ms | 33,028 | 10.000204 s | 12,801 |
| islands64 | overview | off | 0 | 3394.7 | 0.29457 ms | 1.09610 ms | 33,948 | 10.000202 s | 17,716 |
| islands64 | away | on | 0 | 4657.6 | 0.21470 ms | 1.50500 ms | 46,576 | 10.000060 s | 17,315 |
| islands64 | away | off | 0 | 3372.6 | 0.29651 ms | 1.35030 ms | 33,726 | 10.000148 s | 7,274 |

Every raw CSV was reconciled for row count, summed duration, mean/FPS/maximum, peak index and constant expected per-frame counters. Each of the following applies to every sample, rather than only the final summary frame:

| Workload/mode | Blocks / draws / triangles / line vertices | Considered / submitted / culled |
| --- | --- | --- |
| arena overview/on | 1055 / 13 / 4540 / 4 | 4 / 4 / 0 |
| arena away/on | 0 / 1 / 0 / 4 | 4 / 0 / 4 |
| islands8 overview on/off; away off | 208 / 25 / 864 / 4 | 8 / 8 / 0 |
| islands8 away on | 0 / 1 / 0 / 4 | 8 / 0 / 8 |
| islands64 overview on/off; away off | 1664 / 193 / 6912 / 4 | 64 / 64 / 0 |
| islands64 away on | 0 / 1 / 0 / 4 | 64 / 0 / 64 |

The synthetic fixtures reserve eight regions/64 chunks each, share their extent, camera/projection and per-mesh geometry, and contain 216/1728 occupied cells versus 208/1664 represented cells. Their cache totals are 1728/13824 vertices and 2592/20736 indices. These contract/cache figures are distinct from process/GPU memory readings. Away/on retains the resident cache and only avoids submission. Numeric correctness does not by itself prove image equivalence; visual acceptance was reported passed separately.

In overview, frustum on/off reports 4355.1/4359.9 FPS for islands8 and 3302.7/3394.7 for islands64. Both modes submit all geometry, so classification adds work without avoiding draws in this view. In away, the respective on/off observations are 4533.3/4298.3 and 4657.6/3372.6 FPS. Enabled away avoids 24 or 192 indexed world draws, leaving only the crosshair. These are observations from one trial per combination, not a reliable general speedup, regression percentage or bottleneck diagnosis.

Scaling islands also changes vertex and fragment work; aggregate swap-return cadence cannot isolate CPU submission, GPU duration or presentation waits. Arena's camera, geometry and synchronized request differ from the new profiles, so its near-60 FPS results are regression checks rather than direct scaling comparisons. Peak sample locations are retained, but spike causes remain unknown. Historical interactive sessions have different workloads/durations and cannot establish that earlier spikes were fixed. Full local CSVs, summary metadata and checksums are archived privately; machine paths and full raw files are not published automatically.

Raw formatted summaries:

arena / overview / frustum on / requested swap 1:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 17.02 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | meshes 4/4 | culled 0 | samples 600
```

arena / away / frustum on / requested swap 1:

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 16.84 ms | blocks 0 | draws 1 | tris 0 | line verts 4 | meshes 0/4 | culled 4 | samples 600
```

islands8 / overview / frustum on / requested swap 0:

```text
Voxel Lab | 4355.1 FPS | avg 0.23 ms | max 1.43 ms | blocks 208 | draws 25 | tris 864 | line verts 4 | meshes 8/8 | culled 0 | samples 43551
```

islands8 / overview / frustum off / requested swap 0:

```text
Voxel Lab | 4359.9 FPS | avg 0.23 ms | max 1.27 ms | blocks 208 | draws 25 | tris 864 | line verts 4 | meshes 8/8 | culled 0 | samples 43600
```

islands8 / away / frustum on / requested swap 0:

```text
Voxel Lab | 4533.3 FPS | avg 0.22 ms | max 1.34 ms | blocks 0 | draws 1 | tris 0 | line verts 4 | meshes 0/8 | culled 8 | samples 45334
```

islands8 / away / frustum off / requested swap 0:

```text
Voxel Lab | 4298.3 FPS | avg 0.23 ms | max 1.36 ms | blocks 208 | draws 25 | tris 864 | line verts 4 | meshes 8/8 | culled 0 | samples 42984
```

islands64 / overview / frustum on / requested swap 0:

```text
Voxel Lab | 3302.7 FPS | avg 0.30 ms | max 1.20 ms | blocks 1664 | draws 193 | tris 6912 | line verts 4 | meshes 64/64 | culled 0 | samples 33028
```

islands64 / overview / frustum off / requested swap 0:

```text
Voxel Lab | 3394.7 FPS | avg 0.29 ms | max 1.10 ms | blocks 1664 | draws 193 | tris 6912 | line verts 4 | meshes 64/64 | culled 0 | samples 33948
```

islands64 / away / frustum on / requested swap 0:

```text
Voxel Lab | 4657.6 FPS | avg 0.21 ms | max 1.50 ms | blocks 0 | draws 1 | tris 0 | line verts 4 | meshes 0/64 | culled 64 | samples 46576
```

islands64 / away / frustum off / requested swap 0:

```text
Voxel Lab | 3372.6 FPS | avg 0.30 ms | max 1.35 ms | blocks 1664 | draws 193 | tris 6912 | line verts 4 | meshes 64/64 | culled 0 | samples 33726
```
