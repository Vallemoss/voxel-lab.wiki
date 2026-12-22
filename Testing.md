# Testing

## DATA TESTS

CTest runs nine independent executables from the selected build directory. Add -V to see their output on success:

```powershell
ctest --test-dir build/debug -V --no-tests=error
```

With the default dimensions, the output includes:

```text
World tests passed; scene cells: 75; scene blocks: 27; regions: 4
Chunk data tests passed; cells per chunk: 4096; chunks per region: 8; cells per region: 32768
Performance tests passed; aggregation, counters, reset and invalid samples
Surface fixture: 27 blocks; 78 faces; 0 missing-neighbor faces
Surface tests passed; descriptors, opaque neighbors, seams, provisional faces and coordinate bounds
Mesh fixture: 312 vertices; 468 indices; 12 batches; 27 represented blocks
Mesh tests passed; local geometry, UVs, outward winding, indices and materials
World change tests passed; deduplication, face neighbors, region transitions, resets and incremental equivalence
Raycast tests passed; centered cells, reach, normals, ties, signed borders, availability, limits and independent box oracle
Editing data tests passed
Collision data tests passed; player bounds, strict overlap, availability, budgets, borders and 500 oracle queries
```

world_data checks empty collections, known Air versus RegionMissing, read/write operations without implicit allocation, duplicate region requests without data loss, border routing on every axis, distinct region keys, neighbor availability, the region limit, removal/recreation, int extremes and repeatable fixture initialization. Writes to present cells outside the displayed fixture now participate in the world-wide occupied-cell count.

chunk_data checks positive/negative boundaries, INT_MIN/INT_MAX conversion, recomposition using a wider integer type, complete chunk and region cell access, invalid writes without storage changes, replacement/removal and adjacent regions.

performance_data checks empty statistics, unequal frame durations, elapsed-time aggregation, maximum duration, last-frame counters, indexed versus line submissions, report readiness, report-window reset without session loss, English formatting and rejection of nonpositive/nonfinite samples. A 250 ms sample remains 250 ms rather than being capped by camera timing.

surface_data checks absent versus known-empty targets, descriptor uniqueness, global owner addresses, material and direction correctness, opaque Grass/Dirt occlusion, diagonal contact, positive/negative chunk and region seams on every axis, missing-neighbor transitions, full chunks and covered halos, coordinate extremes and the 78-face fixture. The tests verify the actual descriptors as well as totals.

mesh_data checks absent versus known-empty chunks, four vertices and six indices per quad, valid local positions, original UV corner order, nondegenerate outward winding, contiguous material ranges, Grass/Dirt assignments, signed chunk-local placement, cross-chunk contact and the complete fixture totals. A full 16-cubed chunk has 4,096 opaque blocks but 1,352 represented blocks in its exposed shell.

world_changes_data checks unique owner/face-neighbor footprints, no diagonal halo, region-volume/exterior-face notifications, unchanged or rejected operations, signed coordinate-domain edges, missing/Air/opaque transitions and positive/negative regional borders on all axes. It compares an incrementally updated CPU cache with a complete rebuild, including vertices, UVs, indices, materials and metadata after edits, region recreation, foreign-region removal, clears and fixture resets.

raycast_data checks all axis directions and entry normals, inclusive reach, direction normalization, zero components, initial solid cells, exact boundary ownership/ties, signed chunk/region routing, unknown data, invalid numbers, int-domain edges and traversal budgets. It compares 500 reproducible rays with independent slab intersections against test boxes, verifies SceneSpace inverses and tests the fixture underside with known Air while retaining explicit missing-region cases.

editing_data checks successful removal and Grass/Dirt placement, fresh targets after an independent edit, no-action/invalid-query cases, inclusive reach, initial-solid rejection and closed-box camera-point overlap. It verifies that normal refusals preserve occupied cells, region counts and existing pending work. Exact diagonal ties test occupied and missing placement neighbors; checked integer additions cover all six normals and overflow. Place/break sequences cover positive and negative chunk/region borders on all axes.

collision_data verifies valid/invalid AABBs, strict overlap versus face/edge/corner contact, body bounds and feet/eye conversion, output preservation on failure, tiny half-cell penetrations, missing-data policy and read-only behavior. It checks exact budgets up to 4096 cells, overflow-safe rejection of larger candidate products, int-domain faces and signed chunk/region borders. Five hundred queries are compared against an independent brute-force solid-block interval oracle. Assertions remain active in Release; CTest gives collision_data a 30-second safety timeout for accidental unbounded loops.

