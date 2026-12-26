# Controls and Editing

## CAMERA AND BLOCK CONTROLS

The camera starts with a free cursor. A left click captures it without editing. A click used only to reactivate the window may be absorbed; release and click again when necessary. After returning from another application, recapture the cursor before editing.

| Input | Action |
| --- | --- |
| Left click with free cursor | Capture the mouse without breaking a block. |
| Left click with capture already active | Request one break using the current camera ray. |
| Right click with capture active | Request one placement beside the hit face. |
| 1 / 2 / 3 | Select Grass, Dirt or Stone. Grass is the initial choice. |
| Captured mouse movement | Change yaw and pitch. |
| W / S | Walk forward / backward on XZ according to yaw; looking up/down does not produce vertical flight. |
| A / D | Move left / right relative to the camera. |
| Space | Request one jump on a fresh press while supported by known solid ground; holding does not repeat. |
| Shift | No movement action; flight descent and crouching are not implemented. |
| Escape | Release the cursor and stop player control; gravity continues while the window remains active. |
| R | Request a safe player/camera reset, including with a free cursor. On terrain, search stored columns for body clearance and solid support; refuse if no candidate is valid and preserve edited blocks. |
| F3 | Toggle the lower-right statistics panel. Works with a free cursor too. |
| F4 | Show the panel and switch between normal and large text. The scale is limited by the framebuffer size. |
| F9 | Print selection and framebuffer details, global player feet, applied displacement, blocked X/Y/Z flags, last obstacle, controller lookup count, grounded, vertical velocity, support, ticks and discarded physics time; also visual feet, alpha, view mode, view-validation lookups and terrain region ranges, occupancy and shift status. |
| F10 | Toggle positional visual interpolation once per fresh press; available with a free cursor. |
| Window close button | Exit normally. |

Each detected press requests at most one edit; holding a button does not repeat. Both buttons down in the same sample suppress editing, and releasing one does not create a new press of the other. A new R reset press suppresses movement and editing in that frame. Focus loss, minimization and a zero-area framebuffer clear the intent; activation/resume absorbs both current button states. Input polling may miss a complete press/release between samples. The material label in the title follows the existing diagnostic refresh interval.

## RAY-BASED BLOCK EDITING

Input produces normalized horizontal requestedVelocity in world units/second, raw active frameSeconds, jumpRequested, resetRequested, EditAction, material selection and the F10 interpolation setting. It never writes World or camera position. Forward/right depend on yaw; pitch only affects viewing. PlayerPhysics multiplies velocity by its fixed tick exactly once. main resolves physics, samples PlayerView and synchronizes the camera before mouse editing, mesh synchronization and fresh visual-eye selection. Frames without an edit do not cast an additional editing ray.

Runtime applyPlayerViewEdit requires World&, the physical PlayerBody, PlayerPhysicsState, interpolation mode, action, direction, material, reach and ray budget. It derives a validated PlayerView and casts a fresh ray from its global visual eye, matching the frame camera. Invalid body geometry returns InvalidPlayerBody; an unavailable visual sample returns InvalidPlayerView. The physical-eye applyPlayerBlockEdit and point-guarded applyBlockEdit remain separate tools/test APIs.

Break replaces the exterior hit cell with Air. Place computes hit.block + hit.normal with checked integer arithmetic and accepts only six unit face normals. The destination must be in range, in a present region, known Air and free of positive-volume overlap with both physical and displayed body AABBs. Exact face/edge/corner contact is allowed; physical overlap returns PlayerOverlap even when the eye is outside the candidate cube; overlap only with the displayed body returns ViewOverlap. Grass and Dirt are supported. The candidate is queried independently, including tied diagonal entries. Initial-solid hits are rejected for both actions.

No target, unknown data, occupancy, physical/visual overlap, invalid body/view/input/domain and query limits produce explicit results and leave blocks and pending notifications unchanged. All writes use setBlock, so the existing owner/face-neighbor notifications and staged GPU reconstruction apply across chunk/region borders. The editor neither creates regions implicitly nor clears the renderer's pending work.

If allocation fails while World marks chunks before writing, the block is not written but conservative pending keys may remain. AllocationFailed causes controlled shutdown through the existing cleanup path. GPU synchronization failure also ends the application; it does not roll World back. Edit messages are diagnostics, not an undo log.

