# World and Regions

## PROJECT STATUS

World now owns a bounded collection of regions, indexed by global region coordinates in std::map<RegionKey, Region>. Queries cross chunk and region boundaries, including negative coordinates. Region creation and removal are explicit; reads and ordinary writes never create missing regions.

Normal gameplay starts with 64 × 64 generated columns at X/Z=-32..31. The default seed 1337 and surface limits 8..20 produce 64,659 occupied cells. The active area holds eight regions, 64 chunks and 262,144 cells. The development arena remains a separate 1,055-block fixture. The original CPU fixture contains 27 blocks.

Each chunk contains 16 × 16 × 16 cells, and each region groups 2 × 2 × 2 chunks. WorldRegionLimit currently allows eight present regions. The map owns its dynamically allocated entries; World copying is disabled to avoid accidental duplication of the collection. Block and coordinate modules remain independent of graphics.

queryBlock distinguishes Available content from RegionMissing. Known Air is therefore separate from absent region data. getBlock remains a convenience for callers intentionally treating missing regions as empty. setBlock requires the destination region to exist. countBlocks counts occupied cells across all present regions, including those outside the display fixture.

Ray-based editing breaks and places full opaque blocks up to six world units from the sampled visual eye. Selection, camera and gameplay edits share that eye, while placement protects both physical and displayed body volumes. Capture/press guards and tracked updates remain active. Horizontal walking, 120 Hz physics, gravity and grounded jumps retain their simulation rules; unknown regions never count as ground.

The initial area has 32 nonempty chunk meshes and 13,708 exposed faces. Region transitions mark departing and arriving chunks and their face neighbors for mesh synchronization. Rendering uses the resulting cache.

## Moving area (checkpoint 3.35)

The window spans two regions on each axis. Y stays at regions 0 and 1, covering block centers 0 through 63. The horizontal window follows the player's physical feet. A shift changes four regions along one axis or six on a diagonal.

| Movement along X with Z near zero | Active X regions | Known X block centers |
| --- | --- | --- |
| Start | −1 and 0 | −32 through 31 |
| Reach X=17.5 | 0 and 1 | 0 through 63 |
| Walk back to X=16 | 0 and 1 | 0 through 63 |
| Return to X=13.5 | −1 and 0 | −32 through 31 |

The central boundary starts at −0.5 because block centers use integers. The shift threshold is 18 units on either side. Each shift advances 32 blocks, leaving a four-unit gap between the forward and reverse triggers. This hysteresis avoids repeated loading near a single boundary. Z follows the same rule.

When space runs out, cached destinations can trade places with departing regions. The controller checks older cached entries for unchanged data before checking the outgoing group. If more than eight edited regions would have to remain inactive, the shift is refused. Collision still stops the player at unknown cells. Return to a loaded area or undo edits to free capacity. Closing the game loses all changes.

## Incremental transitions (checkpoint 3.36)

A threshold crossing starts preparation. The current area remains authoritative for movement, selection and drawing until the candidate and its meshes are complete. A reversal or changed diagonal target cancels stale work. An edit updates the live area immediately and invalidates the candidate. Repeated edits can delay a shift. Missing cells remain barriers during a delay. R cancels pending work and performs a synchronous safe reset.

