# Roadmap

## ROAD MAP

Checked features have been implemented and tested; the green check marker highlights completion. Unchecked items are planned work; their order may change as the project develops.

### Foundation and first frame

- [x] ✅ Set up the C++ toolchain and Git repository.
- [x] ✅ Initialize GLFW and handle initialization failures.
- [x] ✅ Create a window and an OpenGL Core context.
- [x] ✅ Report the GLFW and OpenGL context versions.
- [x] ✅ Load OpenGL functions with GLAD 2.
- [x] ✅ Present a solid-color background.
- [x] ✅ Process window events and shut down cleanly.

### Next rendering milestones

- [x] ✅ Write vertex and fragment shaders and draw the first triangle.
- [x] ✅ Draw an indexed square using two triangles.
- [x] ✅ Adjust the rendering viewport when the framebuffer is resized.
- [x] ✅ Display the first 64 × 64 pixel-art texture.
- [x] ✅ Author block tiles at native 64 × 64 and keep editable masters in a private local art folder.
- [x] ✅ Draw a cube with independent materials on its faces.
- [x] ✅ Enable depth testing and clear the depth buffer each frame.
- [x] ✅ Add explicit model, view and perspective projection transforms.
- [x] ✅ Add a controllable 3D camera.
- [x] ✅ Base camera movement on elapsed time and normalize combined movement.
- [x] ✅ Handle mouse capture, release, focus changes and camera reset.
- [x] ✅ Separate camera, input and rendering responsibilities into source and header files.
- [x] ✅ Automate the build with CMake and Ninja.
- [x] ✅ Run independent world-data tests with CTest in Debug and Release.
- [x] ✅ Support a data-only build without game or graphics dependencies.

### Voxel world and interaction

- [x] ✅ Define basic block types independently of their meshes.
- [x] ✅ Store and draw a small finite block grid with shared geometry and textures.
- [x] ✅ Test world access, bounds, initialization and occupied-cell counts independently of graphics.
- [ ] Add block-specific states independently of their meshes.
- [x] ✅ Store the finite scene through chunk-backed storage.
- [x] ✅ Group chunks into a finite in-memory region.
- [x] ✅ Test signed global/local coordinate conversion and chunk/region boundaries.
- [x] ✅ Route world queries across a collection of neighboring regions.
- [x] ✅ Distinguish known Air from missing region data without allocating on queries.
- [x] ✅ Bound explicit region creation and test removal, recreation and cross-region access.
- [x] ✅ Extract exposed unit-face descriptors for full opaque cubes on the CPU.
- [x] ✅ Test face ownership, materials, directions, provisional boundaries and signed chunk/region seams.
- [x] ✅ Build textured GPU chunk meshes from the verified surface descriptors.
- [x] ✅ Select full opaque blocks with a bounded camera ray and explicit missing-data rules.
- [x] ✅ Display a centered crosshair and depth-tested block outline, including shared-edge and underside checks.
- [x] ✅ Break and place selected blocks through tracked World mutations.
- [x] ✅ Update affected chunk meshes after edits, including chunk and region borders.
- [x] ✅ Validate fixed block edits, region removal/recreation and resets through an optional development demo.
- [ ] Add partial block shapes and volumetric objects.
- [x] ✅ Define a player-body volume with global feet/eye/bounds conversion.
- [x] ✅ Test bounded read-only CPU collision queries across known/missing regions and signed borders.
- [x] ✅ Integrate body-authoritative flight with swept collision, sliding and blocked unknown boundaries.
- [x] ✅ Protect block placement against body overlap and validate player/camera reset destinations.
- [x] ✅ Add fixed-tick gravity, known-solid ground contact and fresh-press jumping.
- [x] ✅ Expand the gameplay test arena while preserving the original CPU fixture.
- [x] ✅ Add safe visual interpolation between confirmed physics ticks.
- [x] ✅ Align camera, selection and gameplay editing with shared visual-eye rays.
- [x] ✅ Protect placement against both physical and displayed bodies; add F10 comparison and view diagnostics.
- [x] ✅ Add normalized horizontal walking independent of view pitch.
- [ ] Develop explicit step/slope behavior and advanced grounded locomotion.
- [ ] Add an inventory and item previews.

