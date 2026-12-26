# Learning Log

## DEVELOPMENT CONCEPTS

- The difference between source code, object files and executables.
- How to compile C and C++ source files and link the results.
- How header search paths differ from library linking.
- How to initialize GLFW, create a window and select its OpenGL context.
- How pointers and null checks participate in resource management.
- How GLAD loads OpenGL function addresses.
- How clear color, buffer clearing and buffer swapping produce a frame.
- How event processing keeps a window responsive.
- How to store vertex positions in arrays and upload them to a VBO.
- How a VAO records vertex input configuration.
- How to compile and link GLSL shaders with runtime diagnostics.
- How to draw triangles and release their GPU resources.
- How an EBO shares four vertices through six indices to assemble a square.
- How a centered square viewport preserves pixel proportions.
- Why a missing array comma can compile successfully while corrupting geometry.
- How UV attributes map an image onto indexed geometry.
- How to decode a PNG, upload RGBA pixels, bind a texture unit and set its sampler.
- How nearest filtering, repeating UVs and image row orientation affect the result.
- How CPU image memory and GPU texture resources have separate lifetimes.
- How project licensing differs from third-party licensing and public repository visibility.
- Why a cube can require 24 complete vertex entries despite having eight geometric corners.
- How depth testing and clearing the depth buffer control opaque face visibility.
- How indexed draw counts differ from byte offsets into an EBO.
- How multiple material groups share textures and reuse one texture unit.
- How to release partially loaded resources when initialization fails.
- How model, view and projection matrices separate object placement, camera reference and perspective.
- How homogeneous coordinates and division by w participate in perspective rendering.
- How camera distance, field of view and near/far clipping affect the visible scene.
- How to upload GLM matrices to shader uniforms.
- How framebuffer aspect ratio and zero-area handling preserve valid projection updates.
- How structs group related state and how camera data differs from platform input state.
- How references, const references and non-owning user pointers affect state access and lifetime.
- How yaw, pitch and vector products define camera orientation and lateral movement.
- Why keyboard movement uses elapsed time while mouse displacement does not need another time multiplier.
- Why combined movement must be normalized and zero input handled separately.
- How input transitions differ from held keys and operating-system key repeat.
- How capture, initial mouse samples and focus handling prevent unexpected camera changes.
- How a continuous event loop differs from waiting for events in an idle scene.
- Why a capped camera interval and VSync are separate from fixed-step simulation.
- How declarations, definitions, include guards and forward declarations support separate compilation.
- How the linker resolves calls between object files and why signatures must match.
- How unnamed namespaces keep implementation helpers local to a translation unit.
- Why non-owning callback pointers and non-copyable GPU state require explicit lifetime rules.
- How to keep comments focused on block purpose, ownership and constraints.
- Why native texel detail differs from file dimensions and how to review texture repetition.
- How ignored local art sources differ from runtime assets tracked in Git.
- How enum class names cell types and constexpr dimensions define a fixed std::array.
- How a 3D cell coordinate maps to a linear index and why bounds must be checked before unsigned conversion.
- How occupied cells differ from rendered meshes and shared GPU resources.
- How per-block model transforms reuse geometry while view/projection remain frame-wide.
- How independent data tests verify bounds, replacement, removal, counts and initialization without graphics.
- How CMake describes targets, Ninja executes build rules and CTest runs registered tests.
- How target usage requirements propagate includes, definitions and library dependencies.
- How static libraries reuse compiled code and how header dependencies drive incremental builds.
- How source/build directories and Debug/Release configurations keep generated outputs separate.
- Why Release data tests need assertions kept active and how CTest reports process failures.
- How a data-only build verifies independence from graphics dependencies.
- How compile_commands.json connects IntelliSense to the actual compilation commands.
- How to separate cell types, coordinate conversion, chunk storage, regions and world rules.
- How floor-style integer grouping keeps local coordinates valid for negative world addresses.
- How to check coordinate reconstruction at signed integer extremes using a wider type.
- How logical scene bounds differ from reserved capacity and occupied-cell counts.
- How a stable access interface lets the renderer survive a storage change.
- How to validate region borders and make a coordinate regression observable through CTest.
- How frame interval counts and elapsed time produce aggregate FPS and mean frame duration.
- Why maximum frame time and average FPS describe different aspects of a run.
- Why performance samples must remain separate from camera delta clamping.
- How to count actual indexed submissions and distinguish submitted from visible geometry.
- How report windows, active-session totals and pause/resume baselines differ.
- How deterministic timing tests avoid depending on machine speed.
- How an associative container maps region positions to owned storage.
- How to separate explicit allocation from read/write queries and preserve entry limits.
- Why known Air and missing region data need different query results.
- How iterator pairs, non-owning lookup pointers and entry lifetime affect access.
- How global world data and a finite displayed fixture can have different bounds and counts.
- How to test neighboring-region transitions, removal/recreation and capacity failures.
- How six face-neighbor queries identify exposed surfaces of opaque full cubes.
- How face ownership and global queries prevent internal seams across chunks and regions.
- Why missing neighbors need a provisional construction policy and later reconstruction.
- How descriptor vectors and independent invariants test geometry before GPU integration.
- How to validate whole-chunk coordinate ranges and neighbor additions before narrowing to int.
- Why CPU face counts, submitted triangles and draw calls describe different stages.
- How to retain checkpoint measurements without inventing missing context or comparative conclusions.
- How to convert exposed-face descriptors to chunk-local textured vertices and 32-bit indices.
- How outward winding, UV orientation and material ranges define complete indexed quads.
- How to separate index counts from EBO byte offsets and describe a vertex with sizeof/offsetof.
- How to upload nonempty chunk meshes once and reuse them without per-frame World queries.
- How explicit ownership and context lifetime cover partial GPU allocation and cleanup.
- Why represented blocks differ from all opaque cells and from actual screen visibility.
- Why fewer calls/triangles can increase geometry storage and leave VSync-limited FPS unchanged.
- How separately labeled Debug/Release summaries preserve useful context without proving causation.
- How to deduplicate pending chunk work and derive face-neighbor invalidation from local coordinates.
- Why region-presence transitions and tracked resets affect both old geometry and provisional boundaries.
- How no-op and rejected mutations differ from successful data changes that need notification.
- How staged GPU replacement preserves active resources and pending work on preparation failure.
- Why synchronizing derived geometry is separate from rolling back World data or committing with Git.
- How incremental caches can be checked against a complete reconstruction.
- How a conditional CMake option isolates development-only test inputs from normal builds.
- Why a running maximum and final sample count do not locate a frame-time spike or establish its cause.
- How a normalized camera ray measures reach in world units and traverses centered cells in entry order.
- How zero components, exact ties, negative coordinates, numerical limits and unknown data affect ray results.
- How an independent ray/box oracle can validate a grid traversal algorithm.
- Why inverse scene translations must be shared between drawing, picking and selection visuals.
- How GL_LINES vertex counts differ from triangle indices while both contribute draw calls.
- How exact outline geometry, polygon-offset filled depth and restored depth state handle shared borders.
- Why Hit from an initial solid cell can be retained without drawing its outline.
- How targeted visual regression checks complement passing CPU tests and historical benchmarks.
- How to separate input intent, gameplay validation, World mutation and derived GPU data.
- Why a detected press differs from a held button and why cursor capture must not edit the world.
- How checked entry-normal addition, availability, occupancy and camera-point overlap constrain placement.
- Why edits need a fresh query and the visual target must be queried again after mutation and synchronization.
- How rejected commands preserve existing data/notifications and how typed results differ from allocation exceptions.
- Why edited scenes and last-frame counters require separate benchmark workload records.
- How to test changes, investigate errors and record progress with Git.