See [Architecture](https://github.com/Vallemoss/voxel-lab/wiki/Architecture#staging-and-publication) for the limits of each stage.

## Bounded terrain regions (checkpoint 3.34)

The CPU controller accepts global **region** coordinates. Its active World holds up to eight regions. A separate cache holds up to eight more for the lifetime of the set. Only active regions participate in queries, collision and mesh construction.

| Operation | Result |
| --- | --- |
| `activateTerrainRegion` | Restore the cached region with all edits, generate a complete new region or report `AlreadyActive`. |
| `deactivateTerrainRegion` | Move the region to the cache. Queries now return `RegionMissing`, even for previously empty cells. |
| `discardUnchangedTerrainRegion` | Compare every block with freshly generated data using the same settings. Any difference returns `EditedRegion` and keeps the cached data. Reverting all edits makes the region eligible for discard. |

For example, removing the block at (32, 0, 4) exposes the positive X face of (31, 0, 4). Deactivating the eastern region makes its data unavailable. Restoring it brings back the hole and leaves the neighboring face exposed.

Activation and deactivation invalidate the region and its six face-adjacent slabs. The controller refuses a transition if the resulting set would exceed 512 distinct pending chunk keys. A full destination returns `ActiveLimit` or `InactiveLimit`. The low-level controller never evicts automatically. The streaming layer explicitly discards unchanged entries when necessary. A direct deactivation requires a free cache slot. A staged shift can exchange cached destinations or discard clean outgoing regions. Session data is lost when the set is destroyed.

## CPU occupancy queries

The new [Player and Collision](https://github.com/Vallemoss/voxel-lab/wiki/Player-and-Collision) modules consume these World queries without changing storage or pending work. A known solid is a blocking witness; when there is no solid, any missing candidate cell prevents Clear. Collision queries never allocate regions, write blocks or rebuild meshes. Runtime movement now uses bounded occupancy queries and nearest-contact axis sweeps. Missing region data blocks travel; it is not converted into Air. Sweeps stop at the nearest solid or unknown cell, while the static occupancy query retains its solid-priority rule. Neither operation creates regions or changes pending mesh work.

## Addressing and storage contracts

| Layer | Address passed to its public access functions | Missing/outside behavior |
| --- | --- | --- |
| Chunk | Local block coordinates satisfying `0 <= coordinate < ChunkSize` on each axis. | Read Air; reject the write. |
| Region | Global integer block coordinates belonging to its position. | Read Air; reject the write. The individual container does not search neighbors. |
| World | Global integer block coordinates; display-fixture bounds do not restrict queries. | queryBlock returns RegionMissing when the target region is absent; setBlock returns false. Neither inserts an entry. |

For ChunkSize = 16, block X = -1 maps to chunk -1/local block 15. With two chunks per region on X, that chunk maps to region -1/local chunk 1. Block X = 32 maps to chunk 2/local block 0, then region 1/local chunk 0. Y and Z use their corresponding region dimensions.

RegionKey contains three region-coordinate integers. ensureRegion reuses an existing entry without clearing it, or constructs an empty Region in its map node if below WorldRegionLimit. Its key and Region::position must agree. Access the collection through the World functions; the public struct remains a convention-based teaching interface at this stage.

findRegion returns a non-owning const Region pointer or nullptr. Reacquire pointers after a window shift. Existing pointers survive ordinary insertion, but removing that entry or clearing/destroying the collection invalidates them. removeRegion discards the region data; recreating it produces Air rather than restoring a saved copy. World copy/assignment are disabled.

Available/Air means known empty content. RegionMissing means data is absent; its default type field does not establish that the terrain is Air. getBlock intentionally offers the simpler missing-as-Air behavior, while callers that need availability use queryBlock. The CPU face extractor exposes provisional exterior faces beside missing neighbors and records their count. World mutations now notify synchronizeMeshes so affected cached geometry and availability metadata are rebuilt before drawing.

clearWorld marks the current regions before clearing their storage. The fixture initializer uses this tracked operation to replace the existing collection. It explicitly ensures the required regions before writing its cells; ordinary setBlock does not do that. If the region limit cannot fit the fixture, initialization returns false and leaves an empty world rather than a partial scene. The previous contents are not preserved by this test helper.

Chunks and regions flatten arrays with X varying first, then Z, then Y. A region is an in-memory grouping, not a save file. Type values and dimensions do not define a persistent format. The entry limit is not a measurement or bound of total process memory.

## Player arena construction

PlayerTestScene defines deterministic development geometry rather than procedural terrain. The floor contains 1,024 possible cells minus a 2 × 2 pit at X=-8..-7, Z=4..5. The original two-block pillar, a 21-block wall, a nine-block low ceiling and a three-block step bring the total to 1,055. The wall is at X=-4, Z=-3..3, Y=9..11; the ceiling at X=3..5, Z=0..2, Y=11; and the one-level step at X=2, Z=-4..-2, Y=9.

initializePlayerTestWorld replaces the arena through tracked World functions. restorePlayerTestRegion accepts only a missing member of the four arena region keys; existing/foreign regions are refused. Restoration writes that region's default blocks without overwriting another region's edits. F7 uses regional restoration and F8 resets the whole arena. Data queries and player movement still never allocate a region implicitly.

There is known Air beyond the floor within the existing regions. Walking or falling into it is allowed; reaching missing data stops movement safely. A lower unknown boundary is a data barrier, not physical ground, and does not enable jumping. Falling death/automatic respawn and streaming are not implemented; a safe R reset remains available.

PlayerView reads World without creating regions, modifying blocks or notifying meshes. A known-free current body is required. The union of previous/current body boxes must also be known free to permit straight visual interpolation; solids or unknown cells in that conservative envelope select the current-pose fallback. This availability check is separate from provisional rendering faces. The physical XYZ movement path and the visual straight segment are different contracts.

Geometry bounds derive from emitted mesh vertices, not a new storage range. Maintaining bounds does not allocate regions or change known/missing semantics. Controlled render captures initialize arena/island fixtures without gameplay mutation; they do not measure normal procedural terrain.

Frustum rejection affects only submissions for the current frame. It does not remove cells, alter availability, clear pending mesh work or release cached resources. Zero submitted blocks does not imply an empty World; the default generated World still stores 15,826 occupied cells before edits.

## Synthetic benchmark fixtures

islands8 and islands64 both allocate eight existing regions at keys 0/1 on each axis: 64 reserved chunks and 262,144 cell positions. The region limit stays eight, and chunk/region dimensions are unchanged. Each occupied chunk contains one 3 × 3 × 3 Grass island at local coordinates 7..9. Eight islands use the outer chunk coordinates 0/3; 64 islands use all 0..3 coordinates. Air separates islands, with no cross-chunk surface contacts.

The worlds contain 216 or 1,728 occupied cells. Each island's central cell has no exposed face, so mesh representation counts are 208 or 1,664. These quantities differ from reserved capacity, submitted counts after frustum rejection and actual process/GPU memory. These fixtures are deterministic test data, not procedural terrain, streaming or an expansion of the playable world. Valid initialization resets prior data; invalid scene/configuration is rejected before clearing, while a returned construction failure leaves an empty fixture.

## Procedural prediction versus stored content

Checkpoint 3.31 introduces sampleTerrainHeight and sampleTerrainBlock without allocating or changing regions. The sampler predicts Dirt from Y=0 through H−1, Grass at H and Air outside that vertical interval. These predictions describe generation rules, not present data or saved edits.

queryBlock remains authoritative for loaded content and availability. An absent region stays RegionMissing even when generation can predict its initial blocks. The streaming controller publishes complete regions through tracked transitions. Reads, collision and ordinary edits still never allocate regions implicitly. Spawn/reset reads this stored World, including edits. See [Procedural Terrain](https://github.com/Vallemoss/voxel-lab/wiki/Procedural-Terrain).

## Finite regression fixture (checkpoints 3.32–3.33)

The finite test factory fills one column at a time from Y=0 through its sampled height, with Grass only on top. Extra known Air above Y=31 provides body clearance for the maximum allowed generated surface. All eight available region entries are reserved at startup; this is a finite scene, not streaming or an automatic increase in WorldRegionLimit.

This fixture retains a 32 × 32 solid footprint with surrounding Air for regression tests. Gameplay fills the entire active footprint and shifts it horizontally.

## Initial generation per chunk

Checkpoint 3.33 supplies the factory with sampleTerrainChunk results addressed in global chunk coordinates. A ready result contains initial cell types without allocating a region or altering World availability. Only the factory applies its solids through setBlock to fresh known-Air storage; a local generated array is not a shortcut around mutation tracking.

The finite regression footprint uses X/Z chunks -1/0 and Y=0 through maximumSurfaceY/ChunkSize. Region padding and all stored values remain identical to the version-1 scene. A present region still makes all of its cells available; chunk generation alone does not implement loading or unloading. Future activation must preserve edited content or explicitly refuse its eviction, with bounded memory/work policies.