### Procedural generation and persistence

- [x] ✅ Sample deterministic heights and initial block types from a seed on the CPU.
- [x] ✅ Test generation order, signed coordinates, fixed vectors and versioned sampling rules.
- [x] ✅ Generate complete deterministic chunks and integrate them without changing version-1 terrain content.
- [x] ✅ Construct and render a bounded generated World with a validated safe player spawn.
- [x] ✅ Reset safely against stored terrain edits without regenerating the World.
- [x] ✅ Activate complete terrain regions on the CPU and retain edits in a bounded session cache.
- [x] ✅ Refuse unsafe eviction and test mesh updates across region borders.
- [x] ✅ Select active regions around the player while protecting collision and spawn data.
- [x] ✅ Stream generated chunks with explicit loading and unloading limits.
- [x] ✅ Spread terrain generation and mesh updates across frames while keeping collision and rendering consistent.
- [x] ✅ Evaluate bounded octave-based terrain shaping with explicit scale/amplitude controls.
- [x] ✅ Prototype seeded 3D density/noise for caves, arches and overhangs, including hybrid 2D/3D generation.
- [x] ✅ Version richer generation rules and validate seams, materials, cave connectivity and safe spawn.
- [ ] Add ore distribution.
- [x] Add versioned Plains/Highlands biome variation; further biome content remains planned.
- [x] Save and load bounded edited worlds locally.
- [ ] Version save files and test migrations with sample worlds.

### Characters and animation

- [ ] Create an original character model and skeleton.
- [ ] Support skins with raised 3D layers.
- [ ] Implement idle and walk cycles with smooth transitions.
- [ ] Add mining and building actions.
- [ ] Review weight, foot contact and movement timing.

### Lighting, performance and maintenance

- [x] ✅ Cull back-facing triangles of full opaque cubes.

- [x] Add directional material lighting, occluded skylight and local RGB emission.
- [x] Add directional sunlight.
- [ ] Add directional shadow maps.
- [ ] Explore atmosphere and water effects with adjustable quality settings.
- [x] ✅ Record FPS and average/maximum frame times in a throttled window title and console summary.
- [x] ✅ Export raw frame-interval samples and contextual run summaries for repeatable render comparisons.
- [x] ✅ Add deterministic overview/away render-only capture cases with warmup and interruption policies.
- [x] ✅ Cache tight geometry bounds for chunk meshes, including flat surfaces.
- [x] ✅ Reject chunks outside the camera frustum with conservative bounds tests.
- [x] ✅ Compare frustum on/off in one executable and export per-frame mesh decisions.
- [x] ✅ Add deterministic 8/64-mesh workloads, explicit scene identity and cache/projection validation.
- [x] ✅ Count submitted blocks, draw calls and triangles per frame, and report reserved world-data capacity.
- [x] ✅ Sample process working set and private committed memory during exploration.
- [ ] Measure process CPU usage with an explicitly labeled scope.
- [x] ✅ Add a compact, toggleable in-game statistics overlay anchored in the bottom-right corner.
- [x] ✅ Publish comparison charts and an archived benchmark index in the wiki.
- [ ] Add in-game frame-time history graphs and percentile reports.
- [x] ✅ Add optional asynchronous GPU elapsed queries with indexed results and explicit coverage.
- [ ] Add optional hardware-monitoring integration.
- [x] ✅ Measure optional host wall time around drawFrame with explicit per-frame scope and validation.
- [x] ✅ Collect repeated static-render captures and summarize per-run variation.
- [x] ✅ Export a repeatable flat generated-world walk with cadence, loading and memory data.
- [x] ✅ Measure the cost of generating and rebuilding chunks.
- [x] Add bounded background distant-horizon construction and stale-result checks.
- [ ] Extend measured worker scheduling to detailed generation, meshing and lighting.
- [x] ✅ Optimize confirmed bottlenecks and record before-and-after results.
- [ ] Compare against a documented Minecraft Java setup with optimization mods.
- [ ] Validate releases from a clean checkout.
- [ ] Maintain dependency records, release notes and compatibility tests.

