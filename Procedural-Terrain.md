# Procedural Terrain

## Implementation status

Checkpoint 3.31 provides a deterministic CPU sampler. It calculates column heights and initial Grass/Dirt/Air types without allocating regions, building meshes or modifying the stored World. The application still displays the test arena. Runtime terrain construction, rendering and safe player spawn are planned for checkpoint 3.32.

Source baseline: [checkpoint 3.31, 2938852](https://github.com/Vallemoss/voxel-lab/tree/2938852bca6fb8bc26622101f7631918072d19e0).

## Configuration and API

| Item | Contract |
| --- | --- |
| TerrainAlgorithmVersion | 1; identifies the sampling rule, not a save-file format. |
| TerrainSettings::seed | uint32_t; default 1337. |
| minimumSurfaceY / maximumSurfaceY | Defaults 8/20; valid when 0 ≤ minimum ≤ maximum ≤ 31. |
| TerrainLatticeSpacing | 16; generation-grid spacing, independent of chunk addressing. |
| sampleTerrainHeight(settings,x,z,height) | Global integer X/Z; returns a bounded integer height on success. |
| sampleTerrainBlock(settings,position,type) | Predicts Grass at H, Dirt from Y=0 through H−1, and Air below zero or above H. |
| Invalid settings | Return false and preserve the output argument. |
| Equal height limits | Produce a flat surface. |
| State and dependencies | No World allocation, mutable random state, clock input or graphics dependency. |

The same algorithm version, seed, settings and coordinates reproduce the same data regardless of request or chunk-generation order. Different seeds can coincide at some integer heights. Persisting worlds will require retaining the generation version and settings alongside the seed; persistence is not implemented yet.

## Sampling rule

Floor-style division selects the generation-grid cell and a nonnegative local coordinate for each global axis. Four deterministic corner values in 0..255 are combined with cubic interpolation weights. With spacing 16, weights are scaled by 4096; local position p uses p²(48−2p). int64_t intermediates combine the corners, and one final integer division defines rounding for version 1.

The fixed corner-value mixer uses uint32_t modular arithmetic. Its constants and operation order are part of the versioned rule. Grid spacing and arithmetic limits must be reviewed together when changing the algorithm. This is value noise with interpolated scalar values, rather than classic Perlin gradient noise.

## Stored World boundary

The sampler describes initial content. It does not read edits, imply that a region exists, or override RegionMissing. queryBlock remains authoritative for loaded data, collision and editing. Future construction must explicitly allocate bounded regions and write through tracked World operations; safe spawn must validate the actual stored body volume and known-solid support.

The heightfield currently has one Grass surface per column and Dirt below it. Caves, ores, biomes, streaming and world persistence remain planned. No texture, player-control or benchmark-fixture behavior changes in checkpoint 3.31.

## Verification

terrain_data is the twenty-first CTest case. It checks twelve fixed version-1 vectors, negative coordinates and integer extremes, output preservation, flat intervals, local bounds, seed variation, reversed chunk traversal and block layers. Assertions remain active in Release, and CTest applies a 30-second safety timeout.

Default reference values: H(0,0)=16 and H(-17,15)=18 for seed 1337 and height limits 8..20. These are correctness fixtures, not throughput measurements. Existing renderer captures remain historical controls; no new performance claim or capture series is required for this module.