- How a player body differs from the camera point and the visible character mesh.
- How global feet, body extents and eye offsets define an axis-aligned volume.
- Why exact contact differs from positive-volume penetration, including representable half-cell boundaries.
- Why missing data, invalid geometry and exhausted budgets cannot prove a free volume.
- How checked cell-range products bound work without integer overflow or World mutation.
- How an independent occupied-block oracle tests a spatial query, and why static occupancy does not validate a movement path.

- Separation between input intent, authoritative body position and derived camera pose.
- Swept paths versus endpoint tests, nearest-obstacle ordering and sliding through axis resolution.
- Transactional movement rollback and bounded numerical contact adjustments.
- Body-volume placement protection, exact-contact rules and safe reset validation.
- Independent sweep oracles, randomized invariant checks and controller-specific diagnostic scopes.

- Position, velocity and acceleration units; semi-implicit Euler and bounded falling speed.
- Fixed simulation ticks, fractional-time accumulation, overload limits and separation from render cadence.
- Known-solid support versus ceilings, side walls and unknown-data barriers.
- Edge-triggered jump intent, a next-tick queue and pause/reset momentum rules.
- Transactional body/state updates with complete rollback after a late tick fails.
- Independent gameplay and CPU fixtures, arena surface oracles and regional restoration.
- Back-face orientation/culling versus hidden-neighbor extraction and submitted geometry counters.