## NEXT DEVELOPMENT MILESTONES

Checkpoint 3.138 completes the first fantasy hotbar and held/placed torch integration. Next lighting candidates are time-budgeted or background field updates, smooth occlusion-aware reconstruction, diffuse bounce and directional shadows. Terrain/hydrology and a larger durable edit store remain separate measured work.

Full inventory, mining duration, placement previews, arbitrary partial-block shapes, greedy merging, occlusion culling and advanced indirect lighting remain separate work. Local save/load, directional lighting, static fluid transparency, torch body ray bounds and a bounded horizon worker are implemented. Detailed-mesh and light worker scheduling remain pending.

- [x] ? Checkpoint 3.58 ? Define bounded versioned world edit snapshots.

- [x] ? Checkpoint 3.59 ? Encode portable world settings and sparse edits.

- [x] ? Checkpoint 3.60 ? Validate save input before committing decoded state.

- [x] ? Checkpoint 3.61 ? Publish complete local save files without overwriting worlds.

- [x] ? Checkpoint 3.62 ? Capture edits against deterministic generated chunks.

- [x] ? Checkpoint 3.63 ? Restore bounded worlds and cached edits transactionally.

- [x] ? Checkpoint 3.64 ? Load edited worlds and save new snapshots from the game.

- [x] ? Checkpoint 3.65 ? Add save inspection and repeatable codec measurements.

- [x] ? Checkpoint 3.66 ? Sample deterministic climate fields for original biome rules.

- [x] ? Checkpoint 3.67 ? Generate climate-driven frontier terrain with layered caves.

- [x] ? Checkpoint 3.68 ? Validate frontier rendering and archive clean world benchmarks.

- [x] Checkpoint 3.69 - Restore soil coverage and rename slate to stone.

- [x] Checkpoint 3.70 - Author native low-resolution materials and define quality tiers.

- [x] Checkpoint 3.71 - Render stone from its own authored texture.

- [x] Checkpoint 3.72 - Pack full-cube face normals without increasing vertex size.

- [x] Checkpoint 3.73 - Model a deterministic day clock and solar lighting state.

- [x] Checkpoint 3.74 - Shade voxel faces with optional sun and ambient lighting.

- [x] Checkpoint 3.75 - Render an infinite procedural sky with sun moon and stars.

- [x] Checkpoint 3.76 - Blend distant terrain into the time-dependent horizon.

- [x] Checkpoint 3.77 - Expose visual switches and advance the active day night cycle.

- [x] Checkpoint 3.78 - Capture optional visual effects with isolated host and GPU measurements.

- [x] Checkpoint 3.79 — Define bounded view distance and signed world-height contracts.

- [x] Checkpoint 3.80 — Add versioned signed-elevation terrain and underground sampling.

- [x] Checkpoint 3.81 — Preserve signed terrain saves and cache negative cave planes.

- [x] Checkpoint 3.82 — Stream the player window vertically and spawn in signed terrain.

- [x] Checkpoint 3.83 — Build textured distant terrain with bounded level-of-detail meshes.

- [x] Checkpoint 3.84 — Prioritize and bound distant terrain cache work.

- [x] Checkpoint 3.85 — Render a streamed 12-to-32-chunk horizon on the GPU.

- [x] Checkpoint 3.86 — Blend the loaded horizon with adaptive distance fog.

- [x] Checkpoint 3.87 — Preserve edited distant surfaces and expose view-distance controls.

- [x] Checkpoint 3.88 — Measure wide-world costs and budget horizon generation.

- [ ] Revisit terrain and species using the [geography and fantasy habitat catalog](Geography-and-Habitats).
- [ ] Expand visual radius beyond 32 after measuring hierarchical LOD, submission cost and memory.

- [x] Checkpoint 3.89 — Fix underground visibility of distant terrain proxies.

- [x] Checkpoint 3.90 — Rebase rapid edits into staged terrain transitions.

- [x] Checkpoint 3.91 — Retain bounded excavation edits throughout signed world depth.