These tests do not open a window or depend on GLFW, GLAD, GLM, stb_image or runtime assets. Build before testing after source changes. CTest treats nonzero process status as failure; --no-tests=error also rejects an empty test run.

For a configuration that needs only world data, diagnostics, CPU surfaces and CPU meshes:

```powershell
cmake -S . -B build/data-only -G Ninja "-DCMAKE_BUILD_TYPE=Release" "-DCMAKE_C_COMPILER=C:/msys64/ucrt64/bin/gcc.exe" "-DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe" "-DCMAKE_MAKE_PROGRAM=C:/msys64/ucrt64/bin/ninja.exe" "-DCMAKE_PREFIX_PATH=C:/msys64/ucrt64" -DBUILD_TESTING=ON -DVOXEL_BUILD_GAME=OFF -DVOXEL_ENABLE_MESH_EDIT_DEMO=OFF
cmake --build build/data-only --parallel 2
ctest --test-dir build/data-only --output-on-failure --no-tests=error
```

This mode skips graphics-package discovery and game targets. It builds voxel_world, voxel_diagnostics, voxel_surface and voxel_mesh plus all nine test executables, with no voxel.exe or graphics dependencies.

## CURRENT MILESTONE CHECKS

I completed checkpoint 3.22: player-body geometry and read-only collision queries, plus the existing camera, editing, selection, mesh and lifecycle regressions. The body is not yet connected to the game loop.

| Test | Expected result |
| --- | --- |
| Build/test Debug, Release, data-only and mesh-demo. | All nine data cases pass with assertions active. |
| Player bounds and eye conversion. | Width 0.6, height 1.8 and eye height 1.62 produce the documented global limits; failed calculations preserve outputs. |
| Contact and small penetrations. | Contact is separated; positive-volume overlap is detected, including adjacent representable values near half-cell faces. |
| Occupancy availability and budgets. | Only Clear proves known Air; missing/invalid/out-of-domain/over-budget results never imply free space or create regions. |
| Signed seams and independent oracle. | Borders behave consistently; 500 queries agree with complete solid-block interval checks. |
| Runtime movement. | Free flight remains unchanged; CPU queries do not yet constrain movement or replace point-based placement protection. |
| Open an unchanged scene. | 27 represented blocks and 156 triangles; 13 draws/four line vertices with only the crosshair, or 14/28 with an exterior outline. |
| Capture from a free cursor. | Cursor captured without editing; activation input can be absorbed. |
| Break once and hold the button. | Exactly one detected-press edit; no repeated removal while held. |
| Remove only the initial Grass pillar top. | 26 represented blocks and 148 triangles; selection refreshes after synchronization. |
| Reposition safely above the Dirt, select Grass and replace the top. | Initial position and material restored: 27 blocks and 156 triangles. |
| Choose 1/2 and place on free faces. | Grass/Dirt material selection and correct face textures; one placement per new press. |
| Place then remove a block between camera and target. | New/remaining target selected in the same frame; no stale outline or ghost mesh. |
| Place into a cell containing or touching the camera point. | CameraOverlap; no block or pending-work change. |
| Start the ray in a solid block. | No edit and no outline; the read-only CPU Hit semantics remain intact. |
| Query no target, missing data, occupied candidates or invalid coordinates. | Explicit rejection without implicit region creation or ordinary data/queue mutation; difficult corner/domain cases are covered by editing_data. |
| Edit at signed chunk/region borders and from below in known Air. | Correct neighbor updates and entry normals; no stale internal faces. |
| Escape, reset, change focus, minimize and resume. | Capture/transition guards prevent accidental edits; existing movement and pause behavior preserved. |
| Press both mouse buttons in one sample. | No action for that sample; releasing one while holding the other does not generate a new press. |
| Use F5-F8 in the optional demo. | Existing tracked demo/reset behavior preserved alongside mouse edits. |
| Move/look without edits. | No new dirty notifications or mesh uploads from selection alone. |
| Close normally and reopen. | Exit 0; default fixture restored because edits are not saved yet. |

Check `$LASTEXITCODE` after each process. Counts after arbitrary construction can differ from the initial fixture: exposed faces, material ranges and fully hidden blocks affect the submitted geometry. The camera-overlap check protects a point, not a player body; free flight still passes through solids.
