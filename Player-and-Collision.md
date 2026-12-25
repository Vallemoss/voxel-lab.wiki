# Player and Collision

Checkpoint 3.35 drives horizontal terrain loading from the confirmed player body. Physics, interpolation and placement guards retain their existing rules. A shift validates body clearance before publishing the new area. Missing data blocks movement without granting ground support.

Source baseline: [checkpoint 3.32, 636b936](https://github.com/Vallemoss/voxel-lab/tree/636b936c060406411590ae74af3fb41f8de4c071). Main CPU modules: [PlayerMovement.cpp](https://github.com/Vallemoss/voxel-lab/blob/636b936c060406411590ae74af3fb41f8de4c071/src/player/PlayerMovement.cpp), [PlayerPhysics.cpp](https://github.com/Vallemoss/voxel-lab/blob/636b936c060406411590ae74af3fb41f8de4c071/src/player/PlayerPhysics.cpp), [PlayerView.cpp](https://github.com/Vallemoss/voxel-lab/blob/636b936c060406411590ae74af3fb41f8de4c071/src/player/PlayerView.cpp) and [BlockEditing.cpp](https://github.com/Vallemoss/voxel-lab/blob/636b936c060406411590ae74af3fb41f8de4c071/src/player/BlockEditing.cpp).

## Player body

PlayerBody stores a global bottom-center feet position, width 0.6, height 1.8 and eye height 1.62. Width is also the depth on Z. The axis-aligned physics box is separate from the detailed character mesh and does not rotate with camera yaw/pitch. These are prototype dimensions, not final art constraints.

playerBounds computes feet minus/plus half-width on X/Z, feet Y at the bottom and feet Y plus height at the top. playerEyePosition adds eyeHeight to feet Y. setPlayerEyePosition validates a candidate body before replacing the original. Dimensions must be finite and positive, with 0 < eyeHeight < height; computed bounds/eyes must remain representable. Failure leaves output/body unchanged.

For feet (1,0.5,1), the bounds are (0.7,0.5,0.7) to (1.3,2.3,1.3), and the eyes are at (1,2.12,1). The game's camera uses render coordinates: SceneSpace converts an eye point to global coordinates before deriving feet. For this fixture, render eyes (6,5,8) become global (6,13,8), yielding feet Y=11.38. main now owns this body as the authoritative position. The authoritative body drives physics; PlayerView derives the visual eye used by the camera, selection and gameplay editing. Both physical and visual eye calculations remain global double precision before camera conversion.

## AABB contract

Aabb stores three-component double min/max vectors. validAabb requires finite coordinates and min < max on all axes. relateBoxes returns Separated, Overlapping or InvalidBox. Face, edge and corner contact are separated; a positive-length intersection on all three axes is overlap. A blanket epsilon does not erase small represented penetrations.

The block at integer center i occupies i - 0.5 to i + 0.5 on each axis. Standing exactly on its upper face is allowed. A single adjacent representable value penetrating that face is detected. Invalid or zero-volume boxes are not interpreted as free space.

## Read-only World query

queryWorldBox receives const World&, a global AABB and a cell budget. It performs no writes, region creation, dirty notification, mesh work or per-query heap allocation. All current non-Air cells are considered solid; future material/partial-shape behavior needs explicit physical definitions.

| Result | Meaning |
| --- | --- |
| Clear | Every candidate cell is known Air; the full box is known empty under the current full-cube rules. |
| Solid | At least one known non-Air cell overlaps; block/type provide a witness. |
| RegionMissing | No solid was found, but at least one candidate cell has missing region data; block is the first missing witness. |
| InvalidBox | Nonfinite, inverted or zero-volume bounds. |
| InvalidBudget | Budget is zero or exceeds the hard limit. |
| CoordinateOutOfRange | The box extends beyond the supported geometric int-cell domain. |
| CellLimit | The full candidate range would exceed the supplied budget; no cells were queried. |

Only Clear proves known free space. The default type Air in other statuses does not establish availability. block is meaningful only for Solid/RegionMissing and is not a nearest-camera hit. queriedCells counts actual World lookups, which can stop early on a solid.

The default budget is 256 cells, with an accepted hard limit of 4096. Candidate counts are checked by division before multiplication to avoid overflow. Parameter/domain/budget failures happen before traversal. Valid outer domain faces are INT_MIN - 0.5 and INT_MAX + 0.5; extending beyond them is rejected before narrowing to int. Loop variables are wider than int so the final-cell increment remains representable.

Candidate ranges use comparisons against floor(coordinate) + 0.5, preserving tiny penetrations that naive coordinate + 0.5 rounding can erase. X varies first inside Z inside Y. Missing data is remembered while the bounded scan continues; a known solid takes priority. With no solid, any missing cell prevents Clear. This differs from the directional ray's stop-at-first-unknown policy.

## Static-query validation

collision_data covers 26 contact directions, penetrations, invalid inputs, feet/eye conversions, output preservation, half-cell neighbors, availability priority and purity. Budgets include exact 8/4096-cell cases and a full-domain overflow guard. Signed chunk/region boundaries and int extremes are tested. Five hundred queries are compared with independent brute-force interval intersections over 100 solid blocks. Assertions are active in Release, and CTest imposes a 30-second safety timeout.

Static occupancy alone does not validate a movement path: two empty endpoint boxes can have a wall between them. The runtime controller therefore uses the one-axis sweep below. The queries remain geometric primitives; PlayerPhysics now adds gravity, grounded state and jumping. A character mesh remains separate.

## One-axis swept paths

sweepWorldAxis receives const World&, a valid AABB, axis 0/1/2, finite signed distance and a cell budget. The union of start/end bounds is the exact swept volume for one-axis translation. Candidate range/domain/budget validation occurs before traversal; InvalidMotion distinguishes invalid axis/distance input. Zero distance uses the static occupancy query. The returned signed distance is the permitted travel.

Every candidate is considered to identify the nearest blocking face, not the first cell in enumeration order. Solid and RegionMissing both obstruct movement; a nearer unknown cell prevents reaching a farther solid. On an equal-distance tie, a known solid is preferred. Initial intersection blocks at zero distance. Static queryWorldBox retains its separate solid-priority contract. Both APIs are read-only and bounded.

## Transactional body movement

movePlayer validates finite displacement, body/eye geometry and the known-free starting volume. PlayerAxisStep=0.25 and PlayerMaxMoveSteps=64 bound work; the requested Euclidean length must not exceed 16 units per call. The component maximum determines subdivisions. Each subdivision resolves X, then Y, then Z using a sweep; an obstructed component clips to contact while other components continue, allowing wall sliding.

Contact feet are anchored to the obstacle face and the appropriate body extent within the requested segment. The candidate body is checked again. Up to PlayerContactAdjustments=8 representable-coordinate checks/retractions handle contact rounding using nextafter toward the prior coordinate, without a blanket penetration epsilon. Failure preserves the original body for the whole call, including earlier successful components.

| PlayerMoveResult field | Contract |
| --- | --- |
| status | Completed can include clipped motion; InvalidInput, InvalidBody, InitialBlocked, QueryFailed and PrecisionFailure do not commit a new body. |
| applied | Actual signed feet displacement; zero on error. |
| blocked | X/Y/Z flags accumulate constrained components within this call; not grounded state. |
| lastCollision | Latest stored obstacle/error witness; not a persistent contact manifold. |
| queriedCells | World lookups performed by this controller call, including validation checks; not total frame lookups or elapsed time. |

Input generates normalized horizontal velocity from yaw and separate fresh jump input. PlayerPhysics applies elapsed time through fixed ticks; PlayerMovement still accepts displacement, not velocity. Camera position is derived from the committed body, while orientation remains input-controlled. Global body doubles do not implement a floating origin for distant float rendering.

## Safe reset and block placement

tryPlacePlayerAtEye remains the full-volume validator for explicit eye poses and the legacy demo reset. Normal terrain startup/R instead uses trySpawnTerrainPlayer: read stored columns, find a candidate surface, require clear body bounds and known-solid support, then confirm proposed body/camera together. Failure preserves pose. R stages the origin window if needed, including its saved session edits. Success clears physics velocity/time/pending jump/history; refusal retains velocity and pose while dropping partial time/pending jump for that reset frame.

The physical-eye applyPlayerBlockEdit validates body geometry and protects its AABB; it remains available alongside the point-guarded tools API. Runtime applyPlayerViewEdit instead samples a validated visual eye, queries a fresh target and protects both physical and visual volumes. PlayerOverlap reports physical penetration, ViewOverlap reports displayed-body penetration, and InvalidPlayerView reports an unavailable sample. Exact contact remains allowed. No-action and ordinary refusals preserve World and pending mesh work.

The optional development demo can replace/remove geometry independently of the body. If this invalidates the current volume, main attempts the safe initial pose. If recovery is unavailable, the game follows controlled cleanup and returns failure rather than enabling noclip. Movement alone does not dirty meshes or allocate regions.

## Movement and placement validation

movement_data covers all six axis directions, nearest negative-axis contact, unknown-before-solid ordering, long paths, wall sliding, repeated stable contact, floor/ceiling limits, signed chunk/region seams, invalid input, budget failures with complete rollback and safe spawn refusal. Five hundred swept queries are compared with an independent interval oracle; 1,000 reproducible moves retain known-free bounds. A unit-width contact at feet coordinate zero exercises cancellation handling.

player_editing_data covers body-required ray origins, torso/shoulder overlap when the eye lies outside the candidate cube, allowed exact contact, fresh break targets, invalid bodies and unchanged data/pending queues on refusal. The original collision_data and editing_data continue to test their own APIs. Assertions remain active in Release; collision_data, movement_data and player_editing_data have 30-second CTest safety timeouts.

## Fixed-tick gravity and jumping

PlayerPhysicsState stores verticalVelocity, accumulator, grounded, jumpPending and GroundSupport. advancePlayerPhysics accepts finite horizontal velocity with Y=0, a fresh jump press, active frame seconds and a collision cell budget. Horizontal speed is bounded by PlayerWalkSpeed=3. Each fixed tick uses semi-implicit Euler: vy=max(vy-20*dt,-30), then dy=vy*dt. An accepted jump first sets vy=7. The resulting default height is approximately 1.2 world units; a one-block step can be reached by jumping but is not climbed automatically.

The accumulator consumes PlayerPhysicsTick=1/120 second at a time. Each frame accepts at most 0.1 second and executes at most 12 ticks; discardedSeconds reports excess input time. Remaining fractional time carries to the next frame. The 1e-12 tolerance is only for clock arithmetic, never collision geometry. Render frames may execute zero ticks. Tests with the same constant intent split into 30/60/144 frame intervals produce the same 120-tick evolution over one second; this does not assert cross-machine or different-input-sampling determinism.

The complete frame is transactional: candidate body and physics state are committed together only after all ticks succeed. Invalid input, query failure or movement/precision failure preserves both originals, including after earlier ticks moved the candidate. Result motion.applied is zero on error, while attempted work/tick counts may remain diagnostic. Physics never writes World, creates regions or dirties meshes.

## Solid ground, ceilings and unavailable data

When vertical velocity is nonpositive, a downward sweep of up to PlayerGroundProbe=0.001 searches for support. A known solid permits a bounded snap validated by PlayerMovement, then grounded=true, support=Solid and vy=0. This small downward correction does not shrink boxes or erase overlaps. Side-wall contact does not count as ground. Support is refreshed after movement, so walking beyond an edge or removing the supporting block permits falling.

RegionMissing is a movement barrier but gives grounded=false/support=Unknown and never authorizes jumping. Falling toward the lower unknown boundary stops safely without treating missing data as terrain. Upward clipping against a ceiling clears vy; the body then falls instead of acquiring grounded state from a generic blocked-Y flag.

A jump press waits only until the next tick and is then consumed. It succeeds with known support or is discarded in the air. Holding Space does not repeat after landing; there is no double jump, coyote time or landing buffer. The controller resolves axes in the existing X/Y/Z order and retains that prototype's corner/edge bias. No slopes, auto-step, crouching or moving platforms are implemented.

On inactivity, partial time and pending jump input are cleared while vertical velocity is preserved. Resume does not simulate time spent out of focus. Gravity remains active with a free cursor in a focused, non-minimized window. Pause also invalidates visual history, and the resumed camera uses the safe current pose until a new tick pair exists. Positional interpolation is now active; mouse orientation remains immediate.

## Physics and arena validation

physics_data covers falling, 1,000 stable resting ticks, jump height, fresh/air requests, ceiling contact, support removal, side walls, unknown ground, finite-floor edges, terminal speed, constant-intent time partitions, queued-to-next-tick presses, pause, elapsed-time clamping, invalid input, budgets and complete rollback after a previously successful tick.

player_scene_data verifies 1,055 blocks, four regions, 2,270 faces and 4,540 triangles, compares surfaces against an independent neighborhood count, checks initial spawn landing, restores a missing arena region without losing foreign edits and retains the original 27-block CPU fixture. Both tests retain assertions in Release and have 30-second CTest timeouts.

F9 now reports grounded, vy, support, tick count and discarded time alongside the previous selection/framebuffer fields. Its applied displacement and blocked flags aggregate this frame's ticks; cell queries cover physics validation, support/snap and controller movement, excluding selection, editing and meshing. They do not measure CPU duration or total frame queries.

## Adjacent tick history

PlayerPhysicsState now includes PlayerTickHistory with previous/current PlayerBody snapshots and a valid flag. Each successful tick records its starting body and confirmed ending body inside the transactional state copy. Frames with several ticks retain only the last adjacent pair; frames with none retain the endpoints and advance fractional time. A failed later tick rolls history back together with the body and physics state.

PlayerView samples alpha=accumulator/PlayerPhysicsTick and lerps feet between those endpoints; it never assigns the result back to the physical player or alters physics time. Dimensions must match, the recorded current pose must match the authoritative body, and the pose distance must fit a bounded single-tick displacement derived from the configured speed limits and ground snap. An absent/stale history selects the current pose instead of interpolating a teleport.

## Safe view sampling

samplePlayerView first validates the current body/eye, timing and known-free current volume. Failure returns InvalidBody, InvalidTiming or CurrentUnavailable. A valid current pose can then be used directly or as a fallback. With matching history, the axis-aligned union of previous/current boxes must be known Air; that conservative envelope contains every straight interpolated pose of the same box. A solid, missing cell or exhausted envelope budget rejects the historical path. The actual rounded interpolated body is checked again before presentation.

| PlayerViewMode | Returned pose |
| --- | --- |
| Disabled | Current physical pose; F10 interpolation is off. |
| HistoryReset | Current pose; no usable history. |
| HistoryMismatch | Current pose; endpoints, dimensions or distance do not match the tick contract. |
| BlockedHistory | Current pose; the conservative historical path/result was not confirmed free. |
| Interpolated | Validated previous/current blend using fractional tick time. |

Ready describes validity of the returned pose, not necessarily validity of the old path. A Ready fallback can carry a solid/unknown safety witness from its rejected envelope. Fallback alpha=1 denotes the displayed current pose. Current-volume failure is never hidden behind a fabricated camera. Queries are read-only and bounded individually; the accumulated view lookup count is separate from physics and ray work.

## Camera, picking and edits

The visual eye is a global double vector shared by camera conversion and CPU rays. Current yaw/pitch defines direction; orientation is not interpolated. Presentation has a nominal one-tick delay (about 8.33 ms at 120 Hz), separate from other system latency. F10 provides a presentation comparison, not a change to simulation or an FPS optimization claim.

main freezes a visual snapshot before a click. The fresh gameplay editing sample derives the same eye because the current single-threaded loop performs no intervening World write. After mutation/mesh synchronization, selection is refreshed from the frozen eye without resampling the camera. Placement checks both body boxes so a new cube cannot enclose the delayed visual body while missing the advanced physical body. Later frames recheck history against updated World data.

## View validation

view_data verifies last-adjacent snapshots, zero/multiple ticks, interpolation weights, disabled mode, reset/pause/mismatched history, invalid timing/body, solid/unknown envelopes, query budgets and World purity. A corner test has free endpoint boxes but a penetrating naive midpoint; the returned current-pose fallback stays free. Another test makes visual and physical rays hit different blocks and verifies the visual target is edited, while the original physical target remains.

Placement tests separately cover physical-only overlap, visual-only overlap, allowed exact contact, invalid view and no action. Sampling across 144 frame intervals leaves physics evolution unchanged, and a late-tick failure retains committed history. Assertions remain active in Release; view_data has a 30-second CTest timeout. The existing thirteen CPU cases remain independent and unchanged.

The synthetic islands workloads are available only in the static benchmark path. They do not start the player controller, change body dimensions or replace the procedural gameplay scene. Renderer fixture selection remains separate from physical collision and visual-eye editing rules.

## Terrain spawn and physical support

The default column (0,0) has surface-center Y=16, so feet start at Y=16.5. Assigning feet directly to the half-integer block top avoids eye-to-feet subtraction at the contact boundary. Eight known regions provide terrain and headroom through Y=63, including for the allowed generated surface Y=31.

Spawn scans at most 1,024 footprint columns in deterministic center-out square-ring order, reading Y=63 down to zero. Unknown data rejects a column. The first stored solid proposes a body position; queryWorldBox must return Clear and a downward PlayerGroundProbe sweep must return Solid with zero distance. The body is committed only then. A failed search preserves the old body; invalid dimensions produce InvalidBody. Valid dimensions can recover an invalid old position.

This is a bounded startup/reset operation, not a per-frame search, cave-finding routine or Euclidean-nearest guarantee. Edits may change support or require a different column. An unknown lower boundary blocks movement but never grants grounded jumping. terrain_scene_data validates these cases and the existing physics support/jump path.

## Movement during loading

Physics and selection continue to use the current area while the next area is prepared. Unknown cells still stop movement. The final clearance check uses the player's latest physical body. The game invalidates visual history only when the replacement becomes active or another event requires it.

## Exploration movement, 3.120

Walking speed is 6 blocks/s; holding either Shift while moving raises horizontal speed to 10 blocks/s. Diagonal input shares the same speed budget. Shift+F12 remains a view-distance chord and suppresses sprint for that frame. Fixed-tick gravity, jump height and swept collision remain unchanged. Sprint does not persist after releasing Shift or losing cursor capture.
