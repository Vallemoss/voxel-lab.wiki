# Architecture

## TECHNICAL DIRECTION

- Write the game and its renderer in C++20.
- Start with OpenGL 3.3 Core features.
- Use GLFW for windows, context creation and input.
- Use GLAD 2 to load OpenGL functions.
- Use GLM for vector, matrix and camera calculations.
- Keep world data independent of rendering details.
- Develop through small, working milestones with explicit tests and Git history.

The long-term performance goal is lower resource consumption in comparable scenarios than Minecraft Java Edition with optimization mods. No controlled comparison has been made. Such comparisons require documented hardware, settings, scene complexity and simulation differences.

## PROJECT STRUCTURE

```text
voxel-lab/
  CMakeLists.txt
  main.cpp
  src/
    app/          Camera, input, terrain loading and the development demo
    diagnostics/  Benchmark fixtures, reports, timing and build metadata
    player/       Body, physics, collision, view, selection and editing
    render/       Surfaces, meshes, visibility and OpenGL rendering
    terrain/      Sampling, generation, region ownership and streaming
    world/        Coordinates, blocks, chunks, regions and change tracking
  tests/          CPU suites and the optional OpenGL integration test
  assets/textures/{low,medium,high}/atlas.png
  external/glad/
  external/stb/
  licenses/
  README.md
  LICENSE
  THIRD_PARTY_NOTICES.md
```

