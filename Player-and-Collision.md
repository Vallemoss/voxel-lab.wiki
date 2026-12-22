# Player and Collision

Checkpoint 3.22 adds tested CPU geometry and occupancy-query APIs. I completed all nine data tests and the runtime regression checks. The free-flight game has not yet adopted this body for movement or placement safety; that integration is the next checkpoint.

Source baseline: [07780cc](https://github.com/Vallemoss/voxel-lab/tree/07780cc19ef95ec03b7e3265e30c65187660c778). The implementations are [Collision.cpp](https://github.com/Vallemoss/voxel-lab/blob/07780cc19ef95ec03b7e3265e30c65187660c778/src/Collision.cpp) and [PlayerBody.cpp](https://github.com/Vallemoss/voxel-lab/blob/07780cc19ef95ec03b7e3265e30c65187660c778/src/PlayerBody.cpp).

## Player body

PlayerBody stores a global bottom-center feet position, width 0.6, height 1.8 and eye height 1.62. Width is also the depth on Z. The axis-aligned physics box is separate from the detailed character mesh and does not rotate with camera yaw/pitch. These are prototype dimensions, not final art constraints.

playerBounds computes feet minus/plus half-width on X/Z, feet Y at the bottom and feet Y plus height at the top. playerEyePosition adds eyeHeight to feet Y. setPlayerEyePosition validates a candidate body before replacing the original. Dimensions must be finite and positive, with 0 < eyeHeight < height; computed bounds/eyes must remain representable. Failure leaves output/body unchanged.

For feet (1,0.5,1), the bounds are (0.7,0.5,0.7) to (1.3,2.3,1.3), and the eyes are at (1,2.12,1). The game's camera uses render coordinates: SceneSpace converts an eye point to global coordinates before deriving feet. For this fixture, render eyes (6,5,8) become global (6,13,8), yielding feet Y=11.38. No player state has been added to World or main yet.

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

## Validation and next integration

collision_data covers 26 contact directions, penetrations, invalid inputs, feet/eye conversions, output preservation, half-cell neighbors, availability priority and purity. Budgets include exact 8/4096-cell cases and a full-domain overflow guard. Signed chunk/region boundaries and int extremes are tested. Five hundred queries are compared with independent brute-force interval intersections over 100 solid blocks. Assertions are active in Release, and CTest imposes a 30-second safety timeout.

These static queries do not supply velocity, a resolution normal, grounded state, gravity, steps or a swept path. Two empty endpoint boxes can still have a wall between them. Movement integration must validate the path and resolve contact; placement safety must check the body instead of only the camera point. Those runtime behaviors remain planned.