The console reports applied edits and rejection reasons; the title appends place Grass/Dirt at its normal refresh cadence. There is no inventory, mining duration, hold-repeat editing, save/load or undo yet. Gravity and grounded jumping are active. Closing and reopening reconstructs the selected scene; procedural edits are not persisted.

## USEFUL SETTINGS

These settings are edited in source and take effect after rebuilding the corresponding configuration with CMake. Values below describe the current defaults, not runtime controls.

| Setting | Location | Default | Useful change and effect |
| --- | --- | --- | --- |
| PlayerWalkSpeed | src/player/PlayerPhysics.hpp | 3.0 world units/second | Controls normalized horizontal walking speed; use a positive value and repeat the movement tests after changes. |
| mouseSensitivity | src/app/Input.hpp, InputState | 0.10f degrees/cursor unit | 0.05f halves mouse-look sensitivity. |
| verticalFovDegrees | src/render/Renderer.hpp, RendererState | 45.0f degrees | 60.0f gives a wider vertical field of view. Keep it strictly between 0 and 180 degrees. |
| nearPlane / farPlane | src/render/Renderer.hpp, RendererState | 0.1f / 100.0f world units | Increase farPlane to see farther. Keep 0 < nearPlane < farPlane; very small near values reduce depth precision. |
| Reset orientation / fixture eye | src/app/Camera.cpp, resetCameraPose | (6.0f, 5.0f, 8.0f) | Supplies orientation and the legacy fixture eye. Normal terrain replaces position with its validated spawn eye; this camera default does not select the terrain spawn. |
| Window dimensions | main.cpp, glfwCreateWindow arguments | 960 × 540 | Try 1280 × 720. These are initial window dimensions; framebuffer size is queried every frame. |
| VSync request | main.cpp, glfwSwapInterval argument | 1 | 0 disables requested synchronization for a timing experiment; the driver may override it. Record this setting with measurements. Movement remains time-based. |
| Diagnostic report interval | src/diagnostics/Performance.hpp, PerformanceReportIntervalSeconds | 0.5 seconds | Try 1.0 for a less frequent title update. Use a positive finite value. Every active frame interval is still sampled; this is not a frame-rate limiter. |
| Background color | src/render/Renderer.cpp, glClearColor arguments | (0.10f, 0.20f, 0.35f, 1.0f) | Edit RGB components between 0 and 1 to change the background. Keep alpha 1 for an opaque clear color. |
| BlockSelectionReach | src/player/Raycast.hpp | 6.0 world units | Change selection and edit reach; keep it finite and nonnegative. Distance is measured to the entry surface, not the block center. |
| placementType | src/app/Input.hpp, InputState | BlockType::Grass | Choose the initial placement material; runtime keys 1/2 select Grass/Dirt. It does not create inventory or add new material support. |
| crosshairHalfSizePixels | src/render/Renderer.hpp, RendererState | 6.0f framebuffer pixels | Change each half-segment of the centered crosshair. |
| outlineDepthFactor / outlineDepthUnits | src/render/Renderer.hpp, RendererState | 1.0f / 1.0f | Polygon-offset parameters used on filled depth before unit-cube lines. Retest shared edges and real occlusion after changes. |
| Face texture paths | src/render/Renderer.cpp, texturePaths | grass_side.png, grass_top.png, dirt.png | Assign other 64 × 64 PNGs to sides, top and bottom in that order. |
| Test-scene dimensions | src/world/World.hpp, TestSceneWidth / TestSceneHeight / TestSceneDepth | 5 / 3 / 5 cells | Dimensions of the original CPU fixture, not the gameplay arena or global World bounds. The renderer builds meshes across present regions. Each dimension is at least 3. Rebuild and review fixture/capacity expectations after changes. |
| Original test-scene origin | src/world/World.hpp, TestSceneOrigin | (-2, 8, -2) global block coordinates | Controls the original CPU fixture and SceneSpace translation; the gameplay arena has separate geometry. Changes require coordinated rendering, ray and fixture tests. |
| Present-region limit | src/world/World.hpp, WorldRegionLimit | 8 regions | Bounds explicit creation. The default fixture needs four regions; the full-chunk surface halo test uses seven. Keep the default eight for this suite. Reaching the limit rejects a new key while existing keys remain available. |
| Chunk dimensions | src/world/Chunk.hpp, ChunkSize | 16 blocks per edge | Capacity is ChunkSize cubed. Changing it changes region coverage and the fixture's required entry count; repeat border/capacity tests. The current local-container/test protections cap this at 16. |
| Region dimensions | src/world/Region.hpp, RegionWidth / RegionHeight / RegionDepth | 2 / 2 / 2 chunks | Positive dimensions, currently at most 8 chunks in total. Changing them changes global-to-local grouping; rebuild and repeat boundary tests. |

