# World and Regions

## PROJECT STATUS

World now owns a bounded collection of regions, indexed by global region coordinates in std::map<RegionKey, Region>. Queries cross chunk and region boundaries, including negative coordinates. Region creation and removal are explicit; reads and ordinary writes never create missing regions.

The display fixture remains 5 × 3 × 5 cells with 27 occupied blocks and 48 Air positions. Its global origin is now (-2,8,-2), so the platform still crosses four regions around X/Z zero and has known Air below its base. SceneSpace preserves its rendered position. These regions reserve 32 chunks and capacity for 131,072 cells. This reserves more storage than the previous single-region fixture; it is a routing/correctness milestone, not a memory optimization. The renderer preserves the same platform, column, framing and shared native 64 × 64 textures.

Each chunk contains 16 × 16 × 16 cells, and each region groups 2 × 2 × 2 chunks. WorldRegionLimit currently allows eight present regions. The map owns its dynamically allocated entries; World copying is disabled to avoid accidental duplication of the collection. Block and coordinate modules remain independent of graphics.

queryBlock distinguishes Available content from RegionMissing. Known Air is therefore separate from absent region data. getBlock remains a convenience for callers intentionally treating missing regions as empty. setBlock requires the destination region to exist. countBlocks counts occupied cells across all present regions, including those outside the display fixture.

Ray-based editing breaks and places full opaque blocks up to six world units away. The first capture click does not edit, and held buttons do not repeat. Selection uses the global player eye; F9 reports selection, framebuffer and movement state. Eleven independent CPU cases and the checkpoint acceptance checks passed. The unchanged default world submits 27 represented blocks and 156 triangles in 12 indexed draws; crosshair/outline add one or two draws. Runtime flight is time-based and constrained by the player body; gravity remains unimplemented.

Initialization builds four nonempty GPU chunk meshes from 78 exposed unit faces, now with zero provisional faces in the default fixture because the space below is known Air. Later mutations through the World interface mark the owner and affected face neighbors, including across chunk/region borders. synchronizeMeshes stages replacement buffers, retires affected old records and acknowledges pending changes only after success. Unaffected meshes are reused; an empty change set performs no extraction or uploads. drawFrame itself remains a cached drawing path. The ray and visuals use shared inverse scene translations, so global targets stay aligned with the centered rendering. Edits now pass through BlockEditing and the notified World mutation interface, followed by mesh synchronization and a fresh visual selection. Procedural generation, streaming, persistence and visibility culling remain planned. No controlled cross-version or Minecraft performance comparison has been made.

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
