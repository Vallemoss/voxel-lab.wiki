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
| [3.48](https://github.com/Vallemoss/voxel-lab/tree/b24d8c8b9e45f109afbd0fbe31a6fb1020c93ce4) | 1.96230 | 0.04510 | 3.11900 | 15.82440 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-48.json) |
| [3.49](https://github.com/Vallemoss/voxel-lab/tree/b58330a42490a601c10fa0533b9639a22ca297fc) | 2.11330 | 0.04540 | 3.16300 | 15.53870 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-49.json) |
| [3.50](https://github.com/Vallemoss/voxel-lab/tree/2313361db4e99d02be99e40e835108561772b726) | 1.99410 | 0.04520 | 3.16810 | 15.72610 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-50.json) |
| [3.51](https://github.com/Vallemoss/voxel-lab/tree/79fd9f93186d79926db6cbf8e895b52a287ac838) | 2.08340 | 0.04480 | 3.27320 | 15.27540 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-51.json) |
| [3.52](https://github.com/Vallemoss/voxel-lab/tree/2174b0fa5c6ff68f953c0c191e83c80a885ce0c1) | 2.01100 | 0.04550 | 3.34830 | 16.82530 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/mesh-3-52.json) |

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

### 3.48 - Compare serial meshing with a bounded reusable worker

One caller and one resident helper claim disjoint slots from a bounded batch of up to 32 chunks. The fixed world is immutable until both finish. Every result is compared with the serial reference, including UVs, bounds, materials and seam counters. No OpenGL calls run on the helper. The experiment leaves gameplay scheduling unchanged. Both 320x180 RGBA readbacks (before and after the edit) match the 3.44 capture byte for byte on the reference GPU.

Run `build/release/mesh_worker_benchmark.exe` with BUILD_TESTING enabled. Three processes alternate serial and paired runs after warm-up. Each cell is the median across 33 timed passes of the same 32 chunks, divided into batches. Timing includes handoff and completion, excluding validation, output destruction and thread startup. These figures are separate from the mesh table above.

| Batch | Caller alone (ms) | Caller + one worker (ms) | Ratio (serial / paired) |
|---:|---:|---:|---:|
| 2 | 1.5448 | 1.1554 | 1.34x |
| 8 | 1.8269 | 1.0275 | 1.78x |
| 32 | 1.8279 | 0.9805 | 1.86x |

This measures synchronized CPU batches only. Live streaming also needs safe cancellation, snapshot lifetime management and render-thread uploads. A larger batch can improve throughput while delaying interactive updates.

### 3.49 - Compare repeated exploration captures with matching settings

The comparison rejects dirty builds, mixed revisions, mismatched capture conditions, incomplete routes and nonpositive or nonfinite metrics. Each side requires at least three runs. Median and range keep outliers visible. Driver version, background load and thermal state require separate control. Both 320x180 RGBA readbacks (before and after the edit) match the 3.44 capture byte for byte on the reference GPU. The first walk submitted 3,143,616 bytes of mesh payload across 251 uploads. This excludes driver allocation overhead.

Use `python tools/compare_exploration.py BEFORE.json AFTER.json` for two verified series or the linked measurement files. Run `python -B tests/compare_exploration_tests.py` for comparison checks. CTest includes them if a Python interpreter is available. The two versions use different air accounting. The table compares shared scopes. Changes include all intervening revisions and normal host variation, with no isolation of the driver or scheduler.

fe81d5df (3 runs) vs b58330a4 (3 runs)
hills_jump_edits_x144_return_v1, Release, 960x540, interval 0, hidden=1
NVIDIA GeForce RTX 2060/PCIe/SSE2. Median [min, max] across runs. Positive change means a larger value.
Versions differ. Rebuild counts are excluded because air accounting changed.

| Metric | Before | After | Change |
|---|---:|---:|---:|
| CPU mesh ms per route | 178.775 [173.930, 231.535] | 14.833 [14.830, 15.119] | -91.7% |
| Upload host ms per route | 9.700 [8.205, 21.044] | 7.282 [6.789, 8.302] | -24.9% |
| Transition updates | 374.000 [374.000, 374.000] | 262.000 [262.000, 262.000] | -29.9% |
| Median transition ms | 50.455 [46.338, 52.677] | 18.221 [18.196, 18.578] | -63.9% |
| Frame P99 ms | 2.308 [2.204, 2.867] | 0.971 [0.918, 1.061] | -57.9% |
| Longest frame ms | 5.389 [3.521, 34.955] | 35.077 [3.182, 75.296] | +550.9% |
| FPS | 2042.711 [1806.827, 2054.277] | 2190.739 [2143.924, 2337.032] | +7.2% |

Across 3 hills runs, total host mesh time ranged from 14.83 to 15.12 ms and frame P99 from 0.918 to 1.061 ms.

The 35.077 and 75.296 ms maxima in runs 2 and 3 included 35.028 and 75.122 ms inside the swap call. Neither frame built a mesh. The improvement in P99 does not eliminate isolated stalls or establish their cause.

### 3.50 - Add an optional lower-right statistics panel with pixel readback checks

The panel redraws its bitmap twice per active second and uses one nearest-neighbor color blit per visible frame. It is off by default and excluded from automated captures. OpenGL tests compare the full panel against the CPU bitmap and check that every pixel outside it remains unchanged. Both 320x180 RGBA readbacks (before and after the edit) match the 3.44 capture byte for byte on the reference GPU.

### 3.51 - Add scalable performance text and measure overlay cost across display modes

The enlarged panel increases integer pixel scale by one where space permits. Tiny windows clamp the scale or hide the panel to keep the crosshair clear. The GPU probe checks every expanded pixel against the reference bitmap. Both 320x180 RGBA readbacks (before and after the edit) match the 3.44 capture byte for byte on the reference GPU. The first walk submitted 3,143,616 bytes of mesh payload across 251 uploads. This excludes driver allocation overhead.

Run `build/release/terrain_gpu_tests.exe --panel-benchmark` from the repository root. The hidden 960x540 Release probe fixes the scene and camera, requests swap interval 0, and rotates mode order. For each of three processes, one warm-up cycle precedes nine rounds of 60 frames per mode. The display refreshes every 30 frames to simulate a 60 Hz update schedule. Each batch starts and finishes with a GPU completion barrier. Times include drawing, swaps, polling and the final barrier. These are whole-frame measurements, not isolated GPU timings.

| Mode | Median ms per frame across 27 batches |
|---|---:|
| Off | 0.4437 |
| Standard | 0.4799 |
| Large | 0.4861 |

The following tables compare three launches per revision and route on the same reference machine. A higher FPS is favorable. For time and update counts, lower is favorable. The test environment was not isolated. Neither capture mode measures visible interactive latency.

#### Hills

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

#### Flat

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

The flat and hills results use different terrain and swap settings. Within each route the settings match across revisions. Across 3 hills runs, total host mesh time ranged from 14.61 to 15.24 ms and frame P99 from 0.800 to 1.162 ms.

### 3.52 - Chart matched exploration runs and reconcile peak frame intervals

The comparator checks for duplicate runs and verifies that every peak matches its summary before separating physics, loading, draw, swap and other host time. The [transparent charts and tables](Exploration-Comparisons) use 3.39 and 3.51, the last runtime revision. This checkpoint changes reporting and documentation only. Both 320x180 RGBA readbacks (before and after the edit) match the 3.44 capture byte for byte on the reference GPU.