- [x] Checkpoint 3.92 — Add chunk borders and an extended spatial debug view.

- [x] Checkpoint 3.93 — Organize durable regressions into semantic labeled suites.

- [x] Checkpoint 3.94 — Define seeded Plains and Highlands biome fields.

- [x] Checkpoint 3.95 — Generate versioned Plains and Highlands with protected topsoil.

- [x] Checkpoint 3.96 — Expose biome surface surveys and headless geographic fixtures.

- [x] Checkpoint 3.97 — Use measured spare time to schedule coarse horizon tiles.

- [x] Checkpoint 3.98 — Automate clean regression captures and publish biome baselines.

- [x] Checkpoint 3.99 — Preserve exact underground geometry across vertical streaming.

- [x] Checkpoint 3.100 — Measure full-height visual costs and guard sealed chunk seams.

- [x] Checkpoint 3.101 — Separate deterministic landform fields from biome and surface rules.

- [x] Checkpoint 3.102 — Reuse exact visual samples and compact voxel cell storage.

- [x] Checkpoint 3.103 — Integrate approved material atlases and compact extended material IDs.

- [x] Checkpoint 3.104 — Connect landform fields to soil-covered plains and highlands.

- [x] Checkpoint 3.105 — Render instanced volumetric grass and flowers with a flat quality mode.

- [x] Checkpoint 3.106 — Render animated water and lava with separate fluid surfaces.

- [x] Checkpoint 3.107 — Add animated waterfall foam and water impact ripples.

- [x] Checkpoint 3.108 — Validate surface materials, liquid effects and subterranean continuity.

- [x] Checkpoint 3.109 — Add moving-camera material oracles for streaming regressions.

- [x] Checkpoint 3.110 — Stitch surface LOD edges without artificial deep chunk walls.

- [x] Checkpoint 3.111 — Select exact-column ownership before submitting distant tiles.

- [x] Checkpoint 3.112 — Prefetch full-height exact geometry around the camera.

- [x] Checkpoint 3.113 — Prioritize current-altitude mesh work within a soft frame budget.

- [x] Checkpoint 3.114 — Use density-based distant geometry for underground views.

- [x] Checkpoint 3.115 — Reduce ground-cover density and make flower placement sparse.

- [x] Checkpoint 3.116 — Extend vegetation coverage with bounded volumetric and flat LODs.

- [x] Checkpoint 3.117 — Reuse prepared vertical terrain fields in distant cave sampling.

- [x] Checkpoint 3.118 — Validate streaming coverage and preserve unbiased terrain depth.

- [x] Checkpoint 3.119 — Add natural-world runtime attribution with asynchronous GPU timing.

- [x] Checkpoint 3.120 — Increase walking speed and add held Shift sprint.

- [x] Checkpoint 3.121 — Cache stable ground-cover placements across anchor changes.

- [x] Checkpoint 3.122 — Avoid neighbor generation for empty opaque targets.

- [x] Checkpoint 3.123 — Skip fluid neighborhood work for dry chunks.

- [x] Checkpoint 3.124 — Prepare native vertical columns with shared terrain fields.

- [x] Checkpoint 3.125 — Sample plant support cells without generating complete voxel chunks.

- [x] Checkpoint 3.126 — Add a bounded persistent CPU worker for horizon geometry.

- [x] Checkpoint 3.127 — Build distant geometry asynchronously with revision-safe publication.

- [x] Checkpoint 3.128 — Validate runtime capture analysis and sprint-speed streaming.

- [x] Checkpoint 3.129: Add nine-slot selection and transient item names.

- [x] Checkpoint 3.130: Author native pixel hotbar and torch assets.

- [x] Checkpoint 3.131: Render the approved fantasy hotbar.

- [x] Checkpoint 3.132: Add supported non-cube torch block states.

- [x] Checkpoint 3.133: Render solid torch bodies and the held item.

- [x] Checkpoint 3.134: Animate held and placed torch flames.

- [x] Checkpoint 3.135: Compute occluded skylight and RGB voxel emission.

