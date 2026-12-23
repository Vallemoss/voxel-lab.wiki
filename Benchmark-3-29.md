# Benchmark: Checkpoint 3.29

[Dashboard](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History) · [Reference PC](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Environment) · [Scopes and protocol](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics).

Nine completed version-3 Release captures; window and framebuffer both 960 × 540. Warmup target 2 seconds; cadence target 10 seconds. One arena overview regression requests swap 1; eight islands64 captures pair GPU timing off/on across both cameras and frustum modes at requested swap 0. No camera, geometry or shader change is introduced by GPU timing.

Accepted source: [bee59b7](https://github.com/Vallemoss/voxel-lab/tree/bee59b7c0971bab2f712005dc8b8daab8e77ed64). Every original report retains configure-time source_revision_at_configure=d85a7bd08a46e4615974556e4cab868edf78d126 and source_tree_at_configure=dirty. The accepted-source association checks committed files; it does not fingerprint the historical executable or relabel a report.

## Cadence results

Means/maxima below are swap-return intervals, including CPU work and presentation waits. GPU statistics use a different scope and appear separately.

| Workload / camera | Frustum | GPU timing | Swap request | FPS | Mean ms | Max ms | Samples | Sampled seconds | Peak sample (0-based) |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| arena / overview | on | off | 1 | 60.0 | 16.668436 | 16.960700 | 600 | 10.001061500 | 265 |
| islands64 / overview | on | off | 0 | 3438.7 | 0.290804 | 1.077300 | 34,388 | 10.000176600 | 20,223 |
| islands64 / overview | on | on | 0 | 3425.0 | 0.291968 | 1.543300 | 34,251 | 10.000179400 | 2,931 |
| islands64 / overview | off | off | 0 | 3382.9 | 0.295607 | 1.047400 | 33,829 | 10.000096500 | 3,474 |
| islands64 / overview | off | on | 0 | 3435.9 | 0.291043 | 1.115300 | 34,360 | 10.000245800 | 1,508 |
| islands64 / away | on | off | 0 | 4698.7 | 0.212823 | 1.218400 | 46,988 | 10.000143900 | 33,503 |
| islands64 / away | on | on | 0 | 4735.2 | 0.211183 | 1.277800 | 47,353 | 10.000130700 | 38,999 |
| islands64 / away | off | off | 0 | 3331.6 | 0.300152 | 1.390800 | 33,317 | 10.000156800 | 7,692 |
| islands64 / away | off | on | 0 | 3426.7 | 0.291822 | 1.429700 | 34,268 | 10.000157200 | 6,812 |

## GPU results

GL_TIME_ELAPSED brackets clear/world/lines in drawFrame, excluding the enclosing swap call. It is not GPU utilization or exclusive busy time. Only ready results enter the mean and maximum; missing values remain missing. All four current runs have full observed coverage.

| Camera / frustum | Ready | Skipped | Unavailable | Coverage | GPU mean ms | GPU max ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| overview / on | 34,251 | 0 | 0 | 100% | 0.025140141 | 0.059392000 |
| overview / off | 34,360 | 0 | 0 | 100% | 0.024764902 | 0.048864000 |
| away / on | 47,353 | 0 | 0 | 100% | 0.004111605 | 0.012288000 |
| away / off | 34,268 | 0 | 0 | 100% | 0.024649529 | 0.170592000 |

Flag-off captures have no GPU file and report unavailable GPU mean/maximum. Flag-on summaries report eight query slots, a 64-bit useful counter and a 0.25-second post-capture drain target. The measured report values, including full mesh bounds and raw-file SHA-256 checksums, are retained in the [portable capture record](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/benchmarks/checkpoint-3-29.json). Local absolute paths and raw full frame streams are not published automatically.

## Geometry and validation

| Profile | Blocks / draws / triangles / line vertices | Considered / submitted / culled |
| --- | --- | --- |
| Arena overview/on, GPU off | 1055 / 13 / 4540 / 4 | 4 / 4 / 0 |
| Islands64 overview on/off or away off, either GPU mode | 1664 / 193 / 6912 / 4 | 64 / 64 / 0 |
| Islands64 away/on, either GPU mode | 0 / 1 / 0 / 4 | 64 / 0 / 64 |

Every cadence row matches these counters. Row counts, sequential indices, positive durations, summed cadence, FPS, means/maxima and peak positions reconcile with summary.txt. GPU rows match accepted cadence indices, status totals, coverage and integer-nanosecond aggregates. The 64 resident meshes, 13824 vertices and 20736 indices remain allocated even when away/on rejects all world submissions. The islands fixture contains 1728 occupied cells versus 1664 represented cells.

## Interpretation

The three full-submission GPU means are about 0.025 ms; away/on records about 0.0041 ms while retaining only the crosshair draw. Timing-on cadence is slightly slower in one pair and faster in others. These are individual observations: instrumentation has cost, and one sequential trial per profile cannot establish a reliable effect size, regression, CPU/GPU bottleneck or thermal stability. No confidence interval is estimated from per-frame rows as if they were independent repeated trials.

Only islands64 flag-off records are used in the 3.28-to-3.29 chart, because workload, camera, frustum, resolution, build, driver and requested swap match. A changed checkpoint and a new instrumentation path remain distinct source contexts. The chart presents evidence, not a general optimization claim. Cadence minus GPU time is not exclusive CPU time. Maxima do not identify causes or prove past spikes were fixed.

<details>
<summary>Original formatted cadence summaries and capture identifiers</summary>

**arena / overview / frustum on / GPU off / swap 1** — `overview-1798007353720-0`

```text
Voxel Lab | 60.0 FPS | avg 16.67 ms | max 16.96 ms | blocks 1055 | draws 13 | tris 4540 | line verts 4 | meshes 4/4 | culled 0 | samples 600
```

**islands64 / overview / frustum on / GPU off / swap 0** — `overview-1798007405678-0`

```text
Voxel Lab | 3438.7 FPS | avg 0.29 ms | max 1.08 ms | blocks 1664 | draws 193 | tris 6912 | line verts 4 | meshes 64/64 | culled 0 | samples 34388
```

**islands64 / overview / frustum on / GPU on / swap 0** — `overview-1798007429747-0`

```text
Voxel Lab | 3425.0 FPS | avg 0.29 ms | max 1.54 ms | blocks 1664 | draws 193 | tris 6912 | line verts 4 | meshes 64/64 | culled 0 | samples 34251
```

**islands64 / overview / frustum off / GPU off / swap 0** — `overview-1798007457748-0`

```text
Voxel Lab | 3382.9 FPS | avg 0.30 ms | max 1.05 ms | blocks 1664 | draws 193 | tris 6912 | line verts 4 | meshes 64/64 | culled 0 | samples 33829
```

**islands64 / overview / frustum off / GPU on / swap 0** — `overview-1798007483088-0`

```text
Voxel Lab | 3435.9 FPS | avg 0.29 ms | max 1.12 ms | blocks 1664 | draws 193 | tris 6912 | line verts 4 | meshes 64/64 | culled 0 | samples 34360
```

**islands64 / away / frustum on / GPU off / swap 0** — `away-1798007506747-0`

```text
Voxel Lab | 4698.7 FPS | avg 0.21 ms | max 1.22 ms | blocks 0 | draws 1 | tris 0 | line verts 4 | meshes 0/64 | culled 64 | samples 46988
```

**islands64 / away / frustum on / GPU on / swap 0** — `away-1798007528924-0`

```text
Voxel Lab | 4735.2 FPS | avg 0.21 ms | max 1.28 ms | blocks 0 | draws 1 | tris 0 | line verts 4 | meshes 0/64 | culled 64 | samples 47353
```

**islands64 / away / frustum off / GPU off / swap 0** — `away-1798007553882-0`

```text
Voxel Lab | 3331.6 FPS | avg 0.30 ms | max 1.39 ms | blocks 1664 | draws 193 | tris 6912 | line verts 4 | meshes 64/64 | culled 0 | samples 33317
```

**islands64 / away / frustum off / GPU on / swap 0** — `away-1798007579915-0`

```text
Voxel Lab | 3426.7 FPS | avg 0.29 ms | max 1.43 ms | blocks 1664 | draws 193 | tris 6912 | line verts 4 | meshes 64/64 | culled 0 | samples 34268
```

</details>
