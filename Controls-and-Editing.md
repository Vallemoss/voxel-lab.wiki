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
| R | Request the initial player/camera pose, including with a free cursor. Refuse if the full destination body is not known free; preserve edited blocks. |
| F9 | Print selection and framebuffer details, global player feet, applied displacement, blocked X/Y/Z flags, last obstacle and controller lookup count. |
| Window close button | Exit normally. |

Each detected press requests at most one edit; holding a button does not repeat. Both buttons down in the same sample suppress editing, and releasing one does not create a new press of the other. A new R reset press suppresses movement and editing in that frame. Focus loss, minimization and a zero-area framebuffer clear the intent; activation/resume absorbs both current button states. Input polling may miss a complete press/release between samples. The material label in the title follows the existing diagnostic refresh interval.

## RAY-BASED BLOCK EDITING

Input produces requestedMove, resetRequested, EditAction and the selected material; it does not write World or the camera position. Movement combines camera-relative forward/right and world up, normalizes simultaneous input and scales it by speed and clamped active-frame time. main resolves the player body and synchronizes the camera before applying a mouse edit, then synchronizes meshes and refreshes visual selection. Frames without an edit do not cast an additional editing ray.

Runtime applyPlayerBlockEdit requires World&, a valid PlayerBody, action, direction, material, reach and budget. It derives the global ray origin from playerEyePosition and performs a fresh query. EditResult reports a typed status, the ray and confirmed change fields. Invalid body geometry returns InvalidPlayerBody without falling back to camera-point protection. The generic applyBlockEdit API remains point-guarded for tools and the original editing_data tests.

Break replaces the exterior hit cell with Air. Place computes hit.block + hit.normal with checked integer arithmetic and accepts only six unit face normals. The destination must be in range, in a present region, known Air and free of positive-volume overlap with the complete body AABB. Exact face/edge/corner contact is allowed; overlap returns PlayerOverlap even when the eye is outside the candidate cube. Grass and Dirt are supported. The candidate is queried independently, including tied diagonal entries. Initial-solid hits are rejected for both actions.

No target, unknown data, occupancy, body overlap, invalid body/input/domain and query limits produce explicit results and leave blocks and pending notifications unchanged. All writes use setBlock, so the existing owner/face-neighbor notifications and staged GPU reconstruction apply across chunk/region borders. The editor neither creates regions implicitly nor clears the renderer's pending work.

If allocation fails while World marks chunks before writing, the block is not written but conservative pending keys may remain. AllocationFailed causes controlled shutdown through the existing cleanup path. GPU synchronization failure also ends the application; it does not roll World back. Edit messages are diagnostics, not an undo log.

The console reports applied edits and rejection reasons; the title appends place Grass/Dirt at its normal refresh cadence. There is no inventory, mining duration, hold-repeat, gravity, jumping, save/load or undo yet. Closing and reopening reinitializes the fixture.

## USEFUL SETTINGS

These settings are edited in source and take effect after rebuilding the corresponding configuration with CMake. Values below describe the current defaults, not runtime controls.

| Setting | Location | Default | Useful change and effect |
| --- | --- | --- | --- |
| moveSpeed | src/Camera.hpp, CameraState | 3.0f world units/second | 6.0f doubles flight speed. Use a positive value. |
| mouseSensitivity | src/Input.hpp, InputState | 0.10f degrees/cursor unit | 0.05f halves mouse-look sensitivity. |
| verticalFovDegrees | src/Renderer.hpp, RendererState | 45.0f degrees | 60.0f gives a wider vertical field of view. Keep it strictly between 0 and 180 degrees. |
| nearPlane / farPlane | src/Renderer.hpp, RendererState | 0.1f / 100.0f world units | Increase farPlane to see farther. Keep 0 < nearPlane < farPlane; very small near values reduce depth precision. |
| Startup/reset position | src/Camera.cpp, resetCameraPose | (6.0f, 5.0f, 8.0f) | Defines the proposed render-space eye and orientation. main validates the complete body before accepting startup/reset. Keep the CameraState default aligned and choose a nonzero position; reset aims at the origin. |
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

## Player-body and movement settings

These parameters belong to the tested [Player and Collision](https://github.com/Vallemoss/voxel-lab/wiki/Player-and-Collision) API. They now control runtime body bounds, collision and placement protection. Space/Shift remains vertical flight, not jumping/crouching.

| Parameter | Location | Default | Contract |
| --- | --- | --- | --- |
| width | src/PlayerBody.hpp | 0.6 | Equal X/Z extent; positive and representable at the position. |
| height | src/PlayerBody.hpp | 1.8 | Positive extent above feet. |
| eyeHeight | src/PlayerBody.hpp | 1.62 | Strictly greater than zero and less than height. |
| feet | PlayerBody instance | (0,0,0) | Global bottom-center, not render-space eye position; default is not a runtime spawn. |
| CollisionDefaultCellLimit | src/Collision.hpp | 256 | Default maximum candidate count for a query. |
| CollisionHardCellLimit | src/Collision.hpp | 4096 | Maximum accepted budget parameter, not World capacity. |
| PlayerAxisStep | src/PlayerMovement.hpp | 0.25 world units | Maximum component displacement per subdivision; exact one-axis sweeps still validate the entire segment. |
| PlayerMaxMoveSteps | src/PlayerMovement.hpp | 64 | Bounds subdivisions; with the current step, requests longer than 16 units in Euclidean length are rejected. |
| PlayerContactAdjustments | src/PlayerMovement.hpp | 8 | Bounds representable-coordinate contact checks/retractions; numerical safeguard, not a general penetration tolerance. |

Movement resolves X, then Y, then Z within each subdivision. Blocked axes stop at contact while other components may slide. Unknown space blocks movement. Invalid input, query failures or precision failures preserve the original body. F9 blocked flags describe this move's constrained axes, not a persistent grounded state; the last obstacle is a query witness. Its cell count covers movement-controller World lookups, excluding editing, selection and meshing.