- Authoritative simulation state versus a read-only visual presentation snapshot.
- Adjacent confirmed tick history, fractional-time weights and the effect of zero/multiple ticks per frame.
- Conservative envelope validation for visual paths, stale-history rejection and safe fallback.
- Shared visual-eye rays for camera/selection/edit agreement without float-origin round trips.
- Independent physical and visual placement guards with exact-contact rules.
- Presentation delay, immediate mouse orientation and mode-segmented benchmark requirements.

- Inclusive geometry bounds versus positive-volume physical collision boxes; empty and flat mesh contracts.
- Local/global/render spaces and limits translated with the actual drawing transform.
- Cached derived data rebuilt and committed with mesh geometry.
- Command-line parsing, explicit warmup/capture/terminal states and bounded preallocated sampling.
- Raw interval export, summary reconciliation, unique outputs and explicit interruption rules.
- Build configuration versus camera case; configuration-time source context versus historical executable identity.
- Controlled rendering cadence versus gameplay workloads, GPU execution time and driver presentation policy.

- Clip-space inequalities and six inward planes extracted from projection/view rows with column-major storage.
- Conservative box-plane separation, boundary margins and invalid-data retention.
- Visibility submission decisions versus World/storage ownership, back-face culling and occlusion.
- Same-executable comparison modes, per-frame decision counters and backward-preserved CSV versions.
- Compiler default arguments versus editor diagnostics; explicit equivalent call-site configuration.
- Configuration-time Git context, optional post-commit capture refresh and unchanged historical reports.

- Versioned deterministic workload specifications and independent camera-case selection.
- Forward declarations versus complete type definitions and explicit implementation/test includes.
- Occupied cells, represented cells, resident meshes, submitted geometry and reserved capacity as different scopes.
- Bounded synthetic construction, deterministic reset and preserved invalid-input behavior.
- Expected fixture contracts versus actual cache totals, with pre-capture consistency checks.
- Matched workload comparisons, controlled defaults and the limits of aggregate render cadence.

- Asynchronous query ownership, delayed result association and bounded reusable slots.
- RAII destruction before context teardown and disabled copying of resource owners.
- Missing measurements versus measured zero, coverage and ready-only aggregates.
- GPU command-timeline elapsed scope versus application cadence and host submission time.
- Versioned exports, counter range, matched instrumentation controls and provenance-preserving charts.

- Monotonic clock instants, durations and nominal period versus measured precision.
- Optional inline values, missing measurements, real zero and mode validation.
- Host wall time, driver waits and overlapping host/GPU/cadence scopes.
- Repeated process runs, reversed order, per-run medians and observed ranges without false confidence intervals.
- Distinguishing instrumentation from optimization and moving to representative generated workloads.

## Seeded terrain sampling (checkpoint 3.31)

