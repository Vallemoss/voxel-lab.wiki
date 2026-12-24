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
| [3.45](https://github.com/Vallemoss/voxel-lab/tree/17eb0999c2a6082156fc12bda3ee3c23fde5d35d) | 1.93090 | 0.05650 | 3.04420 | 15.69630 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-45.json) |
| [3.46](https://github.com/Vallemoss/voxel-lab/tree/714b9d7e91ddb7758bd07c42efdc4b341d58f9b6) | 2.03140 | 0.05640 | 3.13640 | 14.96490 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-46.json) |
| [3.47](https://github.com/Vallemoss/voxel-lab/tree/4048bb1ee70d6324f65e1afe7947ffa37caeb088) | 1.93350 | 0.04410 | 3.16310 | 15.47300 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-47.json) |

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

### 3.45 - Halve index storage for bounded full-cube chunk meshes

A checker chunk references 49,152 vertices with 73,728 indices. The number of indices can exceed 65,535 even though every referenced vertex fits. The interface bound is enforced at compile time and checked before emission. A face now submits 92 bytes instead of 104. Changes to the full-cube topology must revisit this bound. Both 320x180 RGBA readbacks (before and after the edit) match the 3.44 capture byte for byte on the reference GPU. The first walk submitted 10,329,024 bytes of mesh payload across 251 uploads. This excludes driver allocation overhead. Across 3 hills runs, total host mesh time ranged from 14.68 to 17.23 ms and frame P99 from 0.814 to 0.960 ms.

### 3.46 - Pack full-cube GPU vertices into four bytes

Positions become unsigned byte coordinates after adding half a cell. Two low bits encode binary UVs. The float CPU mesh remains the reference. The staging pass rejects non-representable corners or UVs and adds CPU work to the upload scope. Each quad now sends 28 bytes. Buffer readback verifies every decoded component. Smaller transfers alone do not establish a frame-rate gain. Both 320x180 RGBA readbacks (before and after the edit) match the 3.44 capture byte for byte on the reference GPU. The first walk submitted 3,143,616 bytes of mesh payload across 251 uploads. This excludes driver allocation overhead. Across 3 hills runs, total host mesh time ranged from 14.77 to 14.89 ms and frame P99 from 0.761 to 1.498 ms.

### 3.47 - Reserve streaming mesh slots for occupied chunks

In 3.43, 128 updates each rebuilt two chunks with zero uploads. The new path scans occupancy first and returns before resolving neighbors for air. The key cap of 16 bounds these probes. The two-slot cap still covers solid chunks even if fully hidden. The GPU test removes the final block of a chunk and checks that its old buffer survives staging and disappears at commit. Both 320x180 RGBA readbacks (before and after the edit) match the 3.44 capture byte for byte on the reference GPU. The first walk submitted 3,143,616 bytes of mesh payload across 251 uploads. This excludes driver allocation overhead. Air-only probes: 261. Total transition updates (inclusive) fell from 374 in 3.46 to 262 across the same eight shifts. Across 3 hills runs, total host mesh time ranged from 14.65 to 15.35 ms and frame P99 from 0.843 to 1.395 ms.