| Module | Responsibility |
| --- | --- |
| CMakeLists.txt | Build targets, dependency discovery, language standards, options and CTest registration. |
| main.cpp | Window/context setup, frame timing, orchestration and shutdown order. |
| Block | Shared prototype cell types; independent of storage and rendering. |
| Coordinates | Integer grid positions and signed block/chunk/region address conversion. |
| SceneSpace | Inverse position translations between global World data and the fixture rendering frame; standard-library only. |
| Raycast | Bounded read-only centered-cell traversal, hit/availability/limit results, entry normals and English diagnostic formatting. |
| BlockEditing | Fresh visual-eye gameplay rays, physical/visual placement guards and tracked mutations; physical-eye/point APIs retained for tools and existing tests. |
| Collision | Finite AABBs, strict overlap, bounded occupancy queries and nearest-contact one-axis sweeps; no graphics dependency. |
| PlayerBody | Authoritative global double-precision feet, body dimensions and validated feet/eye/bounds conversion. |
| PlayerMovement | Bounded transactional displacement, swept paths, axis sliding and whole-body spawn/reset validation. |
| PlayerPhysics | Fixed-tick gravity/jumping, support/snap and transactional body/state updates, including two adjacent confirmed tick snapshots. |
| PlayerView | Read-only visual interpolation, bounded envelope validation, safe current-pose fallback and a shared global double eye. No graphics dependency. |
| PlayerTestScene | Deterministic 32 × 32 development arena, explicit restoration of absent arena regions and tracked whole-arena reset. |
| Chunk | Fixed cell storage with checked local block access and occupied-cell counts. |
| Region | Positioned chunk grouping; resolves global block coordinates within that region. |
| World | Owned region collection, explicit allocation/removal, global queries, mutation notifications, tracked clear/reset and world-wide occupied-cell counts. |
| TerrainChunk | Initial Chunk data from global chunk coordinates, whole-coordinate validation and output confirmation; no World writes or allocation. |
| TerrainRegions | Explicit region activation, session caching and safe discard of unmodified terrain. |
| Exploration | Fixed traversal and interval statistics without graphics dependencies. |
| ExplorationRun | Dedicated rendering executable, host timing, process memory and raw report export. |
| TerrainLoading | Owns a pending terrain transition and its OpenGL replacements, handles cancellation and coordinates publication. |
| TerrainStream | Window selection, atomic shifts, cache pressure and safe returns to the origin. |
| TerrainScene | Bounded owned World construction and center-out spawn queries against actual stored content; no graphics dependency. |
| Terrain | Versioned pure height/block sampling from a seed and signed global coordinates; no World allocation, mutable random state or graphics dependency. |
| WorldChanges | Deduplicated changed-chunk keys; block-face and region-face invalidation rules, independent of graphics. |
| Camera | Render-space visual-eye pose, direction and immediate mouse rotation; presentation position derives from PlayerView. Depends on GLM. |
| Input | Mouse orientation, capture/focus state, normalized horizontal velocity, active elapsed time, fresh jump/reset/edit intents, material selection and an edge-triggered interpolation toggle; no direct position or World writes. |
| Frustum | Six inward OpenGL clip planes, conservative AABB separation and invalid-input retention; no GLM/OpenGL dependency. |
| Bounds | Finite inclusive geometry bounds, empty/flat handling and checked translations; separate from positive-volume collision rules. |
| BenchmarkScene | Versioned deterministic workload descriptions and bounded World initialization; no graphics dependency. |
| Benchmark | Command parsing, bounded warmup/capture state, stable counters, raw samples and unique CSV/summary export; no graphics dependency. |
| RenderBenchmark | Fixed overview/away views, swap-return cadence, focus/size interruption checks and run metadata. |
| BuildInfo.hpp.in | Configure-time build/Git context template; generated header stays inside build/. |
| Renderer | Cached local mesh bounds, per-frame frustum decisions, textured chunk draws, staged mesh synchronization, a static line pass for crosshair/outline, depth-state control, outward-face culling and complete GPU resource cleanup. |
| MeshEditDemo | Optional development-only F5-F8 key transitions for fixed-scene block/region edits; excluded from normal builds. |
| Performance | Frame-duration aggregation, report/session statistics and counters for indexed triangles plus line draws/vertices; standard-library only. |
| Surface | CPU unit-face descriptors for a target chunk, using global World neighbors and explicit missing/out-of-range policies. |
| Mesh | CPU chunk-local vertices, UVs, 32-bit indices, per-material index ranges and counts of blocks represented by faces; independent of graphics. |
| tests/world_tests.cpp | Missing/known data, region collection limits/lifetime, signed border routing, extreme coordinates and fixture regressions. |
| tests/chunk_tests.cpp | Chunk/region storage, signed conversions, boundary and invalid-write checks. |
| tests/performance_tests.cpp | Deterministic timing, counter, report reset, formatting and invalid-sample checks. |
| tests/surface_tests.cpp | Opaque occlusion, descriptor validity, seam ownership, missing-neighbor transitions, complete chunks and coordinate boundaries. |
| tests/mesh_tests.cpp | Local geometry, UVs, outward winding, index bounds/ranges, material routing, negative-coordinate seams and represented-block counts. |
| tests/world_changes_tests.cpp | Mutation footprints, no-op/failure rules, availability transitions, signed region seams and incremental-cache equivalence to a complete rebuild. |
| tests/raycast_tests.cpp | Centered cells, reach, normals, exact ties, signed borders, unknown data, numerical/traversal limits, underside selection and an independent ray/box oracle. |
| tests/editing_tests.cpp | Break/place results, current-world targets, rejected edits without mutation, candidate availability/occupancy, camera-point overlap, reach and signed chunk/region borders. |
| tests/collision_tests.cpp | Player bounds/eyes, contact/penetration, availability and purity, budgets, signed borders, int limits and 500 independent occupancy-oracle queries. |
| tests/movement_tests.cpp | Swept path and nearest contact, six axes, sliding, unknown data, signed seams, budgets/rollback, safe spawn, 500 sweep-oracle queries and 1,000 random moves. |
| tests/player_editing_tests.cpp | Required body-eye origin, body overlap despite an exterior eye, allowed exact contact, fresh break targets and mutation-free refusals. |
| tests/physics_tests.cpp | Gravity/rest, jump/ceiling rules, known support versus unknown barriers, time partitions, pause/clamp and late-tick rollback. |
| tests/player_scene_tests.cpp | Arena geometry and independent face counts, spawn landing, regional restoration and preservation of the original CPU fixture. |
| tests/terrain_regions_tests.cpp | Region contents, edit restoration, capacity limits, seam updates and allocation failures. |
| tests/terrain_transition_tests.cpp | Incremental preparation, cancellation, ownership and continued movement. |
| tests/terrain_gpu_tests.cpp | Optional OpenGL test of buffer lifetime, frame stability and restored geometry. |
| tests/terrain_stream_tests.cpp | Physical traversal, cached edits, signed window shifts and rollback. |
| tests/terrain_chunk_tests.cpp | Global/local mapping, signed seams, vertical layers, fixed cells, order independence and unchanged output on failure. |
| tests/terrain_scene_tests.cpp | Exhaustive known-cell and independent surface/mesh oracles, ownership, edited-world spawn, clearance/support, failure preservation and bounded search. |
| tests/terrain_tests.cpp | Fixed generation vectors, valid/invalid settings, signed borders/extremes, request-order independence, seed variation and Grass/Dirt/Air layers. |
| tests/view_tests.cpp | Adjacent/zero/multiple ticks, alpha, safe history fallback, visual targeting, dual placement guards, sampling purity and history rollback. |