- Pure coordinate-based generation versus a mutable sequence of random values.
- A seed and algorithm version as separate parts of a reproducible generation contract.
- Value-noise corner interpolation, cubic weights and one defined integer rounding step.
- Fixed-width integer types, unsigned modular arithmetic, XOR and bit shifts.
- Floor-style division for negative coordinates and wider intermediate arithmetic at signed limits.
- Initial block prediction versus loaded/edited World content and known/missing data.
- Fixed regression vectors and generation-order tests across chunk boundaries.
- Separating CPU data validation from rendering, construction and performance measurements.

## Finite generated terrain and spawn (checkpoint 3.32)

- Pure sampling rules versus construction of mutable stored World data.
- Exclusive ownership with unique_ptr, references without copying, and lifetime across renderer shutdown.
- Failure cleanup of partially constructed worlds without erasing an existing instance.
- Known Air padding, region budgets and body clearance above a block-centered surface.
- Bounded deterministic spawn search, volume clearance and known-solid support as separate conditions.
- Proposed body/camera state committed together only after complete validation.
- Independent column-based mesh oracles and the difference between stored, represented and submitted blocks.
- Separate gameplay/development/benchmark modes and compatibility captures without throughput claims.

## Whole-chunk generation (checkpoint 3.33)

- Global chunk addresses versus global block coordinates and bounded local indices.
- Whole-range validation in a wider integer type before multiplication results are narrowed.
- Typed generation results, valid empty chunks and unchanged output on failure.
- Candidate initial data versus tracked mutation of a stored, edited World.
- Reversed request order and interleaved seeds as checks against accidental shared state.
- Preserving generation version when a structural refactor leaves all block values unchanged.

Planning topics: octave layering combines spatial scales; 3D density classifies volume. They can be combined and require separate versioning, playability and cost tests before implementation. See Procedural Terrain for the recorded design exploration.

## Region lifecycle (checkpoint 3.34)

- Deterministic generation recovers the original terrain. Restoring a cached region also recovers the player's edits.
- Transferring a map node preserves the region's storage without copying 32,768 cells.
- Preparing mesh updates before changing ownership makes allocation failures recoverable.
- A bounded cache can refuse deactivation. Disk persistence requires a separate storage policy.

## Moving the terrain window (checkpoint 3.35)

- Hysteresis separates the thresholds for moving forward and reversing direction.
- Staging a transition allows the current area to survive a failed spawn or a full edit cache.
- Physical feet drive region selection. The interpolated eye remains responsible for aiming.
- Eight active regions bound resident world data. Temporary copies and synchronous mesh generation still have a cost.

## Work per frame (checkpoint 3.36)

- Explicit stages let preparation pause and resume without exposing a partial world.
- A work limit controls the number of operations. Actual duration still depends on geometry, CPU speed and driver behavior.
- Cancellation must release GPU resources as well as CPU snapshots.
- Reducing the longest update can increase total work and the delay before new terrain appears.

## Measuring a walk (checkpoint 3.37)

- A fixed simulation step makes the route reproducible across presentation rates.
- Frame intervals, host call durations and transition latency describe different costs.
- A percentile requires a documented selection rule. A 1% low calculation also needs a documented averaging rule.
- Working set and private committed memory measure different aspects of process storage. Periodic samples can miss brief peaks.

## Terrain variability (checkpoint 3.38)

- Reaching a target position and advancing a fixed number of updates give different route contracts when collisions delay motion.
- Repeated captures show variation. Different terrain or presentation settings must remain separate series.
- A coincident long loading call identifies a place to investigate, but does not isolate driver waits, scheduling or computation as its cause.

## Attribution before optimization (checkpoint 3.39)

- A slow loading update can include generation, CPU geometry work, driver calls and publication.
- Nested intervals must be labeled before totals are added.
- Wall-clock time includes interruptions by the operating system. A long call does not by itself identify a slow CPU algorithm.
- Byte and work counters help establish what a measured upload actually processed.

## Mesh performance and measurement (3.40 through 3.52)

- Resolve a chunk once and keep neighbor views inside the lifetime of an immutable world.
- Compare ordered faces against independent global queries before and after bit-mask extraction.
- Bound the largest index separately from the length of the index list. Verify quantization with decoded buffers and frame readbacks.
- Measure synchronized worker batches separately from the live rendering loop.
- Keep peak intervals visible alongside typical and percentile results. A host call can include time spent waiting.