VOXEL_ENABLE_MESH_EDIT_DEMO is a CMake build option, OFF for normal builds and ON for build/mesh-demo. It controls development test keys, not a runtime gameplay setting. Restore temporary experiments before committing. Input flags, GPU handles, pending change keys and mesh-layout constants are implementation state rather than appearance or control settings.

## Player-body and movement settings

These parameters belong to the tested [Player and Collision](https://github.com/Vallemoss/voxel-lab/wiki/Player-and-Collision) API. They now control runtime body bounds, collision and placement protection. Space requests a grounded jump; Shift has no movement action. Body dimensions remain independent of a future character mesh.

| Parameter | Location | Default | Contract |
| --- | --- | --- | --- |
| width | src/player/PlayerBody.hpp | 0.6 | Equal X/Z extent; positive and representable at the position. |
| height | src/player/PlayerBody.hpp | 1.8 | Positive extent above feet. |
| eyeHeight | src/player/PlayerBody.hpp | 1.62 | Strictly greater than zero and less than height. |
| feet | PlayerBody instance | (0,0,0) | Global bottom-center, not render-space eye position; default is not a runtime spawn. |
| CollisionDefaultCellLimit | src/player/Collision.hpp | 256 | Default maximum candidate count for a query. |
| CollisionHardCellLimit | src/player/Collision.hpp | 4096 | Maximum accepted budget parameter, not World capacity. |
| PlayerAxisStep | src/player/PlayerMovement.hpp | 0.25 world units | Maximum component displacement per subdivision; exact one-axis sweeps still validate the entire segment. |
| PlayerMaxMoveSteps | src/player/PlayerMovement.hpp | 64 | Bounds subdivisions; with the current step, requests longer than 16 units in Euclidean length are rejected. |
| PlayerContactAdjustments | src/player/PlayerMovement.hpp | 8 | Bounds representable-coordinate contact checks/retractions; numerical safeguard, not a general penetration tolerance. |

Movement resolves X, then Y, then Z within each subdivision. Blocked axes stop at contact while other components may slide. Unknown space blocks movement. Invalid input, query failures or precision failures preserve the original body. F9 blocked flags accumulate constrained axes across this frame's physics ticks; they are not the grounded state. The last obstacle remains a query witness. Cell queries include initial validation, support/snap and movement for this frame, excluding editing, selection and meshing.

## Physics settings and input transitions

| Setting | Location | Default | Meaning |
| --- | --- | --- | --- |
| PlayerGravity | src/player/PlayerPhysics.hpp | 20 units/s² | Downward acceleration. |
| PlayerJumpSpeed | src/player/PlayerPhysics.hpp | 7 units/s | Initial upward velocity of an accepted jump. |
| PlayerFallSpeedLimit | src/player/PlayerPhysics.hpp | 30 units/s | Maximum downward speed. |
| PlayerGroundProbe | src/player/PlayerPhysics.hpp | 0.001 unit | Maximum validated downward ground snap; does not ignore penetration. |
| PlayerPhysicsTick | src/player/PlayerPhysics.hpp | 1/120 second | Fixed simulation tick; independent of rendering frequency. |
| PlayerPhysicsMaxTicks / PlayerPhysicsMaxFrame | src/player/PlayerPhysics.hpp | 12 / 0.1 second | Bounded work/accepted elapsed time per frame; excess time is discarded. |
| PlayerSceneHalfSize / PlayerSceneFloorY | src/player/PlayerTestScene.hpp | 16 / 8 | Development-arena extent and floor center height; geometry/count tests must accompany scene edits. |

A Space press can wait for the next physics tick when the current render frame executes none. At that first tick it is consumed: known solid support permits the jump; air/unknown support rejects it. There is no landing buffer, coyote time or repeated jump while held. Capture/reset/resume guards absorb input transitions.

Focus loss, minimization and zero framebuffer area pause physics. pausePlayerPhysics drops partial time and pending jump input but preserves vertical velocity; resume supplies zero elapsed time. A free cursor in an active window does not pause gravity. A successful R reset clears velocity, accumulated time, pending jump and visual history. A refused reset preserves body/camera pose and vertical velocity while clearing partial time/pending jump for that reset frame. World edits are preserved in both cases.

## Interpolation and view diagnostics

Interpolation is enabled by default for each new process. F10 toggles once per fresh press, retains its choice across ordinary resets, and is absorbed when held during focus resume. It changes presentation without changing physical walking/jump constants. F9 distinguishes authoritative Player feet from displayed View feet; alpha is the applied current-tick weight and mode explains interpolation or fallback. The title reports interp on/off at its normal refresh interval.

Pause, reset and mode changes discard old visual paths. An invalidated history displays the current pose immediately; it does not animate a teleport. Mouse yaw/pitch remain immediate in both modes. Physical and visual eyes can differ while moving, so gameplay reach is explicitly measured from the visual eye used by the camera and selection. The frame keeps that origin after editing while refreshing the target against new World data.

View queries counts only the display sample's current-body, envelope and rounded-result checks. The editing entry point performs another validation sample on a click, outside that counter. These values are distinct from physics queries, ray traversal and total CPU time. The default 256-cell limit applies per collision query, not to the sum for an entire frame. Disabled mode still validates the current view and captures physics history; it is not a complete code rollback to checkpoint 3.24.

## Mesh-bound diagnostics and capture mode

F9 also prints each resident mesh's chunk key and local/render bounds. Changes that rebuild meshes update these diagnostics with the committed geometry; ordinary movement does not rebuild or enlarge the boxes.

Command-line --benchmark overview|away enters a separate static render path. It processes lifecycle events but excludes player movement, gravity, gameplay editing and selection rays, retaining only the crosshair. Development-demo keys do not alter the captured arena. During active warmup/capture, focus loss, framebuffer changes or early close abort rather than pausing/resuming a mixed run. Normal invocation without arguments retains all player/editing controls, including F9 and F10.

## Frustum modes and mesh decisions

F9 also prints considered, submitted and culled mesh counts for the current drawn frame, along with frustum on/off. The title/session summary includes meshes submitted/considered and culled. These count resident nonempty mesh records, not all reserved chunks or stored blocks.

Use --no-frustum at launch for a disabled comparison, including --benchmark overview|away with or without --no-vsync. There is no new runtime toggle key. Duplicate --no-frustum is invalid; --no-vsync still requires a benchmark. Camera movement, F10 interpolation, physics, editing and demo notifications retain their existing controls and authority. Frustum mode is recorded separately from camera case, build configuration and requested swap interval.

## Benchmark workload choice

--benchmark-scene arena|islands8|islands64 selects the World fixture and is valid only together with --benchmark overview|away. It does not add a gameplay key or change F9/F10, movement, editing or demo controls. --no-frustum, --no-vsync, camera case, workload and build configuration remain independent recorded choices. Outside capture mode, normal builds use generated terrain and the development demo retains the original player arena.

## Host timing option

--host-timing is valid only with --benchmark and adds no gameplay key or overlay. It can be combined with --gpu-timing, with the combined scope recorded explicitly. Normal controls and the development editing demo are unchanged. The repeated 3.30 series keeps GPU timing off and uses the same executable for host-on/off controls.

## Terrain settings and reset (checkpoint 3.32)

Initial terrain settings are const TerrainSettings terrainSettings{} in main.cpp: seed 1337 and height limits 8..20. Edit/rebuild to change them; no runtime seed option exists. Generation-grid spacing, region dimensions and scene extent are coordinated contracts, not casual settings to enlarge independently.

Normal startup and R use trySpawnTerrainPlayer on the actual stored World. The search begins at (0,0), expands through bounded square rings and requires a clear full body plus known-solid support. It can choose another column if the center is unsuitable. R resets orientation and confirms body/camera together, clears physics/history on success and retains block edits. A remote reset can load the origin area again. The demo retains its legacy collision-checked pose; F8 separately reconstructs the demo arena.

## Terrain exploration (checkpoint 3.35)

Walk normally to load terrain. F9 prints the current region ranges, active count, cache occupancy and status. The title shows `edited region cache full` when continuing in that direction would lose an edit. R can also be refused if the origin window cannot be loaded safely. Moving back toward previously visited regions can restore cached entries. Edits last only for this session.

## Streaming diagnostics (checkpoint 3.36)

Press F9 during a crossing. `preparing terrain` indicates region work. `preparing meshes` indicates that the candidate is ready for mesh work. The staged key count includes missing chunks, while the staged chunk count includes only rebuilt chunks. Both counters reset when the batch is committed or canceled.

`TerrainMeshBudget` and `TerrainKeyBudget` in `src/app/TerrainLoading.hpp` default to 2 and 16. Both must be positive. Raising them can finish a transition sooner at the cost of longer individual updates.

## Automated exploration executable

`exploration_benchmark.exe` controls its own walk and camera. Close its window to interrupt the run. Gameplay keyboard and mouse controls apply to `voxel.exe`.

## Optional visuals

| Key | Action |
|---|---|
| F5 | Toggle optional effects as a group |
| F6 | Pause/resume the 20-minute day cycle |
| F7 | Toggle directional lighting |
| F8 | Toggle horizon fog |
| F11 | Toggle procedural sky |

All quality tiers are defined in assets/textures/quality.json. Environment textures are available in Low, Medium and High; character asset tiers remain planned. World files preserve generator profile IDs, so existing profile-5 worlds retain their original generation; new --world frontier worlds use profile 6. Stone keeps numeric block ID 3. Day time and visual preferences are currently session-local.

## View distance

F12 increases the visual radius by four chunks and Shift-F12 decreases it. The value wraps inside 12..32. --view-distance accepts any integer in that interval. F3 now shows requested view, complete loaded rings, submitted distant tiles and pending tile jobs. Distant meshes consult stored edited top surfaces while near/cached data exist. Coarse sampling can omit small changes visually. The heightfield cannot represent distant tunnels or overhangs fully. The detailed region cache still has its documented finite edit limit.

## Spatial debugging

F3+G toggles cyan chunk and gold region boundaries for the detailed window. F3+H switches the lower-right panel to chunk, local, region and facing information. F3+C copies camera spatial diagnostics to the clipboard only when explicitly pressed. F9 prints player-space coordinates, selection/loading counters and generated biome/feature information. Generated terrain diagnostics do not claim to reflect player edits. F3 released on its own toggles the panel; a modifier chord does not also toggle it.

## Material and processing prototype

Keys 4–8 select Cobblestone, Oak Planks, Oak Log, Sand and Gravel. Breaking Stone collects Cobblestone into the session-local prototype inventory. Breaking a placed Oak Log collects that log; P consumes one collected log and produces four Oak Planks. Creative placement remains unlimited. Inventory is not yet included in world saves. Original block IDs 0–3 remain unchanged; appended IDs are validated when loading edits.

## Surface vegetation

F2 cycles volumetric, off and flat vegetation. Short grass, two-block tall grass and three flowers use the approved alpha-cutout artwork. Volumetric prototypes extrude native Low pixel runs into crossed block reliefs; flat mode uses crossed cards. The same geometry supports all texture tiers. Five instanced draws bound submission cost; instances refresh on four-block movement, vertical relocation, mesh commits and edits. Placement requires stored Grass and two available Air cells. Plants are decorative and are not inventory or collision objects yet. The local 24-block radius is independent of terrain view distance.

New sessions default to natural terrain. Explicit profiles: --world natural, --world plains-v2 and --world highlands-v2. Existing saved generator IDs remain unchanged. Use --texture-quality low, medium or high independently of F2 vegetation presentation.

## Texture option compatibility

The canonical texture option is --texture-quality low|medium|high. The earlier --textures spelling remains a supported alias. Both reject missing, unknown or repeated quality values, including a mixture of the two spellings. Fixed benchmark captures continue to use their prescribed Low textures. The launch help lists all supported world profiles, including natural, plains-v2 and highlands-v2.

F9 also prints native visual-column coverage, pending native slices and distant mode/queue. These are separate from physical-region loading.

## Exploration movement, 3.120

Walking speed is 6 blocks/s; holding either Shift while moving raises horizontal speed to 10 blocks/s. Diagonal input shares the same speed budget. Shift+F12 remains a view-distance chord and suppresses sprint for that frame. Fixed-tick gravity, jump height and swept collision remain unchanged. Sprint does not persist after releasing Shift or losing cursor capture.

## Hotbar and torches

Keys 1–9 or the mouse wheel select the nine-slot creative palette while captured. Slot 9 shows the held torch and enables its animated flame and local light. The item name fades after selection; the selected border remains. Right click places a floor or wall torch against full opaque support. Left click breaks it; removing support also removes mounted torches. No stack quantities or full inventory UI are included.
