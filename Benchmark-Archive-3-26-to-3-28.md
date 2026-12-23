# Benchmark Archive: 3.26–3.28

[Dashboard](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History) · [Interactive observations: 3.15–3.25](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Archive-3-15-to-3-25).

The following historical text is preserved verbatim. Report metadata remains unchanged.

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