Only runtime assets are included in the public tree. Editable art masters remain locally under art/textures/blocks/, which is ignored by Git and backed up separately. They are not required to build or run the program.

Headers declare interfaces and shared types. Each implementation is compiled separately and linked once. Personal checkpoint guides and reference solutions remain outside this repository.

## Runtime ownership and update order

Input requests horizontal velocity, fresh jump/reset/edit actions and F10 mode changes without moving CameraState::position. main owns the authoritative PlayerBody and PlayerPhysicsState. After demo edits/reset validation, physics commits body/state and the last adjacent tick pair. PlayerView samples a safe visual pose; the camera receives its eye. Gameplay editing uses the same visual origin, then dirty meshes and selection are refreshed before drawing. The visual snapshot is frozen for the frame, including after a block edit. Mouse yaw/pitch remain immediate.

World storage and mesh invalidation remain unchanged. Collision queries do not write World or allocate regions. The generic point-guarded applyBlockEdit remains available for tools and its existing tests; runtime editing uses applyPlayerViewEdit and requires valid physical and visual body volumes. The physical-eye applyPlayerBlockEdit remains available as a separate API.

The physics module has no graphics dependency. Each tick uses PlayerMovement for swept displacement instead of directly changing feet through unvalidated integration. The arena initializer is separate from initializeTestWorld, which retains the 27-block fixture used by existing CPU tests. Stored chunks containing Air do not produce geometry simply because storage exists.

## Simulation and presentation boundaries

PlayerTickHistory captures before/after each confirmed tick inside the transactional physics copy. Multiple ticks keep only the final adjacent pair; zero-tick frames retain those endpoints while fractional time advances. Presentation never writes its interpolated feet back to the physical body or changes the simulation clock.

The single-threaded frame performs no World writes between its initial visual sample and the fresh editing sample, so both derive the same eye. After an edit, the existing frame snapshot remains the camera/ray origin while selection is recomputed against updated data. Later frames validate history against the current World. Pause/reset, mode changes and external demo notifications invalidate old paths. Concurrent World mutation would require an explicit snapshot/version policy before relaxing this ordering.

## Geometry bounds and controlled captures

ChunkMeshData accumulates a tight local Bounds3 from emitted vertices. Empty geometry has present=false; point/flat geometry remains valid. GpuChunkMesh copies the bounds with its successfully committed mesh resources. Diagnostics translate the cached box with the same offset used by the model transform. Rotation or scaling of chunks is outside this translation-only contract. These boxes do not replace physical collision volumes.

voxel_bounds is independent of rendering; voxel_mesh links it publicly. voxel_benchmark links voxel_diagnostics and has no graphics dependency. The game adds RenderBenchmark.cpp and consumes generated/BuildInfo.hpp from a private binary include directory. Its template records CMake configuration-time build type, revision and clean/dirty state when Git is available. It does not identify an arbitrary later executable or automatically refresh on every source edit.

main validates command-line arguments before opening a window. Benchmark mode branches after world/renderer initialization, bypasses the interactive controller and releases the renderer/context through its own shutdown path. Running without options preserves the normal player loop. benchmark-results/ is ignored and contains local measurement artifacts, not required source/runtime assets.

## Visibility decisions and retained ownership

voxel_visibility builds Frustum.cpp, links voxel_bounds publicly and is consumed by the game and frustum_tests. The renderer extracts planes once per frame from its float projection * view, then tests each cached box after the same render-space translation used for drawing. No World query, mesh rebuild or resource release is caused by camera-only rejection.

An enabled, valid separation skips the complete mesh before model setup, binding and material draws. Considered/submitted/culled counters describe nonempty resident mesh records, not all reserved chunks. Invalid inputs retain the mesh. The independent line pass remains active, and disabled mode keeps every resident mesh without plane extraction. This is distinct from back-face and occlusion culling.

## Deterministic workload boundaries

BenchmarkCase selects overview/away; BenchmarkScene selects Arena/Islands8/Islands64. The parser stores these independently and requires --benchmark for --benchmark-scene. Normal non-demo gameplay constructs TerrainScene. The development demo without benchmark arguments initializes PlayerTestScene. Benchmark mode always initializes the selected static fixture before renderer setup, applies its projection and passes the unchanged explicit BenchmarkPlan{}. No terrain/seed command-line option is added.