- [x] Checkpoint 3.136: Apply cave occlusion and held-torch light in the terrain shader.

- [x] Checkpoint 3.137: Retain sky caches and remove unsupported torches.

- [x] Checkpoint 3.138: Validate the hotbar and torch lighting integration.

- [ ] Add diffuse indirect light transport and separately measured advanced-lighting presets.

### Completed acceptance and HUD corrections

- [x] Checkpoint 3.139 - Preserve connected local-light sampling, distant-mesh provenance and bounded sky transitions.
- [x] Checkpoint 3.140 - Integrate faithful authored torch bodies and validate mounting/projection.
- [x] Checkpoint 3.141 - Instance volumetric fire and bounded smoke with source-stable animation.
- [x] Checkpoint 3.142 - Calibrate cave readability, torch color and occluded body lighting.
- [x] Checkpoint 3.143 - Record isolated clean-engine costs, tails, provenance and the regression matrix; retain the synchronous roof-update limitation.
- [x] Checkpoint 3.144 - Size the hotbar to 40% usable width, retain one selected-slot pointer, center readable labels and document the reference review.

### Proposed next ten checkpoints

This sequence is provisional. Dependencies and measured acceptance gates determine whether a stage proceeds or needs revision. These items are not implemented in 3.144. [Evidence and architecture review](Worldgen-Reference-Study#comparison-and-engineering-review-2026-12-26) separates existing worker support, measured lighting costs and screenshot observations.

| Checkpoint | Proposed work | Acceptance gate |
| --- | --- | --- |
| 3.145 (completed) | Attribute end-to-end frame time and local-light work during walking, sprinting, torch changes, edits and view radii 12/16/24/32. | Repeat fixed routes and configurations; report p95, p99, maximum, update counts, coverage and CPU/GPU scopes with clean-source provenance. Separate steady state, startup and invalidation. |
| 3.146 | Make roof-column acquisition bounded and publish complete coverage transactionally. | Retain old valid coverage until replacement is complete; compare every published result with the synchronous reference after edits and signed-coordinate shifts; record per-frame work and worst-case completion latency. |
| 3.147 | Move eligible lighting work onto immutable snapshots with revisions and cancellation. | No OpenGL calls from workers; reject stale results after edits, teleports and repeated requests; compare final fields with the reference and measure queue/memory bounds and frame tails. |
| 3.148 | Expose requested, prepared and presented view radius during runtime changes from 12 to 32. | Exercise rapid increases/decreases; retain ready geometry, bound queues, measure time to fill and verify collision remains based on authoritative nearby data. |
| 3.149 | Harden exact/1/2/4-block LOD transitions and ownership. | Use moving-camera material/depth oracles across surface, cave and edited fixtures, signed boundaries and all supported radii; distinguish approximation from missing geometry. |
| 3.150 | Make horizon fog follow verified coverage and day/night/cave context. | Paired fog-on/off and coverage probes show valid geometry without exposed holes; record visibility and scoped GPU cost under fixed lighting and view settings. |
| 3.151 | Add seeded landform surveys for elevation, slope, soil/rock, moisture and drainage candidates. | Produce near/far overlays and deterministic fixtures across seeds; retain saved-profile behavior and explicit generator-version guards. |
| 3.152 | Prototype a new version of geological provinces, ridges, valleys, foothills and a watershed graph. | Check signed boundaries, province/relief distributions and connected outlets; preserve old generators. Describe a controlled generative model, without claiming tectonic simulation. |
| 3.153 | Derive soil/rock layering from slope, curvature, lithology and deposition context. | Publish material/depth coverage histograms and Plains/Highlands transition fixtures; reject subterranean grass and broad unintended exposure bands; test near/far agreement. |
| 3.154 | Connect rivers/basins and add sparse clustered vegetation and fantasy habitat layers after hydrology. | Validate downstream/basin connectivity and deterministic placement, distinguish standing water from dynamic flow, then capture paired visual and performance evidence against the accepted baseline. |

Advanced indirect lighting, broader inventory/gameplay and additional fauna remain separate goals. This plan targets measured bottlenecks and coherent geography without a promised speedup factor.
