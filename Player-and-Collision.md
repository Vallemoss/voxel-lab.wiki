# Player and Collision

Checkpoint 3.24 adds fixed-tick gravity, known-solid ground contact, fresh-press jumping and horizontal walking to the existing swept collision/body-safe editing controller. Thirteen independent CPU tests and interactive acceptance checks passed. Visual interpolation, automatic stepping, slopes and grounded animation remain separate work.

Source baseline: [1c2ff90](https://github.com/Vallemoss/voxel-lab/tree/1c2ff9034855a2d9c2e4a3e7005823a358b3187f). CPU modules: [Collision.cpp](https://github.com/Vallemoss/voxel-lab/blob/1c2ff9034855a2d9c2e4a3e7005823a358b3187f/src/Collision.cpp), [PlayerBody.cpp](https://github.com/Vallemoss/voxel-lab/blob/1c2ff9034855a2d9c2e4a3e7005823a358b3187f/src/PlayerBody.cpp), [PlayerMovement.cpp](https://github.com/Vallemoss/voxel-lab/blob/1c2ff9034855a2d9c2e4a3e7005823a358b3187f/src/PlayerMovement.cpp), [PlayerPhysics.cpp](https://github.com/Vallemoss/voxel-lab/blob/1c2ff9034855a2d9c2e4a3e7005823a358b3187f/src/PlayerPhysics.cpp) and [BlockEditing.cpp](https://github.com/Vallemoss/voxel-lab/blob/1c2ff9034855a2d9c2e4a3e7005823a358b3187f/src/BlockEditing.cpp).

## Player body

PlayerBody stores a global bottom-center feet position, width 0.6, height 1.8 and eye height 1.62. Width is also the depth on Z. The axis-aligned physics box is separate from the detailed character mesh and does not rotate with camera yaw/pitch. These are prototype dimensions, not final art constraints.

playerBounds computes feet minus/plus half-width on X/Z, feet Y at the bottom and feet Y plus height at the top. playerEyePosition adds eyeHeight to feet Y. setPlayerEyePosition validates a candidate body before replacing the original. Dimensions must be finite and positive, with 0 < eyeHeight < height; computed bounds/eyes must remain representable. Failure leaves output/body unchanged.

For feet (1,0.5,1), the bounds are (0.7,0.5,0.7) to (1.3,2.3,1.3), and the eyes are at (1,2.12,1). The game's camera uses render coordinates: SceneSpace converts an eye point to global coordinates before deriving feet. For this fixture, render eyes (6,5,8) become global (6,13,8), yielding feet Y=11.38. main now owns this body as the authoritative position. The camera eye is derived from it after movement; selection and editing use the global double eye directly.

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

tryPlacePlayerAtEye validates the proposed full body and commits only after queryWorldBox returns Clear. Startup and R use this operation for the initial eye pose. R preserves World edits and refuses an obstructed or unknown destination without changing the player/camera pose; the reset frame does not also move or edit. A successful reset clears physics velocity/time/pending jump; a refusal retains velocity and pose while dropping partial time/pending jump.

Runtime applyPlayerBlockEdit requires valid body geometry, derives the ray from its global eye and rejects placement with positive-volume body overlap as PlayerOverlap. Exact contact is allowed. No-action and ordinary refusals leave World and pending mesh work unchanged. The generic point-guarded applyBlockEdit remains a separate tools/test API. Runtime movement establishes a known-free body before editing; the placement wrapper itself validates body geometry rather than resolving World occupancy.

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

On inactivity, partial time and pending jump input are cleared while vertical velocity is preserved. Resume does not simulate time spent out of focus. Gravity remains active with a free cursor in a focused, non-minimized window. The camera displays the latest confirmed body eye; rendering interpolation remains planned.

## Physics and arena validation

physics_data covers falling, 1,000 stable resting ticks, jump height, fresh/air requests, ceiling contact, support removal, side walls, unknown ground, finite-floor edges, terminal speed, constant-intent time partitions, queued-to-next-tick presses, pause, elapsed-time clamping, invalid input, budgets and complete rollback after a previously successful tick.

player_scene_data verifies 1,055 blocks, four regions, 2,270 faces and 4,540 triangles, compares surfaces against an independent neighborhood count, checks initial spawn landing, restores a missing arena region without losing foreign edits and retains the original 27-block CPU fixture. Both tests retain assertions in Release and have 30-second CTest timeouts.

F9 now reports grounded, vy, support, tick count and discarded time alongside the previous selection/framebuffer fields. Its applied displacement and blocked flags aggregate this frame's ticks; cell queries cover physics validation, support/snap and controller movement, excluding selection, editing and meshing. They do not measure CPU duration or total frame queries.
