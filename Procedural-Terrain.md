# Procedural Terrain

## Implementation status

[World profiles](https://github.com/Vallemoss/voxel-lab/wiki/World-Generation) describes all current profiles as of 3.57. The sections below preserve the classic generator and earlier test fixtures.

## Classic reference

Checkpoint 3.36 stages region changes around the player over multiple frames. Terrain version 1 still uses the same global coordinates, seed and sampling rule. The initial 64 × 64 area contains 64,659 occupied blocks. [World and Regions](https://github.com/Vallemoss/voxel-lab/wiki/World-and-Regions) explains movement thresholds and cache limits.

Source baseline: [checkpoint 3.36, f45b1d6](https://github.com/Vallemoss/voxel-lab/tree/f45b1d67da9b9756592b46f5a92073a250e08cd0).

## Configuration and API

| Item | Contract |
| --- | --- |
| TerrainAlgorithmVersion | 1; identifies the sampling rule, not a save-file format. |
| TerrainSettings::seed | uint32_t; default 1337. |
| minimumSurfaceY / maximumSurfaceY | Defaults 8/20; valid when 0 ≤ minimum ≤ maximum ≤ 31. |
| TerrainLatticeSpacing | 16; generation-grid spacing, independent of chunk addressing. |
| sampleTerrainHeight(settings,x,z,height) | Global integer X/Z; returns a bounded integer height on success. |
| sampleTerrainBlock(settings,position,type) | Predicts Grass at H, Dirt from Y=0 through H−1, and Air below zero or above H. |
| sampleTerrainChunk(settings,chunkPosition,output) | Produces initial Chunk data from global chunk coordinates; Ready, InvalidSettings or CoordinateOutOfRange. Failure preserves output. |
| Invalid settings | Return false and preserve the output argument. |
| Equal height limits | Produce a flat surface. |
| State and dependencies | No World allocation, mutable random state, clock input or graphics dependency. |

The same algorithm version, seed, settings and coordinates reproduce the same data regardless of request or chunk-generation order. Different seeds can coincide at some integer heights. Persisting worlds will require retaining the generation version and settings alongside the seed; persistence is not implemented yet.

## Sampling rule

Floor-style division selects the generation-grid cell and a nonnegative local coordinate for each global axis. Four deterministic corner values in 0..255 are combined with cubic interpolation weights. With spacing 16, weights are scaled by 4096; local position p uses p²(48−2p). int64_t intermediates combine the corners, and one final integer division defines rounding for version 1.

The fixed corner-value mixer uses uint32_t modular arithmetic. Its constants and operation order are part of the versioned rule. Grid spacing and arithmetic limits must be reviewed together when changing the algorithm. This is value noise with interpolated scalar values, rather than classic Perlin gradient noise.

## Stored World boundary

The sampler describes initial content. It does not read edits, imply that a region exists, or override RegionMissing. queryBlock remains authoritative for loaded data, collision and editing. TerrainScene explicitly allocates bounded regions and writes through tracked World operations. Safe spawn validates actual body clearance and known-solid support; prediction never overrides stored edits.

The heightfield currently has one Grass surface per column and Dirt below it. Caves, ores, biomes and world persistence remain planned. No texture, player-control or benchmark-fixture behavior changes in checkpoint 3.31.

## Verification

terrain_data is the twenty-first CTest case. It checks twelve fixed version-1 vectors, negative coordinates and integer extremes, output preservation, flat intervals, local bounds, seed variation, reversed chunk traversal and block layers. Assertions remain active in Release, and CTest applies a 30-second safety timeout.

Default reference values: H(0,0)=16 and H(-17,15)=18 for seed 1337 and height limits 8..20. These are correctness fixtures, not throughput measurements. Existing renderer captures remain historical controls; no new performance claim or capture series is required for this module.

## Finite regression fixture (checkpoint 3.32)

| Property | Default contract |
| --- | --- |
| Generated footprint | X/Z=-16..15, 32 × 32 columns. |
| Initial layers | Dirt at Y=0..H−1, Grass at H; height sampled once per local column for each requested chunk. |
| Known regions | X/Z=-1/0 and Y=0/1: eight entries, within WorldRegionLimit. |
| Known cell coordinates | X/Z=-32..31, Y=0..63; padding is known Air. |
| Reserved capacity | 64 chunks, 262,144 cells; not measured process memory. |
| Initial geometry | 15,826 occupied cells; 3,743 represented blocks; eight nonempty meshes. |
| Mesh totals | 4,480 faces; 8,960 triangles; 17,920 vertices; 26,880 indices. |
| Missing lower neighbor | 1,024 provisional bottom faces at Y=-1, under the existing extraction policy. |

createTerrainWorld(settings) returns unique_ptr<World> for a newly constructed scene. Invalid settings/layout or allocation failure return null; partial local data is released without clearing an existing World. The factory remains available for CPU regression tests. Normal gameplay now creates a TerrainStream.

Known Air above the surface provides full-body clearance even at H=31. Outside the allocated regions, queries retain RegionMissing. The finite fixture does not trigger loading. Closing/reopening reconstructs the configured terrain and loses unsaved edits.

## Safe spawn and reset

trySpawnTerrainPlayer(world,player) searches the stored footprint in deterministic center-out square rings, up to 1,024 columns. It scans each column from Y=63 downward; unknown data rejects the column. The first stored solid supplies a candidate top, not a regenerated height.

The candidate feet use Y=blockY+0.5. The full body must be known free, and a downward PlayerGroundProbe sweep must find Solid at zero travel. Only then is the proposed body committed. Invalid dimensions return InvalidBody; exhausted search returns NoSafePosition and preserves the body. The order is bounded and repeatable, without a Euclidean-nearest or cave-search guarantee.

The default spawn has global feet (0,16.5,0). R uses this same search on edited blocks, confirms body/camera together and clears physics/history on success. If necessary, R stages the original eight regions first, restoring cached edits and generating missing unedited regions. Failure preserves the current area and player pose. Towers, dug columns or missing headroom can change the selected candidate. The fixed demo separately retains its legacy reset pose and F8 fixture reconstruction.

## Application modes and tests

| Invocation | Scene |
| --- | --- |
| Debug/Release without arguments | Streaming procedural terrain. |
| mesh-demo without arguments | Original 1,055-block development arena with F5–F8 fixtures. |
| Any build with --benchmark | Selected static arena/islands8/islands64 fixture. |

Initial settings remain const TerrainSettings terrainSettings{} in main.cpp; edit/rebuild to change seed or limits. No --terrain/--seed flag is introduced. SceneSpace keeps its existing world/render translation.

terrain_scene_data is the twenty-second CTest case. It validates all known cells, outside availability, independent World ownership, analytic column surface counts, all CPU mesh slots, edited-world spawn, high headroom, missing regions, no-safe-position preservation, invalid input recovery and bounded work. Existing physics must ground and jump after a valid spawn. Assertions remain active in Release with a 30-second timeout.

## Benchmark compatibility control

| Capture | Result |
| --- | --- |
| Local directory | overview-1798055381461-0 |
| Scene / camera | islands_grid64_v1 / overview; static fixture, not generated terrain. |
| Build / window / framebuffer | Release / 960 × 540 / 960 × 540. |
| Settings | Requested swap 0; frustum off; host/GPU timing off. |
| Samples / sampled duration | 33,353 / 10.0001992 s. |
| Cadence | 3,335.23 FPS; mean 0.299829 ms; maximum 1.1991 ms. |
| Stable counters | 1,664 blocks; 193 draws; 6,912 triangles; four line vertices; 64 considered/submitted meshes, zero culled. |
| Report context | Format 4; completed; configure-time revision 2938852, dirty tree. |

Every raw interval, index and counter reconciles with the summary. Raw files remain local and in a private archival copy. This checkpoint-3.32 control is associated with accepted source [636b936](https://github.com/Vallemoss/voxel-lab/tree/636b936c060406411590ae74af3fb41f8de4c071), separately from the report's 2938852/dirty configure-time context. The report is not a binary fingerprint. It predates the chunk-generation refactor and is retained as historical compatibility evidence, not a measurement of generated terrain or a repeated speed comparison.

## Generation per chunk (checkpoint 3.33)

For each axis, globalBlock = globalChunk × ChunkSize + localBlock. Chunk (-1,1,0) therefore starts at global (-16,16,0). The generator validates the entire reconstructed chunk using int64_t before narrowing; valid local cells then fit the int coordinate domain. Candidate storage uses X + ChunkSize × (Z + ChunkSize × Y), matching the existing Chunk layout.

All 4,096 initial types are generated into a local candidate, then copied to output only on success. Air-only output is valid Ready data. The function has no World allocation or graphics dependency, and must not be used to bypass tracked writes on an edited World. TerrainScene requests the same footprint and applies generated solids to a fresh World; its Air cells already start empty. Vertical chunks may repeat height sampling at shared X/Z. No faster-generation claim is made.

terrain_chunk_data is the twenty-third case, covering signed/global mapping, vertical layers, fixed cells, reversed requests, interleaved seeds, domain limits and failure preservation. The previous sampler/scene tests retain their version-1 values and analytic geometry totals. TerrainAlgorithmVersion stays 1 because the generated content is unchanged.

## Full regions and the finite scene (checkpoint 3.34)

The region controller generates eight chunks per region, covering 32 × 32 × 32 cells. All chunks must succeed before the region becomes available. A cached region takes priority over fresh generation so that edits survive reactivation.

The finite regression fixture fills 32 × 32 columns across the origin and leaves its surrounding padding as known Air. A full region at (0, 0, 0) includes generated columns through X=31 and Z=31. This difference in coverage is intentional. The two paths share the same sampling rule and terrain version. See [World and Regions](https://github.com/Vallemoss/voxel-lab/wiki/World-and-Regions) for cache limits and discard rules.

## Future exploration: octave layering and volumetric terrain

Status: requested planning direction, not implemented or a fixed algorithm/library selection. The existing single-scale height rule remains the version-1 baseline. Bounded activation and edit preservation come before player-driven streaming; richer generation experiments can follow with isolated tests.

| Concept | Candidate role |
| --- | --- |
| Octaves | Combine noise at several spatial scales for broad terrain shape and finer variation. Applicable to either 2D or 3D noise. |
| 3D density/noise | Evaluate X/Y/Z to classify occupied and empty cells, supporting caves, arches and overhangs. |
| Hybrid generation | Keep a 2D surface for broad landforms and add bounded 3D carving or density modifiers. |

A heightfield H(x,z) gives one top per column. A density field D(x,y,z) can classify solid/empty at several heights; its bias, thresholds and masks must be designed to produce useful structures. Noise alone does not guarantee connected caves or a playable spawn. The scalar-field approach is described in [GPU Gems 3, chapter 1](https://developer.nvidia.com/gpugems/gpugems3/part-i-geometry/chapter-1-generating-complex-procedural-terrains-using-gpu). Voxel Lab can apply the classification to its existing full-cube block data and exposed-face pipeline on the CPU.

Octaves sum scaled noise contributions. Frequency controls spatial variation; amplitude controls strength. Lacunarity scales frequency between layers; gain/persistence scales amplitude. A teaching example uses relative frequencies 1/2/4 and amplitudes 1/0.5/0.25, not fixed production settings. Normalizing by total weight helps control the combined range before mapping to integer heights. See [The Book of Shaders: fBM](https://thebookofshaders.com/13/).

Implementation criteria: bounded octave count and useful scales relative to block resolution; combine noise before final integer-height quantization; deterministic seed/global coordinates; seam/order tests; explicit version/settings; retained version-1 fixtures; material/surface rules for cave roofs; safe spawn and connectivity tests. A naive 16-cubed volumetric evaluation visits 4,096 points per octave versus 256 column positions for 2D shaping. This point-count difference is not a measured time or FPS ratio. Generation occurs on initial load/rebuild requests, not automatically every rendered frame.

## Signed vertical streaming

Reaches profile 7 is the default for new games. Its terrain and edit domain is Y=-256..256, with sea reference at zero. The eight-region interactive window follows all three axes. Safe spawn searches the loaded vertical range. Reset and save restoration reconstruct the versioned origin window. Earlier profiles retain their fixed vertical window. Sea level is a reference and water simulation remains planned.

## Current surface generation

The default is now Wilds (profile 8), blending Plains and Highlands. Profiles 9 and 10 force each biome for fixtures. Grass and three dirt layers cover ordinary surface columns; stone appears below the soil and on steep highland slopes or localized outcrops. Six top cells are protected from generic cave carving except rare entrance candidates. Earlier profile IDs retain their sampling rules. [Current contracts and data](Caves-and-Biomes) supersede the historical status above.