voxel_benchmark_scene compiles BenchmarkScene.cpp and publicly links voxel_world. Its header forward-declares World; implementations/tests include the complete definition where needed. The parser uses the workload enum without constructing a World. benchmark_scene_tests also links voxel_mesh to verify actual geometry independently of a graphics context.

RenderBenchmark derives camera eye/target from the selected static specification, checks actual mesh count/represented-block/index totals and projection against that specification before measuring, and records actual cache sums separately from expected fixture values. A mismatch returns an error before creating a capture. Per-frame Renderer/frustum code remains workload-independent. Scene initialization and GPU setup remain outside the sampled render cadence.

## GPU measurement boundaries (checkpoint 3.29)

voxel_gpu_timing compiles GpuTiming.cpp without OpenGL and owns bounded CPU samples, state transitions, counter-range validation and CSV formatting. voxel_benchmark publicly links it. GpuTimer.cpp belongs only to the game executable and manages eight OpenGL query objects; GPU handles never enter the CPU data module. Copying the timer is disabled, and its destructor releases queries while the window context remains current.

RenderBenchmark owns both objects for one capture. Available old results are collected before new work; a pending slot is never reused. Each issued interval brackets drawFrame. Only an accepted cadence sample receives the ticket/index; warmup, baseline and rejected frames remain unretained. A busy pool records skipped without pausing rendering. Post-capture polling has a 0.25-second target limit, then remaining retained results become unavailable. Query setup, drain and export remain outside the sampled cadence. The ordinary game and flag-off benchmark issue no timer queries.

## Host wall timing and repeated captures (checkpoint 3.30)

BenchmarkSample stores an optional hostDrawSeconds beside the accepted cadence interval and draw counters. BenchmarkSession records the requested mode. Existing callers retain their default flag-off behavior. Missing, negative, nonfinite or unsafe values invalidate a host-enabled sample before it enters the accepted vector. Zero remains valid. The optional value is stored inline; it increases the sample layout even with timing off, so same-executable controls remain necessary.

RenderBenchmark reads steady_clock immediately before and after drawFrame only when --host-timing is enabled. GPU query boundaries surround those reads, and the combined GPU scope explicitly includes them. Events, swap, query boundaries and accepted-sample storage are outside the host scope; synchronous driver work and waiting inside drawFrame are included. Clock-period metadata describes the nominal tick unit rather than actual measurement accuracy.

Host data is attached only to accepted cadence samples. Export validates every retained value, writes host_samples.csv when enabled, and publishes all CSVs before the final version-4 summary. The new host_timing_data test links the existing graphics-independent voxel_benchmark library. No game dependency, renderer geometry or physics contract changes.

## Procedural sampling boundary (checkpoint 3.31)

voxel_terrain compiles Terrain.cpp and TerrainChunk.cpp and exposes the shared header directory. The sampler and chunk builder have no graphics dependency or World allocation. terrain_tests links this library; terrain_chunk_tests also links voxel_world to read generated data through getChunkBlock. voxel_terrain_scene publicly links voxel_terrain and voxel_world and applies generated solids to a fresh World through tracked writes.

