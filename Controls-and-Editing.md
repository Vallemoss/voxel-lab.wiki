# Controls and Editing

## CAMERA AND BLOCK CONTROLS

The camera starts with a free cursor. A left click captures it without editing. A click used only to reactivate the window may be absorbed; release and click again when necessary. After returning from another application, recapture the cursor before editing.

| Input | Action |
| --- | --- |
| Left click with free cursor | Capture the mouse without breaking a block. |
| Left click with capture already active | Request one break using the current camera ray. |
| Right click with capture active | Request one placement beside the hit face. |
| 1 / 2 | Select Grass / Dirt for placement; Grass is the initial choice. |
| Captured mouse movement | Change yaw and pitch. |
| W / S | Move forward / backward along the viewing direction, including its vertical component. |
| A / D | Move left / right relative to the camera. |
| Space / Shift | Move up / down along the world's Y axis. Either Shift key works; holding both counts as one downward input. |
| Escape | Release the cursor and stop movement/edit control. |
| R | Restore the initial camera pose, including with a free cursor; it does not reset edited blocks. |
| F9 | Print the current selection, entry face, distance, visited-cell count and actual framebuffer dimensions. |
| Window close button | Exit normally. |

Each detected press requests at most one edit; holding a button does not repeat. Both buttons down in the same sample suppress editing, and releasing one does not create a new press of the other. A new R reset press suppresses editing in that frame. Focus loss, minimization and a zero-area framebuffer clear the intent; activation/resume absorbs both current button states. Input polling may miss a complete press/release between samples. The material label in the title follows the existing diagnostic refresh interval.

## RAY-BASED BLOCK EDITING

Input produces EditAction::None, Break or Place and retains the selected placement material; it does not mutate World. Each active update clears the previous intent before reading button transitions. main applies the requested edit after camera input and the optional development demo, before synchronizeMeshes, then casts the visual ray again before drawing. Frames without an edit do not perform the additional editing ray.

applyBlockEdit receives World&, the action, global ray origin/direction, material, reach and traversal budget. It returns EditResult with a typed status, the fresh ray result and position/before/after fields for confirmed Applied changes. It never trusts a prior-frame hit. renderToWorldPoint converts the camera origin; the direction is unchanged by the scene translation.

Break replaces the exterior hit cell with Air. Place computes hit.block + hit.normal using a checked wider integer addition, accepting only one of six unit face normals. The candidate must be in the int domain, belong to a present region, contain known Air and not contain or touch the camera point within its closed unit box. Grass and Dirt are the supported placement materials. A candidate is queried independently because a tied diagonal entry can identify a face neighbor the traversal did not visit. Initial-solid hits are rejected for both actions.

No target, unknown data, occupancy, camera overlap, invalid input/domain and query limits produce explicit results and leave blocks and pending notifications unchanged. All writes use setBlock, so the existing owner/face-neighbor notifications and staged GPU reconstruction apply across chunk/region borders. The editor neither creates regions implicitly nor clears the renderer's pending work.

If allocation fails while World marks chunks before writing, the block is not written but conservative pending keys may remain. AllocationFailed causes controlled shutdown through the existing cleanup path. GPU synchronization failure also ends the application; it does not roll World back. Edit messages are diagnostics, not an undo log.

The console reports applied edits and rejection reasons; the title appends place Grass/Dirt at its normal refresh cadence. There is no inventory, mining duration, hold-repeat, full player collision, save/load or undo yet. Closing and reopening reinitializes the fixture.

## USEFUL SETTINGS

These settings are edited in source and take effect after rebuilding the corresponding configuration with CMake. Values below describe the current defaults, not runtime controls.