## Checkpoints 3.129–3.138

- Separate item identity, placed orientation, collision shape and ray bounds. Appended IDs preserve older saves in the new reader.
- Use elapsed time for both flame frames and transient HUD labels. Cache material previews instead of rendering item models every frame.
- Distinguish skylight/emission propagation from diffuse-bounce GI and directional shadow maps. Roof visibility prevents uniform surface brightness inside sealed caves.
- Validate removal as well as creation: restored roofs and removed light sources must restore the previous image.
- Attribute CPU time to data acquisition and invalidation. Reusing exact chunks removes repeated 3D density sampling; compare resident and unallocated controls separately.
- Use the same near/far/FOV projection for terrain and placed models to preserve depth occlusion. Keep the held-item projection independent.


## Checkpoint 3.139

- Preserve mesh provenance through GPU upload: a coarse exterior heightfield and a density cave proxy have different skylight contracts even when they share the distant-geometry draw path.
- Reconstruct voxel light through connected air corners; rejecting only solid taps does not prove diagonal isolation. An exhaustive small graph is useful evidence for a shader traversal bound.
- A spatial boundary blend alone does not prevent camera-anchor publication pops. Blend only sky in active time, keep RGB current, queue rapid anchors and cancel history on geometry changes.
- A fixed-camera regression must require positive daylight as well as image identity; identical darkness is not continuity acceptance. Record added footprint and synchronous costs explicitly.


## Checkpoint 3.140

- Import authored UV islands and material geometry unchanged. Repeating large atlas quadrants on every primitive cannot establish concept fidelity.
- Apply the same rigid yaw to positions, anchors and normals. The authored wall pitch is already present; applying the earlier procedural shear again would distort it.
- Frame held items from complete visual bounds and test actual pixels across aspects. Offscreen framebuffer checks prove projection behavior, separately from native resize events.


## Checkpoint 3.141

- Cache authored closed flame prototypes and instance their attachments. Absolute full-sheet UVs must not receive the former billboard frame remap.
- Keep wall fire upright and derive contact from real head triangles. A transparent image rectangle is not a flame attachment boundary.
- Low-alpha smoke needs a dedicated straight-alpha/depth-read path, finite lifetime and a global budget that includes the held source. Restore caller GL state explicitly.
- Analytic source phases avoid simulation churn and source-rank identity swaps; document aged initial puffs and hard selection limits honestly. Use one shared active clock in code and tests, including pause, stalls and the former hour boundary.


## Checkpoint 3.142

- Separate configurable near-field readability cues from propagated illumination; retain distant darkness and raw/daylight controls.
- Calibrate color at the torch source rather than whitening every emissive channel, which would silently change lava.
- Share the validated occlusion shader between terrain and bodies. Transform held normals into world space and preserve every touched texture target/unit.
- Validate geometric and material-specific regions, source removal and contrast, rather than treating one whole-frame mean as readability proof.


## Checkpoint 3.143

- Link one hashed measurement harness against separate clean engines; preserve compile/link commands and hashes rather than trusting an old build label.
- Separate terrain draw cost, history-shader overhead, source-effect presentation and CPU field rebuilds. New effect geometry is not equivalent-output optimization.
- Keep raw tails and idle/update distinctions. The larger roof footprint measurably increases synchronous hitch risk; document it as an unresolved engineering cost.

## Checkpoint 3.144

- Express HUD occupancy as a fraction of usable framebuffer width. Preserve the source artwork and give transient labels an independent readability floor.
- Distinguish the selected-slot pointer from an arrow baked into label art. Removing the latter does not require redesigning the frame or selection sprite.
- Render regression layouts into actual framebuffer sizes; changing the viewport on a small default framebuffer is not equivalent evidence.
- Separate static screenshot observations, user-reported settings, unavailable videos, historical mappings and actual source inspection. None alone establishes comparative gameplay performance.
- Existing asynchronous horizon work does not make local lighting asynchronous. Plan against measured synchronous acquisition and publication costs.
