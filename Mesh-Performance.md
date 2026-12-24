# CPU mesh measurements

Release on the [reference PC](Benchmark-Environment). Build the optional target with `cmake --build build/release --target mesh_benchmark` and run `.\build\release\mesh_benchmark.exe` from the project root. One untimed warm-up round precedes nine timed rounds with rotating scene order. Each value below is the median **ms per batch**, including the creation and destruction of CPU meshes, excluding fixture setup and GPU work. Compare down a column. Raw samples include face counts. Short tests on a shared host can vary.

Hills builds 32 distinct chunks in four default generated regions around the origin. Each synthetic batch rebuilds one chunk 16 times, with empty neighbors. Checker alternates air and dirt for many isolated faces. The surface reference test compares ordered owner positions, materials, directions and missing/boundary counts against global queries across signed regions and coordinate extremes.

Each revision passes the CPU suite in Debug, Release, data-only and mesh-demo plus the OpenGL integration test in Debug and Release. Where listed, walks are separate clean Release launches, hidden at 960x540, hills, swap interval 0. Frame P99 and total CPU mesh spans describe different quantities. The driver and system load can affect both.

| Revision | Hills | Air | Solid | Checker | Samples |
|---|---:|---:|---:|---:|---|
| [3.40](https://github.com/Vallemoss/voxel-lab/tree/2ef3e6306c582f0db5c69c6e42bf2a0149056b12) | 17.47890 | 1.80920 | 17.12060 | 32.16530 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-40.json) |
| [3.41](https://github.com/Vallemoss/voxel-lab/tree/dbd94522a2cb2c5cca368e5150c6ab890c715b01) | 4.65560 | 0.14460 | 6.16200 | 27.48270 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-41.json) |
| [3.42](https://github.com/Vallemoss/voxel-lab/tree/e5703ed11696d3cb660435dd4c536ec1022ff488) | 3.89530 | 0.17730 | 5.51280 | 27.08270 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-42.json) |
| [3.43](https://github.com/Vallemoss/voxel-lab/tree/4287bf48c8b37fc747478f44893e35ddd93f33f6) | 2.86010 | 0.05630 | 4.78330 | 26.60130 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-43.json) |
| [3.44](https://github.com/Vallemoss/voxel-lab/tree/5d31fe9f451aa40a688fc0f6d8acb39289bd7d86) | 2.13810 | 0.05620 | 3.34690 | 15.99380 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-44.json) |

## Implementation notes

### 3.40 - Add a deterministic CPU mesh benchmark and a global-query surface oracle

This baseline uses global block queries for every owner and neighbor. The checker fixture stresses geometry output, while air exposes the cost of scanning cells with no geometry. The reference uses independent global reads even when production paths change.

### 3.41 - Read owner cells and interior neighbors from the resolved chunk

The extractor resolves the region and chunk once. Only probes crossing the boundary still use global coordinates. The view is confined to a synchronous call and never retained across a world change. The unchanged reference checks both sides of the boundary.

### 3.42 - Resolve six adjacent chunks once per surface extraction

The extractor replaces repeated edge queries with at most six adjacent chunk lookups. A missing region still exposes a provisional face. At the integer limits a face closes the addressable domain instead. None of the views outlive the extraction call.

### 3.43 - Skip empty and enclosed cells with row occupancy masks

One bit represents one full opaque block. An intersection of six shifted or adjacent rows identifies cells with no exposed sides. Padded borders keep boundary cells eligible for exact neighbor checks. Set bits are consumed in increasing X order, preserving the original face sequence. An alternating checker has no enclosed cells and still exercises the output path. The first walk submitted 11,676,288 bytes of mesh payload across 251 uploads. This excludes driver allocation overhead. Across 3 hills runs, total host mesh time ranged from 21.07 to 22.43 ms and frame P99 from 0.820 to 1.119 ms.

### 3.44 - Compute tight mesh bounds from opposite quad corners

The two diagonal corners span every axis of a cube face. The builder only emits finite chunk-local half steps. General bounds validation stays in place for external inputs. Tests independently accumulate every emitted vertex with the general routine and compare the complete box, including empty geometry. Running terrain_gpu_tests with --frames and a new output path also saves two consecutive 320x180 RGBA buffers for same-machine comparisons (original scene, then edited).
