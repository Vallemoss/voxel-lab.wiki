# Benchmark: Checkpoint 3.30

[Dashboard](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History) · [Environment](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Environment) · [Scope definitions](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics).

Nineteen completed version-4 Release captures at 960 × 540, requested swap 0. Eighteen form three rounds of six islands64 profiles; round two reverses the fixed order. Each process has a two-second measured warmup target and ten-second sampled target. A separate combined host/GPU capture is excluded from repeated-profile statistics. Source: [9c22051](https://github.com/Vallemoss/voxel-lab/tree/9c22051f0077d487c3a7f9e7fb0371dfec4f13db). Original configure-time reports retain bee59b7/dirty; this accepted-source link is not a historical binary fingerprint.

## Repeated-profile results

Values below summarize the means of three separate process runs, not pooled frame rows. Ranges are observed minimum–maximum, not confidence intervals.

| Camera | Frustum | Host timing | Runs | Median cadence ms | Cadence range ms | Median host draw ms | Host draw range ms |
| --- | --- | --- | ---: | ---: | --- | ---: | --- |
| overview | on | off | 3 | 0.300076 | 0.290768–0.301043 | unavailable | unavailable |
| overview | on | on | 3 | 0.295913 | 0.295520–0.303828 | 0.012729 | 0.012711–0.013002 |
| overview | off | off | 3 | 0.301442 | 0.298957–0.313814 | unavailable | unavailable |
| overview | off | on | 3 | 0.298544 | 0.297151–0.301679 | 0.007645 | 0.007609–0.007692 |
| away | on | on | 3 | 0.219947 | 0.219435–0.222752 | 0.007876 | 0.007855–0.007903 |
| away | off | on | 3 | 0.299564 | 0.297795–0.300409 | 0.007444 | 0.007301–0.007646 |

Overview submits all 64 meshes in both frustum modes. Its host wall-time median is about 0.012729 ms with classification enabled and 0.007645 ms disabled. Away/on submits only the crosshair and has a cadence median of 0.219947 ms versus 0.299564 ms for away/off. These observations describe this synthetic workload; they neither identify a general CPU/GPU bottleneck nor predict generated-terrain performance. Host-on/off cadence differences change sign across rounds, so they do not establish a reliable instrumentation speedup or overhead estimate.

## Paired cadence differences

Each entry is A minus B within the same round, in milliseconds. Negative means a shorter observed interval for A; it is not causal proof.

| Comparison | Round 1 | Round 2 | Round 3 |
| --- | ---: | ---: | ---: |
| Host instrumentation / overview / frustum on | +0.005144 | -0.004556 | +0.002785 |
| Host instrumentation / overview / frustum off | -0.004291 | +0.002722 | -0.015270 |
| Frustum / overview / host on | -0.001239 | -0.006160 | +0.005283 |
| Frustum / away / host on | -0.080462 | -0.075043 | -0.080129 |

## Combined-timer compatibility

The separate overview/on capture contains 34,150 cadence/host/GPU rows. Host mean/max: 0.012667245/0.294100000 ms. GPU ready-only mean/max: 0.024795191/0.066912000 ms, coverage 100.0%. The GPU interval includes host timestamp calls and cannot be treated as an unchanged GPU-only scope. Missing GPU rows would remain explicit; full coverage here is an observation, not a requirement.

## Validation and geometry

All full raw streams reconcile for schema, row count, sequential indices, finite durations, cadence sum/FPS/mean/maximum, host statistics and constant expected counters. GPU status/coverage/aggregates also reconcile in the combined capture. Settings and collection order match the documented protocol. Data/interactive acceptance checks passed; no elapsed-time threshold is an acceptance condition.

| Profile | Blocks / draws / triangles / line vertices | Considered / submitted / culled |
| --- | --- | --- |
| Overview on/off and away off | 1664 / 193 / 6912 / 4 | 64 / 64 / 0 |
| Away on | 0 / 1 / 0 / 4 | 64 / 0 / 64 |

All 64 meshes remain resident. The world has 1728 occupied cells versus 1664 represented cells; its cache contains 13824 vertices and 20736 indices. These are counts, not process/GPU memory measurements. Host elapsed time includes possible waits and preemption; it is neither exclusive CPU execution nor utilization. Cadence, host and GPU scopes overlap and must not be added as independent phases or subtracted to derive CPU time.

The small, nonrandomized repeated series does not prove thermal stabilization, a universal speedup, spike causes or a complete bottleneck diagnosis. It does provide usable regression controls. Development now moves to deterministic terrain; generation, meshing and gameplay will need representative measurements once integrated.

[Portable report metadata, per-run statistics, order and checksums](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/benchmarks/checkpoint-3-30.json) retain exact values. Full raw streams remain private/local. Older records are unchanged.

<details>
<summary>Individual completed runs</summary>

| Order | Round | Camera / frustum / host / GPU | Mean cadence ms | Max cadence ms | Samples | Sampled seconds | Peak index |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 1 | overview / on / off / off | 0.290768110 | 1.104900000 | 34,393 | 10.000387600 | 22,379 |
| 2 | 1 | overview / on / on / off | 0.295912564 | 1.312200000 | 33,794 | 10.000069200 | 24,921 |
| 3 | 1 | overview / off / off / off | 0.301442144 | 1.310300000 | 33,174 | 10.000041700 | 5,799 |
| 4 | 1 | overview / off / on / off | 0.297151120 | 1.172300000 | 33,654 | 10.000323800 | 19,121 |
| 5 | 1 | away / on / on / off | 0.219946949 | 1.330800000 | 45,466 | 10.000108000 | 35,262 |
| 6 | 1 | away / off / on / off | 0.300409057 | 1.774100000 | 33,288 | 10.000016700 | 7,514 |
| 7 | 2 | away / off / on / off | 0.297795039 | 1.338700000 | 33,581 | 10.000255200 | 5,872 |
| 8 | 2 | away / on / on / off | 0.222751593 | 1.596600000 | 44,894 | 10.000210000 | 6,739 |
| 9 | 2 | overview / off / on / off | 0.301679401 | 1.245500000 | 33,148 | 10.000068800 | 5,876 |
| 10 | 2 | overview / off / off / off | 0.298957280 | 1.301800000 | 33,450 | 10.000121000 | 5,475 |
| 11 | 2 | overview / on / on / off | 0.295519838 | 1.408700000 | 33,839 | 10.000095800 | 5,828 |
| 12 | 2 | overview / on / off / off | 0.300076216 | 1.281900000 | 33,325 | 10.000039900 | 5,211 |
| 13 | 3 | overview / on / off / off | 0.301042778 | 1.273800000 | 33,218 | 10.000039000 | 5,955 |
| 14 | 3 | overview / on / on / off | 0.303827706 | 1.405500000 | 32,914 | 10.000185100 | 5,621 |
| 15 | 3 | overview / off / off / off | 0.313814335 | 1.359000000 | 31,867 | 10.000321400 | 24,604 |
| 16 | 3 | overview / off / on / off | 0.298544465 | 1.339100000 | 33,496 | 10.000045400 | 5,923 |
| 17 | 3 | away / on / on / off | 0.219435039 | 1.476300000 | 45,572 | 10.000093600 | 35,085 |
| 18 | 3 | away / off / on / off | 0.299563810 | 1.338800000 | 33,382 | 10.000039100 | 5,360 |
| compatibility | — | overview / on / on / on | 0.292828867 | 1.107400000 | 34,150 | 10.000105800 | 22,492 |

</details>