| Setting | Location | Default | Useful change and effect |
| --- | --- | --- | --- |
| moveSpeed | src/Camera.hpp, CameraState | 3.0f world units/second | 6.0f doubles flight speed. Use a positive value. |
| mouseSensitivity | src/Input.hpp, InputState | 0.10f degrees/cursor unit | 0.05f halves mouse-look sensitivity. |
| verticalFovDegrees | src/Renderer.hpp, RendererState | 45.0f degrees | 60.0f gives a wider vertical field of view. Keep it strictly between 0 and 180 degrees. |
| nearPlane / farPlane | src/Renderer.hpp, RendererState | 0.1f / 100.0f world units | Increase farPlane to see farther. Keep 0 < nearPlane < farPlane; very small near values reduce depth precision. |
| Startup/reset position | src/Camera.cpp, resetCameraPose | (6.0f, 5.0f, 8.0f) | Startup and R call this function. Keep CameraState::position in Camera.hpp aligned when editing; reset aims at the origin, so choose a nonzero position. |
| Window dimensions | main.cpp, glfwCreateWindow arguments | 960 × 540 | Try 1280 × 720. These are initial window dimensions; framebuffer size is queried every frame. |
| VSync request | main.cpp, glfwSwapInterval argument | 1 | 0 disables requested synchronization for a timing experiment; the driver may override it. Record this setting with measurements. Movement remains time-based. |
| Diagnostic report interval | src/Performance.hpp, PerformanceReportIntervalSeconds | 0.5 seconds | Try 1.0 for a less frequent title update. Use a positive finite value. Every active frame interval is still sampled; this is not a frame-rate limiter. |
| Background color | src/Renderer.cpp, glClearColor arguments | (0.10f, 0.20f, 0.35f, 1.0f) | Edit RGB components between 0 and 1 to change the background. Keep alpha 1 for an opaque clear color. |
| BlockSelectionReach | src/Raycast.hpp | 6.0 world units | Change selection and edit reach; keep it finite and nonnegative. Distance is measured to the entry surface, not the block center. |
| placementType | src/Input.hpp, InputState | BlockType::Grass | Choose the initial placement material; runtime keys 1/2 select Grass/Dirt. It does not create inventory or add new material support. |
| crosshairHalfSizePixels | src/Renderer.hpp, RendererState | 6.0f framebuffer pixels | Change each half-segment of the centered crosshair. |
| outlineDepthFactor / outlineDepthUnits | src/Renderer.hpp, RendererState | 1.0f / 1.0f | Polygon-offset parameters used on filled depth before unit-cube lines. Retest shared edges and real occlusion after changes. |
| Face texture paths | src/Renderer.cpp, texturePaths | grass_side.png, grass_top.png, dirt.png | Assign other 64 × 64 PNGs to sides, top and bottom in that order. |
| Test-scene dimensions | src/World.hpp, TestSceneWidth / TestSceneHeight / TestSceneDepth | 5 / 3 / 5 cells | Dimensions of the initialized fixture, not global World bounds. The renderer builds meshes across present regions. Each dimension is at least 3. Rebuild and review fixture/capacity expectations after changes. |
| Test-scene origin | src/World.hpp, TestSceneOrigin | (-2, 8, -2) global block coordinates | Leaves known Air below the base while SceneSpace preserves rendering and picking alignment. Changes can affect region coverage, provisional faces and fixture tests. |
| Present-region limit | src/World.hpp, WorldRegionLimit | 8 regions | Bounds explicit creation. The default fixture needs four regions; the full-chunk surface halo test uses seven. Keep the default eight for this suite. Reaching the limit rejects a new key while existing keys remain available. |
| Chunk dimensions | src/Chunk.hpp, ChunkSize | 16 blocks per edge | Capacity is ChunkSize cubed. Changing it changes region coverage and the fixture's required entry count; repeat border/capacity tests. The current local-container/test protections cap this at 16. |
| Region dimensions | src/Region.hpp, RegionWidth / RegionHeight / RegionDepth | 2 / 2 / 2 chunks | Positive dimensions, currently at most 8 chunks in total. Changing them changes global-to-local grouping; rebuild and repeat boundary tests. |

VOXEL_ENABLE_MESH_EDIT_DEMO is a CMake build option, OFF for normal builds and ON for build/mesh-demo. It controls development test keys, not a runtime gameplay setting. Restore temporary experiments before committing. Input flags, GPU handles, pending change keys and mesh-layout constants are implementation state rather than appearance or control settings.

## CPU player-body settings

These parameters belong to the tested [Player and Collision](https://github.com/Vallemoss/voxel-lab/wiki/Player-and-Collision) API. They do not yet change the free-flight camera or the runtime placement guard.

| Parameter | Location | Default | Contract |
| --- | --- | --- | --- |
| width | src/PlayerBody.hpp | 0.6 | Equal X/Z extent; positive and representable at the position. |
| height | src/PlayerBody.hpp | 1.8 | Positive extent above feet. |
| eyeHeight | src/PlayerBody.hpp | 1.62 | Strictly greater than zero and less than height. |
| feet | PlayerBody instance | (0,0,0) | Global bottom-center, not render-space eye position; default is not a runtime spawn. |
| CollisionDefaultCellLimit | src/Collision.hpp | 256 | Default maximum candidate count for a query. |
| CollisionHardCellLimit | src/Collision.hpp | 4096 | Maximum accepted budget parameter, not World capacity. |
