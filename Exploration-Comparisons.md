# Exploration comparisons

**Checkpoints 3.39 and 3.51** on the [reference PC](Benchmark-Environment). Three clean Release launches per route and revision, hidden at 960x540. No overlay. Each frame advances a fixed simulation step. These results describe the test machine and workload. The desktop was not isolated. The two routes have different terrain and swap settings and should be read separately.

Each pair of bars has its own zero-based scale. The [complete tables](Mesh-Performance) include per-run ranges, the worker experiment and the panel cost. The data files preserve the revision, settings, transitions and peak frames.

| Series | Before | After |
|---|---|---|
| Hills | [3.39](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/exploration-3-39-hills.json) | [3.51, walks](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-51.json) |
| Flat | [3.39](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/exploration-3-39-flat-paced.json) | [3.51, flat](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-51.json) |

The charts use the medians of the three run summaries. An improvement in P99 can coexist with a longer isolated pause. The tables show the worst frame in each run, in milliseconds. **Other** includes polling, sampling and work outside the named scopes. A long swap call does not by itself establish the underlying cause.

## Hills with jumps and retained edits, interval 0

![Paired medians for Hills with jumps and retained edits, interval 0](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/stream-hills-39-51.svg)

<details>
<summary>Exact table and run ranges</summary>

fe81d5df (3 runs) vs 79fd9f93 (3 runs)
hills_jump_edits_x144_return_v1, Release, 960x540, interval 0, hidden=1
NVIDIA GeForce RTX 2060/PCIe/SSE2. Median [min, max] across runs. Positive change means a larger value.
Versions differ. Rebuild counts are excluded because air accounting changed.

| Metric | Before | After | Change |
|---|---:|---:|---:|
| CPU mesh ms per route | 178.775 [173.930, 231.535] | 14.877 [14.611, 15.237] | -91.7% |
| Upload host ms per route | 9.700 [8.205, 21.044] | 7.505 [7.451, 7.925] | -22.6% |
| Transition updates | 374.000 [374.000, 374.000] | 262.000 [262.000, 262.000] | -29.9% |
| Median transition ms | 50.455 [46.338, 52.677] | 18.094 [17.931, 18.896] | -64.1% |
| Frame P99 ms | 2.308 [2.204, 2.867] | 1.116 [0.800, 1.162] | -51.7% |
| Longest frame ms | 5.389 [3.521, 34.955] | 41.447 [1.792, 53.335] | +669.1% |
| FPS | 2042.711 [1806.827, 2054.277] | 2165.461 [2110.539, 2384.874] | +6.0% |

</details>

### 3.39 peak intervals (ms)

| Run | Sample | Frame ms | Physics | Loading | Draw | Swap | Other |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 361 | 5.3891 | 0.0042 | 4.4983 | 0.1129 | 0.7674 | 0.0063 |
| 2 | 1041 | 34.9549 | 0.0089 | 25.5049 | 1.1216 | 8.3112 | 0.0083 |
| 3 | 2406 | 3.5205 | 0.0064 | 2.0620 | 0.1347 | 1.3091 | 0.0083 |

### 3.51 peak intervals (ms)

| Run | Sample | Frame ms | Physics | Loading | Draw | Swap | Other |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1338 | 53.3347 | 0.0073 | 0.0004 | 0.0922 | 53.2303 | 0.0045 |
| 2 | 1721 | 1.7916 | 0.0038 | 1.1854 | 0.0839 | 0.5137 | 0.0048 |
| 3 | 5442 | 41.4469 | 0.0042 | 0.0002 | 0.0479 | 41.3927 | 0.0019 |

## Flat terrain, interval 1 requested

![Paired medians for Flat terrain, interval 1 requested](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/stream-flat-paced-39-51.svg)

<details>
<summary>Exact table and run ranges</summary>

fe81d5df (3 runs) vs 79fd9f93 (3 runs)
flat_x144_return_v1, Release, 960x540, interval 1, hidden=1
NVIDIA GeForce RTX 2060/PCIe/SSE2. Median [min, max] across runs. Positive change means a larger value.
Versions differ. Rebuild counts are excluded because air accounting changed.

| Metric | Before | After | Change |
|---|---:|---:|---:|
| CPU mesh ms per route | 93.530 [90.769, 113.177] | 9.692 [7.562, 10.468] | -89.6% |
| Upload host ms per route | 25.353 [18.664, 28.248] | 15.637 [13.565, 33.079] | -38.3% |
| Transition updates | 372.000 [372.000, 372.000] | 204.000 [204.000, 204.000] | -45.2% |
| Median transition ms | 775.327 [774.975, 776.316] | 424.845 [422.314, 425.154] | -45.2% |
| Frame P99 ms | 19.374 [19.327, 19.705] | 18.388 [16.962, 18.990] | -5.1% |
| Longest frame ms | 62.154 [54.149, 103.304] | 61.526 [49.941, 64.642] | -1.0% |
| FPS | 59.942 [59.849, 59.963] | 59.870 [59.839, 59.953] | -0.1% |

</details>

### 3.39 peak intervals (ms)

| Run | Sample | Frame ms | Physics | Loading | Draw | Swap | Other |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 577 | 62.1536 | 0.0066 | 0.0004 | 0.0124 | 0.0629 | 62.0713 |
| 2 | 1314 | 103.3040 | 0.0167 | 0.0019 | 0.0305 | 0.1324 | 103.1225 |
| 3 | 2675 | 54.1492 | 0.0131 | 0.0007 | 0.0344 | 0.0581 | 54.0429 |

### 3.51 peak intervals (ms)

| Run | Sample | Frame ms | Physics | Loading | Draw | Swap | Other |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 4713 | 49.9414 | 0.0081 | 0.0008 | 0.0119 | 0.1049 | 49.8157 |
| 2 | 5013 | 61.5265 | 0.0086 | 0.0004 | 0.0128 | 0.0796 | 61.4251 |
| 3 | 5650 | 64.6415 | 0.0084 | 0.0004 | 0.0122 | 0.0686 | 64.5519 |

## Repeat the analysis

Use two verified series produced with the same scenario and settings. Replace the example paths with the corresponding exploration series JSON files. The SVG output must be a new file.

```powershell
python tools/compare_exploration.py benchmark-results/before.json benchmark-results/after.json --peaks
python tools/compare_exploration.py benchmark-results/before.json benchmark-results/after.json --svg benchmark-results/comparison.svg
```

A normal series contains one route. For archived measurements that bundle both routes, the tool selects `walks` by default. Add `--flat` to compare the other route. The CPU figure is a sum of host intervals across a route. Upload payload is vertex and index data, excluding driver bookkeeping. The 251 hills uploads went from 11,676,288 bytes in 3.39 to 3,143,616 bytes in 3.51. The current four-byte vertex assumes axis-aligned full cubes with binary UVs.
