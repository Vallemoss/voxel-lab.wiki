# Testing

## DATA TESTS

CTest runs 13 labeled groups: six registered C++ subsystem suites, three standalone C++ checks and four Python tool suites. The current inventory contains 114 C++ regression cases (111 registered cases plus three standalone checks). OpenGL checks are explicit and require a graphics context. Use -V to inspect output on success.

```powershell
ctest --test-dir build/debug -V --no-tests=error
```

The historical small-fixture output below remains useful for individual contracts. Current suite names are regression.world, regression.player, regression.terrain, regression.render, regression.persistence and regression.diagnostics. See [Streaming stability](Streaming-Stability) for the full current GPU battery.

Historical fixture output:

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
Movement tests passed; swept paths, contact, sliding, unknown data, budgets and safe spawn
Player editing tests passed; body-required origin, shoulder protection, allowed contact and no mutation on refusal
Physics tests passed; fixed ticks, gravity, solid-only support, jump edges, ceiling, pause and rollback
Player scene tests passed; 1055 blocks; 2270 faces; 4540 triangles; 12 indexed draws; four regions; independent original fixture
View tests passed; adjacent ticks, alpha, safe fallback, visual rays, dual placement guards and unchanged physics
Bounds tests passed; empty/flat geometry, finite inputs, translations, signed chunks and tight mesh bounds
Benchmark tests passed; CLI, warm-up, bounded capture, aborts, raw CSV and non-overwriting reports
Frustum tests passed; six planes, contact/flat bounds, perspective, invalid fallback and 2000 corner-oracle comparisons
Benchmark scene tests passed; arena compatibility, 8/64 islands, exhaustive cells, tight meshes, deterministic reset and invalid preservation
GPU timing data tests passed; delayed association, missing/zero distinction, bounded storage, counter range and final CSV
Host timing tests passed; optional zero/missing data, accepted-frame association, bounded capture and version-4 export
Terrain sample: seed 1337; H(0,0)=16; H(-17,15)=18
Terrain tests passed; seeded heights, signed borders, fixed vectors, sampling order and block layers
Terrain oracle: blocks 15826; represented 3743; faces 4480; triangles 8960; nonempty chunks 8
Terrain construction, mesh and safe-spawn checks passed
Terrain chunk tests passed; global/local coordinates, signed seams, vertical layers, fixed cells, order and failure preservation
Terrain region tests passed; bounded activation/cache, edit restoration, safe discard, seam updates and allocation rollback
Streaming terrain: 64659 initial blocks
Terrain stream tests passed: traversal, seams, cache pressure and safe reset
Terrain transition tests passed: staged ownership, cancellation and moving body
```

world_data checks empty collections, known Air versus RegionMissing, read/write operations without implicit allocation, duplicate region requests without data loss, border routing on every axis, distinct region keys, neighbor availability, the region limit, removal/recreation, int extremes and repeatable fixture initialization. Writes to present cells outside the displayed fixture now participate in the world-wide occupied-cell count.

chunk_data checks positive/negative boundaries, INT_MIN/INT_MAX conversion, recomposition using a wider integer type, complete chunk and region cell access, invalid writes without storage changes, replacement/removal and adjacent regions.

performance_data checks empty statistics, unequal frame durations, elapsed-time aggregation, maximum duration, last-frame counters, indexed versus line submissions, report readiness, report-window reset without session loss, English formatting and rejection of nonpositive/nonfinite samples. A 250 ms sample remains 250 ms rather than being capped by physics timing.

surface_data checks absent versus known-empty targets, descriptor uniqueness, global owner addresses, material and direction correctness, opaque Grass/Dirt occlusion, diagonal contact, positive/negative chunk and region seams on every axis, missing-neighbor transitions, full chunks and covered halos, coordinate extremes and the 78-face fixture. The tests verify the actual descriptors as well as totals.

mesh_data checks absent versus known-empty chunks, four vertices and six indices per quad, valid local positions, original UV corner order, nondegenerate outward winding, contiguous material ranges, Grass/Dirt assignments, signed chunk-local placement, cross-chunk contact and the complete fixture totals. A full 16-cubed chunk has 4,096 opaque blocks but 1,352 represented blocks in its exposed shell.

world_changes_data checks unique owner/face-neighbor footprints, no diagonal halo, region-volume/exterior-face notifications, unchanged or rejected operations, signed coordinate-domain edges, missing/Air/opaque transitions and positive/negative regional borders on all axes. It compares an incrementally updated CPU cache with a complete rebuild, including vertices, UVs, indices, materials and metadata after edits, region recreation, foreign-region removal, clears and fixture resets.

raycast_data checks all axis directions and entry normals, inclusive reach, direction normalization, zero components, initial solid cells, exact boundary ownership/ties, signed chunk/region routing, unknown data, invalid numbers, int-domain edges and traversal budgets. It compares 500 reproducible rays with independent slab intersections against test boxes, verifies SceneSpace inverses and tests the fixture underside with known Air while retaining explicit missing-region cases.

editing_data checks successful removal and Grass/Dirt placement, fresh targets after an independent edit, no-action/invalid-query cases, inclusive reach, initial-solid rejection and closed-box camera-point overlap. It verifies that normal refusals preserve occupied cells, region counts and existing pending work. Exact diagonal ties test occupied and missing placement neighbors; checked integer additions cover all six normals and overflow. Place/break sequences cover positive and negative chunk/region borders on all axes.

collision_data verifies valid/invalid AABBs, strict overlap versus face/edge/corner contact, body bounds and feet/eye conversion, output preservation on failure, tiny half-cell penetrations, missing-data policy and read-only behavior. It checks exact budgets up to 4096 cells, overflow-safe rejection of larger candidate products, int-domain faces and signed chunk/region borders. Five hundred queries are compared against an independent brute-force solid-block interval oracle. Assertions remain active in Release; CTest gives collision_data a 30-second safety timeout for accidental unbounded loops.

movement_data tests six-direction swept contact, nearest obstacles, unknown boundaries, sliding, long paths, stable contact, signed seams, rollback, budgets and safe spawn, plus 500 independent sweep-oracle queries and 1,000 random moves. player_editing_data tests the body-eye ray origin, full-body placement protection, exact contact and unchanged data/queues on refusal. Both retain assertions in Release and have 30-second CTest timeouts.

physics_data checks gravity, stable rest, jumps, ceilings, support changes, unknown barriers, fixed-tick equivalence under constant intent, pause/clamp and late-tick rollback. player_scene_data checks arena geometry against a separate face-count oracle, regional restore behavior, spawn landing and the independent original fixture. Both enforce active assertions and a 30-second CTest timeout.

view_data covers adjacent/zero/multiple ticks, alpha, disabled/reset/mismatched history, blocked and unknown envelopes, rounded-result safety, view-ray targeting, both placement guards, exact contact, sampling purity and committed-history rollback. Assertions stay active in Release and CTest applies a 30-second safety timeout.

bounds_data checks empty/point/flat bounds, finite/ordered values, inclusive containment, checked translations, output preservation, signed chunks, tight arena vertices and add/remove reconstruction. A top-only planar mesh is valid geometry but not a positive-volume collision box.

benchmark_data checks command parsing, valid plans, reserved capacity, warmup crossing, uncapped intervals, exact known statistics, terminal states, changed counters, sample limits, interruptions, raw CSV values, unique exports and invalid metadata. These use synthetic intervals and file fixtures, not machine-performance measurements.

frustum_data checks all six sides, contact, flat/enclosing/translated boxes, signed positions, near/far/behind-eye behavior, aspect changes, matrix scaling and invalid-input retention. Two thousand reproducible cases compare against an independent all-corner homogeneous-clip oracle. Performance/benchmark tests also check preservation of the new decision fields, stable counters, --no-frustum parsing and version-3 CSV/export fields retaining the nine cadence columns.

benchmark_scene_data checks all 262,144 known cells per synthetic fixture against a separate Grass/Air rule, all 64 CPU mesh slots, occupied/represented counts, exact faces/indices/materials/bounds, deterministic reset, invalid scene preservation and restoration of arena compatibility. Parser tests cover the three names, argument order, default arena, missing/unknown/repeated values and the benchmark-only requirement. Assertions stay active in Release; the new scene test has a 30-second CTest timeout.

terrain_data checks valid/invalid settings with output preservation, flat height intervals, twelve fixed version-1 vectors, negative borders and integer extremes, bounded local variation, seed variation, generation in different chunk/request orders, and Grass/Dirt/Air layers. It links voxel_terrain without graphics dependencies, keeps assertions active in Release and has a 30-second CTest safety timeout. These checks validate data, not terrain-generation throughput or rendered performance.

terrain_scene_data checks all 262,144 known cells and outside-region availability, region keys, default/alternate/flat height settings, independent owned Worlds, pending changes and all 64 CPU mesh slots. A separate column oracle derives occupied/represented cells, faces and index counts. Spawn cases cover edited towers/holes, upper headroom, missing regions, no-safe-position preservation, invalid dimensions, invalid old-position recovery and bounded work. Physics checks establish solid support and a valid jump. Assertions remain active in Release; CTest applies a 30-second timeout.

terrain_chunk_data checks each generated cell against the established global sampler, frozen vertical/negative cells, flat intervals, known-empty chunks, request-order independence with interleaved seeds, invalid settings, complete-coordinate limits and output preservation. The suite includes global (-17,18,15) Grass and the Dirt/Grass/Air transition at Y=15/16/17 in column (0,0). Assertions remain active in Release and CTest applies a 30-second timeout.

These tests do not open a window or depend on GLFW, GLAD, GLM, stb_image or runtime assets. Build before testing after source changes. CTest treats nonzero process status as failure; --no-tests=error also rejects an empty test run.

For a configuration that needs only world data, diagnostics, CPU surfaces and CPU meshes:

```powershell
cmake -S . -B build/data-only -G Ninja "-DCMAKE_BUILD_TYPE=Release" "-DCMAKE_C_COMPILER=C:/msys64/ucrt64/bin/gcc.exe" "-DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe" "-DCMAKE_MAKE_PROGRAM=C:/msys64/ucrt64/bin/ninja.exe" "-DCMAKE_PREFIX_PATH=C:/msys64/ucrt64" -DBUILD_TESTING=ON -DVOXEL_BUILD_GAME=OFF -DVOXEL_ENABLE_MESH_EDIT_DEMO=OFF
cmake --build build/data-only --parallel 2
ctest --test-dir build/data-only --output-on-failure --no-tests=error
```

This mode skips graphics-package discovery and game targets. It builds voxel_world, voxel_diagnostics, voxel_bounds, voxel_surface, voxel_mesh, voxel_benchmark, voxel_visibility, voxel_benchmark_scene and voxel_gpu_timing plus all twenty test executables, with no voxel.exe or graphics dependencies.

## CURRENT MILESTONE CHECKS

Checkpoint 3.30 acceptance checks passed: optional host timing, accepted-frame association, explicit zero/missing values, version-4 export and host/GPU compatibility. Eighteen repeated Release captures and one combined compatibility capture reconcile with their raw cadence, counters and optional timing files. Prior gameplay, data-only and lifecycle checks remain applicable.

| Test | Expected result |
| --- | --- |
| Build/test Debug, Release, data-only and mesh-demo. | All twenty data cases pass with assertions active. |
| Player bounds and eye conversion. | Width 0.6, height 1.8 and eye height 1.62 produce the documented global limits; failed calculations preserve outputs. |
| Contact and small penetrations. | Contact is separated; positive-volume overlap is detected, including adjacent representable values near half-cell faces. |
| Occupancy availability and budgets. | Only Clear proves known Air; missing/invalid/out-of-domain/over-budget results never imply free space or create regions. |
| Signed seams and independent oracle. | Borders behave consistently; 500 queries agree with complete solid-block interval checks. |
| Runtime movement. | Known solids and missing regions block the complete body; free components slide. WASD walks horizontally; Space jumps only on a fresh grounded press and Shift has no movement action. |
| Long movement path with clear endpoints. | Intervening full blocks remain blocking; endpoint-only tunneling is rejected by movement_data. |
| R with an obstructed reset volume. | Refused without changing the current body/camera pose or edited World. |
| Move without editing, including signed seams. | No implicit region creation or new mesh work from movement. |
| F9 during contact. | Feet, applied displacement, blocked X/Y/Z, obstacle label and controller lookups accompany selection/framebuffer details. |
| Open an unchanged scene. | 1,055 represented blocks and 4,540 triangles; 13 draws/four line vertices with only the crosshair, or 14/28 with an exterior outline. |
| Capture from a free cursor. | Cursor captured without editing; activation input can be absorbed. |
| Break once and hold the button. | Exactly one detected-press edit; no repeated removal while held. |
| Remove only the initial Grass pillar top. | 1,054 represented blocks and 4,532 triangles; selection refreshes after synchronization. |
| Reposition safely above the Dirt, select Grass and replace the top. | Initial position and material restored: 1,055 represented blocks and 4,540 triangles. |
| Choose 1/2 and place on free faces. | Grass/Dirt material selection and correct face textures; one placement per new press. |
| Place then remove a block between camera and target. | New/remaining target selected in the same frame; no stale outline or ghost mesh. |
| Place a cube overlapping the body, even with the eye outside it. | PlayerOverlap; no block or pending-work change. Exact body contact without penetration remains allowed. |
| Start a CPU test ray in a solid block. | No edit and no outline; read-only Hit semantics remain intact. Normal runtime body movement prevents entry. |
| Query no target, missing data, occupied candidates or invalid coordinates. | Explicit rejection without implicit region creation or ordinary data/queue mutation; difficult corner/domain cases are covered by editing_data. |
| Edit at signed chunk/region borders and from below in known Air. | Correct neighbor updates and entry normals; no stale internal faces. |
| Escape, reset, change focus, minimize and resume. | Capture/transition guards prevent accidental edits; existing movement and pause behavior preserved. |
| Press both mouse buttons in one sample. | No action for that sample; releasing one while holding the other does not generate a new press. |
| Use F5-F8 in the optional demo. | Tracked mutations and mesh updates remain correct; a body invalidated by the demo recovers to a known-free initial pose or exits through controlled cleanup if recovery is impossible. |
| Move/look without edits. | No new dirty notifications or mesh uploads from selection alone. |
| Close normally and reopen. | Exit 0; player arena restored because edits are not saved yet. |

Check `$LASTEXITCODE` after each process. Counts after arbitrary construction can differ from the initial fixture: exposed faces, material ranges and fully hidden blocks affect the submitted geometry. Runtime placement protects the full body. Walking, gravity and jumps are active; visual interpolation is active, while automatic steps and slopes remain unimplemented.

## Gravity, support and timing acceptance

| Test | Expected result |
| --- | --- |
| Start the active game with a free cursor. | Body falls from the initial pose and rests at global feet Y=8.5; grounded=1, vy=0, support=solid. |
| Walk while looking up/down and diagonally. | Horizontal normalized movement; pitch does not create flight. |
| Press Space once, keep it held, then release/repress. | One approximately 1.2-unit jump; no automatic repeat or air jump. |
| Jump under the low ceiling. | Head contact stops ascent, followed by falling; ceiling is not ground. |
| Remove support or leave the finite floor. | grounded clears and gravity applies. |
| Fall through the pit toward missing data. | Unknown boundary blocks further travel but grounded stays false and Space cannot jump; safe R can recover. |
| Approach a one-block step. | Walking alone does not auto-climb; a jump can reach the upper face. |
| Change focus/minimize during a jump. | Partial time/input is dropped, vertical momentum is retained and no inactive-time catch-up occurs. |
| Release cursor while the window stays active. | Player control stops, gravity continues. |
| Reset with a clear or obstructed spawn. | Success resets physics state; refusal preserves pose/velocity. World edits remain. |
| Render external cube faces with culling. | All six outward orientations remain visible; lines remain correct. |
| Apply F7/F8 in mesh-demo. | Regional restoration preserves foreign edits; full reset restores the 1,055-block arena. |

The independent CPU physics test also compares 30/60/144 partitions of one second with constant input, and verifies complete body/state rollback after a late tick exhausts its cell budget. These checks do not replace interactive focus/keyboard tests or establish a rendering benchmark.

## Interpolation acceptance

| Test | Expected result |
| --- | --- |
| F10 press, hold, release/repress. | One mode change per fresh press; no repeated toggling while held. |
| Hold F10 during focus resume. | Held key is absorbed; no unintended toggle. |
| Move with interpolation ON/OFF. | Physical walking, jumps and collision remain the same; only positional presentation changes. |
| Move in render frames without a physics tick. | Physical pose remains fixed while fractional-time interpolation may advance the view. |
| Turn the mouse while stationary. | Orientation remains immediate in both modes. |
| Aim near a block boundary while moving. | Outline and click use the same visual-eye ray and select the displayed target. |
| Break a selected block during movement. | Fresh visual target is removed; camera origin stays fixed within the frame and selection refreshes against new geometry. |
| Place over physical/displayed volume. | PlayerOverlap or ViewOverlap with no ordinary World/queue mutation; exact contact is allowed. |
| Approach a corner or change neighboring geometry. | Unsafe visual history falls back to the known-free current pose; no camera penetration. |
| Reset, pause/resume or use demo region edits. | Old history is invalidated; no interpolation across a teleport or obsolete region state. |
| Unchanged arena with either F10 mode. | 1,055 represented blocks, 4,540 triangles and 12 indexed world calls; crosshair/outline line counts follow selection. |

F9 distinguishes physical/visual feet, alpha, mode and view-query count. A Ready fallback with alpha=1 is normal. Controlled ON/OFF captures require separate sessions with the mode and workload recorded; average FPS alone does not establish visual smoothness.

## Controlled capture acceptance

| Check | Expected result |
| --- | --- |
| Normal game and mesh-demo regressions. | Walking, jumping, collision, safe reset, editing, F10 and demo actions retain their contracts. |
| F9 before/after geometry-extending edits. | Four initial mesh bounds; affected boxes grow/shrink with committed mesh reconstruction. |
| overview versus away. | Overview keeps four meshes in both modes; away/on submits zero block meshes and only the crosshair, while away/off submits all four. Images remain equivalent between modes. |
| Default and --no-vsync captures. | Separate summaries record requested interval 1 or 0; no independent claim of driver policy. |
| Completed run. | Warmup crossing interval excluded; at least ten sampled seconds; unique frames.csv and summary.txt; code 0. |
| CSV reconciliation. | Row count equals samples; sum of frame_seconds agrees with active_sampled_seconds; maximum/mean/FPS agree with raw intervals. |
| Focus loss, size change or early close after start. | Capture aborts with a labeled reason, partial report and code 1; no automatic mixed-run resume. |
| Help and invalid commands. | --help alone returns 0; invalid options/cases return 2 before creating a window. |
| Local output. | git check-ignore identifies /benchmark-results/; files are excluded from source commits. |

Window/minimize actions can trigger more than one lifecycle change; the first observed condition determines the reason. Sample-limit, invalid-interval, counter-change and graphics-error paths also prevent completed status. Data tests cover protocol outcomes; interactive acceptance separately covers native window behavior. Capture validation does not establish isolated GPU time, utilization, display latency or comparative performance.

## Frustum acceptance and editor diagnostics

With the intact arena at default camera/projection/framebuffer settings, overview on/off and away/off submit 1,055 blocks / 13 draws / 4,540 triangles / four line vertices, with considered/submitted/culled=4/4/0. Away/on submits 0 / 1 / 0 / 4, with decisions=4/0/4. All four mesh resources remain resident. Rotate through view edges, change aspect, approach near boundaries, edit/rebuild and turn away/back: no potentially visible geometry may disappear, and camera-only changes must not destroy meshes or mutate World.

The fourth runRenderBenchmark argument has a valid default in RenderBenchmark.hpp. A C/C++(165) editor warning on the three-argument call is inconsistent with that declaration when the current source compiles. main now passes BenchmarkPlan{} explicitly, preserving the same settings. Rebuild after applying this one-line clarification; successful compiler/CTest results and editor diagnostics are separate evidence. No native editor reload or warning disappearance is claimed by the CLI verification.

## Workload acceptance

| Check | Expected result |
| --- | --- |
| Ordinary game/demo and no-workload capture commands. | Existing player arena and controls preserved; default capture scene is arena. |
| islands8 overview on/off or away off. | 208 blocks, 25 draws, 864 triangles, four line vertices; considered/submitted/culled=8/8/0. |
| islands8 away on. | 0 blocks, one draw, 0 triangles, four line vertices; decisions=8/0/8, eight meshes resident. |
| islands64 overview on/off or away off. | 1664 blocks, 193 draws, 6912 triangles, four line vertices; decisions=64/64/0. |
| islands64 away on. | 0 blocks, one draw, 0 triangles, four line vertices; decisions=64/0/64, 64 meshes resident. |
| Report identity and geometry. | Workload/case/mode/build/swap separate; spec expected World counts differ explicitly from actual cached totals. |
| Invalid CLI scene selection. | Missing/unknown/repeated option or scene without --benchmark returns 2 before creating a window. |
| Runtime cache/projection mismatch. | Returns failure before recording/exporting a misleading capture. |
| Lifecycle interruption. | Existing abort semantics retained; incomplete reports remain separate from completed runs. |

Completed captures require code 0 and coherent raw intervals/counters; version 3 adds optional indexed GPU rows. No FPS threshold is required for acceptance. Numeric checks confirm workload/submission behavior; image equivalence is a separate visual acceptance check, not proved by the totals alone.

## GPU timing acceptance

| Check | Expected result |
| --- | --- |
| gpu_timing_data in data-only, Debug, Release and mesh-demo builds | Active assertions; delayed results attach once to their original sample; invalid state/index/range rejected; storage bounded. |
| Flag off | No GPU query objects issued, no gpu_samples.csv, zero GPU rows and unavailable mean/maximum. |
| Flag on | GPU row count and indices match frames.csv; ready + skipped + unavailable equals samples; no pending rows exported. |
| Missing versus zero | skipped/unavailable have blank duration; a ready result of zero remains a valid measured zero. |
| Result retrieval | Poll availability before reading; do not reuse pending slots or wait for every frame's result. |
| Coverage and aggregates | ready/sample coverage and ready-only mean/maximum reconcile with integer nanoseconds; no ready samples means unavailable statistics. |
| Geometry and visuals | Timing on/off preserves fixture geometry, frustum decisions and image; no FPS threshold or mandatory 100% coverage. |
| Interruptions and cleanup | Existing focus/resize/close abort semantics; no rejected frame tagged; queries destroyed before context loss. |

The CPU suite cannot prove driver execution or native event behavior. All checkpoint acceptance checks passed; the nine checkpoint-3.29 capture directories separately verify historical report consistency. Reference GPU probes exercised unavailable pools, unsupported counters, delayed association and query lifetime; they are correctness probes, not additional owner performance captures.

## Host timing and repeated-run acceptance

host_timing_data verifies benchmark-only parsing, duplicate rejection, zero versus absence, warmup discard, unchanged reserved capacity, invalid-input preservation, accepted-frame association, final-state validation, protected metadata keys, unique output directories and joint host/GPU exports. Tests use known synthetic durations; they do not establish machine performance. Assertions remain active in Release.

Timing off creates no host CSV and reports unavailable host mean/maximum. Timing on requires one finite nonnegative host duration per accepted cadence row; invalid_host_timing aborts instead of inserting a fake zero. An empty aborted capture can have a header-only host file with unavailable statistics. Normal gameplay, scene geometry, culling decisions and GPU availability rules retain their earlier contracts.

The completed series has 18 distinct Release/islands64/960×540 captures: three rounds of six profiles, with round two reversed. GPU timing is off throughout; requested swap is zero. Validate each full raw stream, then report the minimum, median and maximum of per-run means. Frame rows are not substitutes for repeated process runs. The separate combined capture verifies both optional CSVs and their declared scopes; it is excluded from series aggregates.

## Terrain sampler acceptance (checkpoint 3.31)

| Check | Expected result |
| --- | --- |
| Registered suite | 35 C++ cases plus an optional Python case, including terrain_data, terrain_scene_data, terrain_chunk_data, terrain_regions_data, terrain_stream_data, terrain_transition_data and exploration_data; build before running CTest. |
| Default seed/settings | Seed 1337, height limits 8..20, H(0,0)=16 and H(-17,15)=18. |
| Invalid settings | Return false without replacing the output value. |
| Request order | Global traversal and reversed chunk traversal produce identical samples. |
| Prediction scope | No World allocation/mutation; stored edits and RegionMissing remain separate. |
| Application modes | Normal gameplay uses generated terrain; mesh-demo and static benchmark fixtures retain their original scenes. |

No new render-capture series is required for this CPU-only milestone. CTest elapsed time is not an isolated measurement of generation cost, and prior benchmark captures retain their original provenance.

## Terrain construction and spawn (checkpoint 3.32)

| Check | Expected result |
| --- | --- |
| Finite fixture | Seed 1337, 32 × 32 columns, 15,826 occupied blocks, eight known regions and eight nonempty meshes. |
| Mesh oracle | 3,743 represented blocks; 4,480 faces; 8,960 triangles; 1,024 provisional bottom faces. |
| Default spawn | Global feet (0,16.5,0), known-free body bounds and known-solid support; existing physics can ground and jump. |
| Edited spawn | Search stored blocks; a tower or dug center changes the candidate without restoring terrain. |
| Failure | Missing/blocked candidates do not become Air; exhausted search preserves the old body/camera pose. |
| Interactive checks | Walking/jumping, selection/edits, R, F9/F10, pause, resize and clean exit retain their contracts on the terrain. |
| Development demo | F5–F8 retain the original arena; F8 rebuilds that fixture, while R preserves block edits. |
| Static benchmark | The islands64 regression retains 1,664 submitted blocks, 193 draws, 6,912 triangles and four line vertices with frustum off. |

The headless suite is available in data-only, Debug, Release and mesh-demo builds. CPU data checks and raw benchmark reconciliation cover different contracts from native input and visual acceptance; retain the interactive checks alongside the automated suite.

## Chunk-generation acceptance (checkpoint 3.33)

| Check | Expected result |
| --- | --- |
| Registered suite | Data-only mode remains independent of graphics. |
| Local/global conversion | Chunk (-2,1,0), local (15,2,15), maps to global (-17,18,15). |
| Vertical seam | Column (0,0): Dirt at Y=15, Grass at Y=16 and Air at Y=17. |
| Empty generated data | Ready with Air is valid content, distinct from failure or missing World data. |
| Order and settings | The same version/seed/settings reproduce arrays in reversed order, even after another seed is sampled. |
| Rejected inputs | InvalidSettings or CoordinateOutOfRange, with prior output intact. |
| Finite fixture | Same 15,826 occupied blocks, 3,743 represented blocks, 4,480 faces and 8,960 triangles before edits. |
| Runtime regression | Terrain/spawn, edits/R, interpolation and separate demo/benchmark modes retain their contracts. |

No new render-capture series is required. This milestone changes the generation boundary and does not claim a generation-time or FPS improvement. Future octave/3D-density work needs independent versioned fixtures, cave connectivity/spawn checks and explicit cost measurements before comparison.

## Region lifecycle acceptance (checkpoint 3.34)

Run `terrain_regions_data` with assertions enabled. The full suite passed in data-only Release, Debug, Release and mesh-demo Debug.

| Check | Expected result |
| --- | --- |
| Signed coordinates | Generated cells match the scalar sampler. Out-of-range regions leave storage unchanged. |
| Edit and restore | Removed and placed blocks survive multiple transfers. A cached region cannot be edited through the active World. |
| Border at X=31/32 | Mesh updates include both sides of the seam and exclude diagonal neighbors. |
| Full collections | Eight active and eight edited inactive regions remain intact when a transfer is refused. |
| Pending work | Exactly 512 distinct keys are allowed. Duplicate notifications fit. Additional keys postpone the transition. |
| Safe discard | A single edit in the last cell prevents discard. Reverted content can be discarded and regenerated. |
| Allocation failure | Injected failures preserve active data, cached data and pending updates. The allocator override is local to the test executable. |

A separate local OpenGL check ran with Debug and Release libraries on an RTX 2060. Two adjacent flat regions produced matching CPU and GPU mesh buffers. A border edit changed the 320 × 180 image. Collision at the hole changed from clear to missing and back to clear. The restored frame matched the edited image byte for byte. After undoing the edit, discard and regeneration reproduced the original image. This diagnostic is outside CTest and measures correctness only.

## Player-driven streaming (checkpoint 3.35)

`terrain_stream_data` is the 25th CPU test. It runs in all four configurations.

| Scenario | Expected result |
| --- | --- |
| Startup | 4,096 sampled columns match their heights. The player starts at (0, 16.5, 0). |
| Signed and diagonal shifts | Eight active regions, at most eight cached regions and valid mesh updates on both sides of each seam. |
| Flat terrain traversal | Walk 144 units out and back with eight shifts. Ground support, visual view and downward selection remain valid. Both edits survive. |
| Reset after traveling | Restore the edited spawn height. Blocking all 1,024 candidate columns rejects the reset without moving the player or replacing the area. |
| Cache pressure | A shift that would lose edits is refused. Missing cells stop movement. A return to already cached destinations can still succeed. |
| Pending mesh work | An over-budget transition preserves prior keys and can proceed after synchronization. |

A separate OpenGL check with Debug and Release libraries compared the RTX 2060 vertex and index buffers with fresh CPU meshes through five shifts and a reset. Placing a block at (0, 17, 0) changed the frame. Reset restored the edited image byte for byte and placed the feet at Y=17.5. Removing the block reproduced the initial image. Debug and Release started the streaming scene. Mesh-demo started the fixed arena. All three executables exited normally.

## Incremental transitions (checkpoint 3.36)

All 35 CPU tests passed in data-only Release, Debug, Release and mesh-demo Debug. `terrain_transition_data` covers private snapshots, activation limits, changed destinations and continuous physics with a simulated delay before publication. Previous tests still cover cache exhaustion, rejected resets and signed boundaries.

The [optional GPU test](https://github.com/Vallemoss/voxel-lab/wiki/Getting-Started#incremental-streaming-and-source-layout-checkpoint-336) passed on an RTX 2060 in Debug and Release. It verifies the following behavior with a fixed camera.

- Old frames stay pixel-identical while replacements are incomplete.
- Reversing direction, changing the target, resetting or applying an edit releases pending buffers.
- Committed vertex and index buffers match fresh CPU extraction across five transitions.
- Returning to the edited spawn restores the same image. Undoing that edit restores the original image.

The edited test route took 45, 49, 54, 54 and 54 loading calls. These counts include an extra cache check where an edited region must be preserved. They are separate from the unedited timing route.

## Exploration acceptance (checkpoint 3.37)

`exploration_data` covers empty and invalid intervals, nearest-rank percentiles, 1% tail rounding, a one-frame summary and the fixed route's reversal and total distance. At checkpoint 3.37, the CPU suite contained 27 cases in all four configurations.

The integration route requires every physics frame to succeed, retain ground support and avoid horizontal blocking. Completion requires eight committed shifts, no pending candidate, the original region center and the original X position. Raw CSVs can independently reproduce each metric. In the local accepted captures, all 5,760 indices, eight transition records, route positions and 96 memory samples were reconciled with the summary.

## Hills and repeated captures (checkpoint 3.38)

The interval/route test adds endpoint clamping, reversal, arrival and finished-controller checks. The integration workload accepts temporary horizontal contact and airborne frames, then requires the complete 144-unit excursion, return to the starting area, eight published transitions and no pending candidate.

Before warmup, the hills scenario places Dirt one block above the generated surface at X/Z=(0,3) and removes the bottom block at (0,0,4). At completion it queries stored data to confirm both changes survived unloading and restoration. Failure changes the report status to `edit_restoration_failed`. The edits are off the walking line and do not act as obstacles on the route.

Raw reports include Y, ground state and jump events. `tools/capture_exploration.py` independently recalculates percentiles, FPS, the slowest 1% average and sampled memory maxima. Reports and series stay Git-ignored under benchmark-results.

The three repeated flat VSync captures also passed reconciliation. They each contained 5,760 frames and eight transitions. Source context was 35de222 and clean in all six accepted reports.

## Loading timer validation (checkpoint 3.39)

Checkpoint 3.39 retained 35 CPU tests. The OpenGL integration test also enables timing records during transitions and checks their generation containment and chunk/upload counters while comparing images and buffers.

For every accepted v3 row, the capture verifier checks finite nonnegative component durations, generation contained by terrain preparation, disjoint loading components contained by the loading call, swap duration contained by the frame interval and the combined outer scopes contained by that interval. It verifies that uploaded meshes do not exceed rebuilt chunks or the per-update budget, and that nonzero upload counts have nonzero byte totals. Complete routes must contain generation work and uploads.

After the final commit, all 35 CPU tests passed in data-only Release, Debug, Release and mesh-demo Debug. Timed OpenGL transition tests passed in both Debug and Release, including canceled uploads and restored frame equality.

All six clean Release captures at fe81d5d passed the verifier, including eight transitions per run and retention of both edits on hills.

## CPU mesh experiments

[Methods, results and per-revision samples](https://github.com/Vallemoss/voxel-lab/wiki/Mesh-Performance) cover the mesh fixtures and the independent surface reference test.

## Statistics and timing tools

Checkpoint 3.51 passed 30 C++ tests and the Python comparison test in Debug, Release, data-only and mesh-demo configurations. The separate OpenGL probe passed in Debug and Release. The expanded panel test uses a hidden 960x540 window. It checks the scaled bitmap before timing. It does not automate physical keyboard input.

```powershell
cmake --build build/release --target terrain_gpu_tests
.\build\release\terrain_gpu_tests.exe --panel-benchmark
.\build\release\mesh_worker_benchmark.exe
```

The worker tool compares the calling thread alone against one caller and one helper. It runs on a fixed world. The gameplay path remains single threaded.

## Checkpoint 3.52

The Python suite checks settings mismatches, malformed samples, nonfinite values, outliers, cross-format comparisons, chart structure and the breakdown of the longest frame of each run. The normal CTest run includes the suite when Python 3 is available. Run `python -B tests/compare_exploration_tests.py` to check it independently. The GPU probe uses a current OpenGL context and a separate target.

A fresh Release build at 2d81c83 used a new Ninja build directory and the MSYS2 UCRT64 toolchain. All 31 CTest cases and the separate OpenGL integration probe passed. The four regular configurations also passed at the same revision.

### World generation 3.53

All 32 registered tests passed in data-only, Debug, Release and mesh-demo builds. The OpenGL probe passed in Debug and Release. [Checks and measurements](https://github.com/Vallemoss/voxel-lab/wiki/World-Generation) include the 3.53 fixture.

### World generation 3.54

All 33 registered tests passed in data-only, Debug, Release and mesh-demo builds. The OpenGL probe passed in Debug and Release. [Checks and measurements](https://github.com/Vallemoss/voxel-lab/wiki/World-Generation) include the 3.54 fixture.

### World generation 3.55

All 34 registered tests passed in data-only, Debug, Release and mesh-demo builds. The OpenGL probe passed in Debug and Release. [Checks and measurements](https://github.com/Vallemoss/voxel-lab/wiki/World-Generation) include the 3.55 fixture.

### World generation 3.56

All 35 registered tests passed in data-only, Debug, Release and mesh-demo builds. The OpenGL probe passed in Debug and Release. [Checks and measurements](https://github.com/Vallemoss/voxel-lab/wiki/World-Generation) include the 3.56 fixture.

### World generation 3.57

All 36 registered tests passed in data-only, Debug, Release and mesh-demo builds. The OpenGL probe passed in Debug and Release. [Checks and measurements](https://github.com/Vallemoss/voxel-lab/wiki/World-Generation) include the 3.57 fixture.

## Atlas and continuity validation

All 59 CTest entries pass in Debug, Release, data-only and mesh-demo. The `atlas_data` suite validates every active tile edge at each resolution, the grass-side/dirt join, packed material/normal combinations and failure preservation. Asset validation checks the 12-tile manifest and sheet dimensions. Independent GIMP validation covers all 36 prepared tiles. Debug and Release OpenGL probes verify array depth, layer size and frame identity with the former renderer using the same corrected artwork. [Data and fixtures](Texture-Atlas) distinguish art corrections from submission changes.

## Wide worlds — checkpoint 3.88

All 69 CTest entries passed in Debug, Release, data-only and mesh-demo. The Debug/Release OpenGL probes additionally test distant pixels, fog switching, buffer ownership and cleanup. New CPU tests cover signed generation equivalence, signed save settings, vertical spawn/streaming, tile winding, cache cancellation/eviction, fog coverage, edited heightfields, controls and maximum-radius bounds. [Final data](Wide-Worlds#final-clean-captures) record the clean Release capture revision.

## Semantic test suites

CPU regressions are grouped by world, player, terrain, rendering, persistence and diagnostics. Atlas decoding and the two Python tools retain their explicit entry points. Every former checkpoint case was audited and retained under a descriptive name because it protects an active contract. Numeric historical filenames and orphaned standalone executables were removed. tests/manifest.json records the migration. CTest labels select a subsystem without reducing the complete regression battery. GPU probes remain opt-in and separate from headless data tests.

## Current regression workflow

Thirteen registered CTest groups cover durable world, player, terrain, rendering, persistence, diagnostics, allocation-fault, atlas, worker-equivalence and four Python-tool suites. Historical checkpoint numbers are replaced by descriptive contracts; tests/manifest.json records the source migration. Allocation failure injection stays process-isolated because it overrides global allocation operators. GPU probes are explicit and are not part of data-only builds.

Run ctest --test-dir build/release --output-on-failure for the complete CPU battery. Add -L terrain or another subsystem label for focused checks. A suite executable accepts --list and --case <name>. Build terrain_gpu_tests explicitly, then run python tools/run_regressions.py --build-dir build/release --output benchmark-results/new-validation --gpu --require-clean for a combined provenance-aware capture. Destinations are never overwritten. Reconfigure and rebuild after a commit when a clean benchmark of that revision is required; this is not necessary after every documentation-only commit.

Manual acceptance: dig a narrow shaft, look up from below and through a real opening, repeat rapid downward edits, return to the surface, toggle F3+G at negative chunk coordinates, and compare Plains/Highlands. Automated probes cover their underlying contracts; visual acceptance remains a separate check.

## HUD and torch regression

Build the explicit hud_gpu_tests and torch_gpu_tests targets before running tools/run_regressions.py with --gpu. Both need a desktop OpenGL 3.3 context. Torch checks compare sealed darkness, placed and held sources, exact source removal and raw/unlit output. The ordinary CTest suites remain usable without graphics.

```powershell
cmake --build build/release --target terrain_gpu_tests hud_gpu_tests torch_gpu_tests streaming_probe surface_features_benchmark --parallel 2
python tools/run_regressions.py --build-dir build/release --output benchmark-results/torch-validation --gpu --require-clean
cmake --build build/release --target lighting_benchmark --parallel 2
.\build\release\lighting_benchmark.exe
```

Reconfigure and rebuild after committing when --require-clean is used. This refreshes configuration-time provenance; it does not require a new source commit for every local capture.

The HUD GPU regression also compares sampled opaque pixels with the original concept crop and the nine translated selection compositions. The asset suite verifies full PNG scanline reconstruction, checksums, color/alpha hashes, transparent corners and opaque slot interiors. These checks protect art fidelity as well as functional selection behavior.


## Lighting continuity (3.139)

Build `torch_gpu_tests` explicitly and run it from the source root. It includes actual terrain-shader probes for heightfield/cave provenance, native plant-root roof coverage, unequal-channel interpolation, solid markers, wall/corner connectivity and sky-only temporal publication. A separate real-mesh/native-plant scene requires positive daylight and identical fixed-camera output across six signed light anchors. The `regression.render` suite adds a separate-occupancy case and exhaustive cube-graph diameter proof. Source/roof removal and the original HUD pixel comparison remain required. See [Hotbar and Torches](Hotbar-and-Torches) for the bounded transition and measurement limits.


## Faithful torch body (3.140)

The render suite checks all five rigid mount meshes against geometric normals, nondegenerate triangle winding, UV range and existing body selection bounds. A separate CPU case projects full visual bounds through five viewport aspects. The torch GPU runner checks eight frames at four exact framebuffer sizes and all five mount states in front of/behind the cave wall. Native desktop resize events are outside that offscreen viewport proof. Asset checks pin the exact approved body PNG and mesh include hashes; the original hotbar pixel hashes are unchanged.


## Volumetric fire and smoke (3.141)

Two additional C++ cases verify closed volumetric flame winding/actual head contact and bounded source-stable smoke/active-time behavior. The graphics runner verifies 5 mounts x8frames x8angles, front/hidden terrain, eight effects-off/on frames at four exact viewport sizes, visible low-alpha smoke and complete GL-state restoration. The empty-world held path keeps a valid enabled instance attribute. Smoke budgets include the held source. Tests do not claim physical smoke simulation or continuous source-rank changes.


## Final acceptance (3.143)

`tools/compile_lighting_acceptance.py` compiles the versioned common microbenchmark against existing clean historical/current engine objects. Scope, raw samples, binary/asset hashes and nearest-rank percentile rules are linked from [Hotbar and Torches](Hotbar-and-Torches). The clean Release `run_regressions.py --gpu --require-clean` battery passed ten named checks, including the 13 CTest groups. Configuration-specific matrix results accompany the final evidence. Performance regressions from the larger roof footprint and connected reconstruction are explicit; this milestone claims correctness and visual acceptance, not a speedup.

## Responsive HUD (3.144)

`responsive_hotbar_fraction_and_centered_labels` checks 40% usable-width sizing and centered labels independently of OpenGL. The explicit `hud_gpu_tests` target checks 216 compositions in four actual framebuffer sizes, including all nine slots, alpha 0/0.5/1 and reserved-right widths 0/180. The name-cell asset hash and transparent lower-arrow rows are checked by `tools.ui_assets`. Run from the repository root:

```powershell
cmake --build build/release --target hud_gpu_tests torch_gpu_tests --parallel 2
.\build\release\hud_gpu_tests.exe benchmark-results/new-responsive-hud
.\build\release\torch_gpu_tests.exe
```

Use a fresh capture directory. Native window-resize events and subjective readability on every display remain outside this offscreen pixel proof.

Checkpoint 3.144 passed all 13 Release CTest groups before the commit with the same implementation bytes. Final clean-source Release reconfiguration/build at `0a1b849` and both HUD/torch GPU checks passed; [hashes and exact scope](data/hotbar-responsive-3-144.json) distinguish these checks from historical configuration matrices.
