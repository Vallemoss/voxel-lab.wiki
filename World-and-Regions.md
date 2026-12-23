# World and Regions

## PROJECT STATUS

World now owns a bounded collection of regions, indexed by global region coordinates in std::map<RegionKey, Region>. Queries cross chunk and region boundaries, including negative coordinates. Region creation and removal are explicit; reads and ordinary writes never create missing regions.

The game now initializes a 32 × 32 floor with 1,055 occupied blocks, including obstacles and a four-cell pit. Floor centers span X/Z=-16..15 at Y=8; its upper face is Y=8.5. The same four regions reserve 32 chunks and capacity for 131,072 cells, with four nonempty chunk meshes. Filling existing Air adds surfaces without adding regions. initializeTestWorld remains a separate 5 × 3 × 5 CPU fixture with 27 occupied blocks and 48 Air positions; SceneSpace retains its translation based on origin (-2,8,-2).

Each chunk contains 16 × 16 × 16 cells, and each region groups 2 × 2 × 2 chunks. WorldRegionLimit currently allows eight present regions. The map owns its dynamically allocated entries; World copying is disabled to avoid accidental duplication of the collection. Block and coordinate modules remain independent of graphics.

queryBlock distinguishes Available content from RegionMissing. Known Air is therefore separate from absent region data. getBlock remains a convenience for callers intentionally treating missing regions as empty. setBlock requires the destination region to exist. countBlocks counts occupied cells across all present regions, including those outside the display fixture.

Ray-based editing breaks and places full opaque blocks up to six world units from the sampled visual eye. Selection, camera and gameplay edits share that eye, while placement protects both physical and displayed body volumes. Capture/press guards and tracked updates remain active. Twenty-one independent CPU tests and checkpoint acceptance checks passed. Horizontal walking, 120 Hz physics, gravity and grounded jumps retain their simulation rules; unknown regions never count as ground.

Arena initialization builds four nonempty GPU chunk meshes from 2,270 exposed unit faces, with zero provisional faces. The original CPU fixture retains its 78 exposed faces. Later mutations through the World interface mark the owner and affected face neighbors, including across chunk/region borders. synchronizeMeshes stages replacement buffers, retires affected old records and acknowledges pending changes only after success. Unaffected meshes are reused; an empty change set performs no extraction or uploads. drawFrame itself remains a cached drawing path. The ray and visuals use shared inverse scene translations, so global targets stay aligned with the centered rendering. Edits now pass through BlockEditing and the notified World mutation interface, followed by mesh synchronization and a fresh visual selection. A deterministic CPU terrain sampler is available independently of this stored scene. Constructing and rendering a generated World, streaming and persistence remain planned. Back-face and frustum culling already operate in the renderer. No controlled cross-version or Minecraft performance comparison has been made.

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

findRegion returns a non-owning const Region pointer or nullptr. Existing pointers survive insertion, but removing that entry or clearing/destroying the collection invalidates them. removeRegion discards the region data; recreating it produces Air rather than restoring a saved copy. World copy/assignment are disabled.

Available/Air means known empty content. RegionMissing means data is absent; its default type field does not establish that the terrain is Air. getBlock intentionally offers the simpler missing-as-Air behavior, while callers that need availability use queryBlock. The CPU face extractor exposes provisional exterior faces beside missing neighbors and records their count. World mutations now notify synchronizeMeshes so affected cached geometry and availability metadata are rebuilt before drawing.

clearWorld marks the current regions before clearing their storage. The fixture initializer uses this tracked operation to replace the existing collection. It explicitly ensures the required regions before writing its cells; ordinary setBlock does not do that. If the region limit cannot fit the fixture, initialization returns false and leaves an empty world rather than a partial scene. The previous contents are not preserved by this test helper.

Chunks and regions flatten arrays with X varying first, then Z, then Y. A region is an in-memory grouping, not a save file. Type values and dimensions do not define a persistent format. The entry limit is not a measurement or bound of total process memory.

## Player arena construction

PlayerTestScene defines deterministic development geometry rather than procedural terrain. The floor contains 1,024 possible cells minus a 2 × 2 pit at X=-8..-7, Z=4..5. The original two-block pillar, a 21-block wall, a nine-block low ceiling and a three-block step bring the total to 1,055. The wall is at X=-4, Z=-3..3, Y=9..11; the ceiling at X=3..5, Z=0..2, Y=11; and the one-level step at X=2, Z=-4..-2, Y=9.

initializePlayerTestWorld replaces the arena through tracked World functions. restorePlayerTestRegion accepts only a missing member of the four arena region keys; existing/foreign regions are refused. Restoration writes that region's default blocks without overwriting another region's edits. F7 uses regional restoration and F8 resets the whole arena. Data queries and player movement still never allocate a region implicitly.

There is known Air beyond the floor within the existing regions. Walking or falling into it is allowed; reaching missing data stops movement safely. A lower unknown boundary is a data barrier, not physical ground, and does not enable jumping. Falling death/automatic respawn and streaming are not implemented; a safe R reset remains available.

PlayerView reads World without creating regions, modifying blocks or notifying meshes. A known-free current body is required. The union of previous/current body boxes must also be known free to permit straight visual interpolation; solids or unknown cells in that conservative envelope select the current-pose fallback. This availability check is separate from provisional rendering faces. The physical XYZ movement path and the visual straight segment are different contracts.

Geometry bounds are derived from exposed mesh vertices, not from a new World storage range. Maintaining or printing them does not allocate regions or change known/missing-data semantics. The controlled render cases each initialize the same intact player arena and do not perform gameplay mutations; the original 27-block CPU fixture remains independent.

Frustum rejection affects only GPU submissions for a frame. It does not remove regions/cells, alter known/missing data, clear pending mesh notifications or release cached mesh resources. A frame may report zero submitted blocks while the intact World still stores 1,055 occupied cells.

## Synthetic benchmark fixtures

islands8 and islands64 both allocate eight existing regions at keys 0/1 on each axis: 64 reserved chunks and 262,144 cell positions. The region limit stays eight, and chunk/region dimensions are unchanged. Each occupied chunk contains one 3 × 3 × 3 Grass island at local coordinates 7..9. Eight islands use the outer chunk coordinates 0/3; 64 islands use all 0..3 coordinates. Air separates islands, with no cross-chunk surface contacts.

The worlds contain 216 or 1,728 occupied cells. Each island's central cell has no exposed face, so mesh representation counts are 208 or 1,664. These quantities differ from reserved capacity, submitted counts after frustum rejection and actual process/GPU memory. These fixtures are deterministic test data, not procedural terrain, streaming or an expansion of the playable world. Valid initialization resets prior data; invalid scene/configuration is rejected before clearing, while a returned construction failure leaves an empty fixture.

## Procedural prediction versus stored content

Checkpoint 3.31 introduces sampleTerrainHeight and sampleTerrainBlock without allocating or changing regions. The sampler predicts Dirt from Y=0 through H−1, Grass at H and Air outside that vertical interval. These predictions describe generation rules, not present data or saved edits.

queryBlock remains authoritative for loaded content and availability. An absent region stays RegionMissing even if the generator can predict its initial blocks. Ordinary reads, collision checks and editing must not implicitly generate a region. The current application continues to initialize the arena; bounded terrain construction and safe spawn are planned for checkpoint 3.32. See [Procedural Terrain](https://github.com/Vallemoss/voxel-lab/wiki/Procedural-Terrain).