sampleTerrainHeight depends only on algorithm version, settings and global X/Z. sampleTerrainBlock predicts initial content. Neither replaces queryBlock: edited content, availability and collision belong to stored World data. TerrainScene constructs that data through tracked operations and validates spawn against it. See [Procedural Terrain](https://github.com/Vallemoss/voxel-lab/wiki/Procedural-Terrain) for the contracts.

## Terrain ownership and startup (checkpoint 3.32)

createTerrainWorld returns unique_ptr<World> for a newly built instance. Invalid settings/layout or allocation failure return null; local ownership releases partial construction without clearing an existing World. This factory remains available as a finite test fixture. Gameplay now references the active World owned by TerrainStream. World copying remains disabled. Renderer resources are released before context teardown and before the selected World owner leaves scope.

resetPlayerPose proposes copies of body and camera, chooses terrain spawn or the legacy fixture pose, then confirms both only after camera synchronization succeeds. The three startup/reset/recovery paths select the same scene policy. Successful reset clears physics/history through the existing caller; failure preserves pose. Terrain generation stays outside drawFrame.

## Whole-chunk generation boundary (checkpoint 3.33)

sampleTerrainChunk accepts global chunk coordinates and reconstructs block origins in int64_t. It validates the complete chunk on all axes before narrowing to int. A local candidate contains all ChunkSize-cubed cell types; output is replaced only on Ready. InvalidSettings and CoordinateOutOfRange preserve prior output. Ready can contain only Air and does not imply that a World region is loaded.

The factory requests chunk-aligned X/Z positions and the required vertical range, then writes solids through setBlock into newly allocated known-Air storage. Direct writes are limited to the generator's local candidate array; stored World updates retain notifications. The factory is not a periodic regeneration policy for edited data. Repeated X/Z evaluation in different vertical chunks is permitted; this boundary does not claim lower generation cost.

TerrainAlgorithmVersion remains 1 because per-block results are unchanged. Future octave/volumetric rules require explicit settings/versioning and separate generation tests.

## Region ownership (checkpoint 3.34)

`voxel_terrain_regions` links `voxel_terrain` and `voxel_world`. A single thread owns each `TerrainRegionSet`, including its immutable generation settings, active World and inactive cache. Use the lifecycle API for region transfers and `setBlock` for tracked edits in the active World. Direct map changes bypass these guarantees.

Each activation or deactivation prepares a copy of the pending mesh updates before changing ownership. A new region is generated in a private map node. Restoration and deactivation transfer the existing node between maps without copying its block arrays. After a successful transfer, the controller swaps in the prepared updates. Allocation failure leaves both collections and the original updates intact.

## Player-driven region streaming (checkpoints 3.35–3.36)

`voxel_terrain_stream` links the region controller and terrain scene libraries. Normal gameplay uses `TerrainStream`. Development and benchmark modes continue to own a separate fixture World.

1. Physics confirms the player position against known data.
2. `terrainDestination` checks the physical feet against the current window. Stable frames skip staging.
3. A shift copies the region maps and pending mesh keys into temporary storage. Outgoing nodes are kept separately while cached destinations are restored. Only unchanged entries can be discarded to make room.
4. A successful transition swaps the maps and pending keys into the existing World. The World reference stays valid. References to individual regions must be reacquired.
5. The game invalidates visual history on a shift, samples the eye, applies edits, synchronizes meshes and refreshes selection.

A failed shift leaves the previous area and its pending updates intact. A rejected cache target is remembered to avoid repeating generation every frame. Moving back inside the threshold or applying a block edit allows another attempt.

## Staging and publication

`main.cpp` calls `advanceTerrainLoading` once per active gameplay frame after physics. A `TerrainTransition` holds private world data. A `MeshBatch` holds candidate GPU objects. Preparing a new window never makes its partial meshes visible.

| Stage | Work per call |
| --- | --- |
| Snapshot | Copy the bounded region maps and pending keys, then separate outgoing nodes. |
| Activation | Restore or generate at most one region. Retained entries are skipped. |
| Cache pressure | Check at most one candidate against the generator. Retain edits and refuse unsafe eviction. |
| Mesh preparation | Visit at most 16 pending keys and rebuild at most two occupied chunks. Missing and air-only probes still consume keys. |
| Publication | Recheck body clearance, commit the meshes and swap region ownership before the next draw or physics step. |

A changed target, an applied edit or a reset invalidates pending work. Cancellation releases staged GL objects while the context is current. Startup, explicit resets and direct edit updates still run synchronously. The CPU reference path drives the same preparation stages to completion in one call.

## Exploration capture (checkpoint 3.37)

`voxel_exploration` supplies the route and summary statistics. It builds in data-only mode. `exploration_benchmark` links the game renderer, terrain loading and physics systems and uses the same generated build metadata as the game. It has no input-control callbacks. The capture reserves frame and transition storage before warmup and writes files after sampling.

## Repeated exploration (checkpoint 3.38)

The flat route retains its fixed update count. The hills route uses `ExplorationRoute` to choose horizontal velocity from confirmed physical X, reverses at X=144 and finishes at X=0. Collision delays cannot shorten the intended distance. This controller belongs to the diagnostic workload; gameplay input is unchanged.

`tools/capture_exploration.py` launches a series, checks every completed report and writes an aggregate JSON file after all runs succeed. It verifies frame indices, numerical summaries, return position, transition counts, per-stage duration bounds and sampled memory maxima. It requires Python 3 and the standard library.

## Optional loading timers (checkpoint 3.39)

`diagnostics/LoadingTimings.hpp` contains the sample record and a scoped steady-clock accumulator. The benchmark passes a record through `advanceTerrainLoading`, region preparation and mesh preparation. Default gameplay calls omit the record, so these additional clocks are not queried.

The ordinary region activation/discard signatures remain available for callers and function pointers. Timed variants pass a generation accumulator to the same internal generator. A scoped accumulator records time even when a measured function returns early.

## Measurement tools and diagnostics (3.40 through 3.52)

The production renderer reads a stable chunk neighborhood, computes occupancy rows and submits packed corners plus 16-bit indices. The separate statistics panel uses a CPU bitmap in `src/diagnostics` and an optional framebuffer in `src/render`. Interactive rendering alone owns this pass.

The optional `mesh_benchmark` target times serial work. With testing enabled, `mesh_worker_benchmark` compares a bounded pair of threads to the serial output on an immutable fixture. The live loop still owns world mutations and OpenGL calls on the context thread. `tools/compare_exploration.py` reads verified series offline and creates Markdown tables or transparent SVG charts.

## World persistence

The persistence module owns bounded snapshot validation, deterministic encoding, exclusive disk publication and reconstruction. It depends on CPU terrain and world data. Application startup restores before renderer creation and chooses a safe origin spawn. Explicit shutdown capture includes active and cached edits. The renderer does not own world files.

## Atlas decoder boundary

`voxel_atlas` and the shared `voxel_stb` decoder can run without a graphics context. `src/render/Atlas.hpp` defines the fixed sheet contract, and `Atlas.cpp` validates dimensions and extracts four active RGBA layers. OpenGL texture creation and ownership remain in Renderer. The [atlas page](Texture-Atlas) records the packed-vertex material budget and matching-edge checks.

## Wide-world rendering boundary

HorizonMesh constructs CPU heightfield tiles independently of OpenGL. HorizonCache owns bounded requests, LOD selection and edited-column sampling. HorizonRenderer owns GPU uploads and deletion. Renderer shares material lighting with detailed meshes and masks distant geometry inside the committed near volume. View distance expands visualization rather than active world storage. [Wide worlds](Wide-Worlds) records the resource scopes and limits.

## Surface and regression modules

terrain/BiomeFields defines deterministic Plains/Highlands influence. Terrain profiles 8–10 connect those fields to versioned voxel density, while SurfaceSurvey exposes read-only generated feature tags. diagnostics/DebugView formats spatial information and constructs border line geometry without GLFW/OpenGL dependencies. Test sources are grouped by subsystem with a shared harness and descriptive cases. GPU integration remains separate. app/TerrainLoading replays live edits into prepared candidates and selectively invalidates stale pending meshes instead of starving the transition.

## Surface and fluid presentation

TerrainVisual owns bounded CPU sample reuse for exact vertical geometry. SurfaceFeatures constructs shared pixel-run plant prototypes and deterministic supported instances. FeatureRenderer owns their instanced GL buffers. FluidSurface extracts seam-aware fluid faces; FluidRenderer handles opaque lava and sorted transparent water. WaterEffects identifies bounded pool impacts, and WaterEffectRenderer draws animated foam/ripples. Tests remain grouped by subsystem rather than checkpoint number.

## Native and distant visual ownership

The physical region window is distinct from the camera-centered native visual window. Completed full-height native columns own their XZ footprint; distant surface or density tiles fill remaining visual coverage. Pending columns publish atomically. CPU generation ranges share prepared fields without changing generator profile IDs. Surface support has a separate bounded cache, invalidated on local edits. Streaming-Stability documents coverage bounds and acceptance limits.

## Bounded background horizon construction

HorizonWorker owns one CPU thread, fixed two-entry request/result rings and immutable region snapshots. HorizonCache revisions gate publication; only the render thread uploads buffers. Native and decorative caches have separate invalidation contracts. Runtime-Performance-and-Movement documents live budgets and measurement scopes.

## Hotbar and local lighting ownership

player/Hotbar.hpp owns palette selection and its transient label timer without graphics dependencies. world/Torch.hpp defines appended orientation IDs and body bounds; TorchSupport applies tracked support removal. TorchGeometry and LightVolume provide testable CPU geometry and lighting data. The interactive application owns HotbarOverlay, TorchRenderer and LocalLighting and releases their GPU objects before context teardown. Lighting column/cell caches are bounded and invalidated by edits. No lighting job reads mutable World data from a background thread at this stage.
