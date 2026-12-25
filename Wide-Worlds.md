# Wide worlds, vertical range and horizon

This series separates the bounded interactive voxel window from distant visual terrain. View distance is a horizontal radius in 16-block chunks. Distant surfaces are simplified views of the deterministic generator. They do not simulate entities or replace nearby editable voxel meshes.

## 3.79 — Define bounded view distance and signed world-height contracts

Defines a 12–32 chunk horizontal visual radius, default 12, and an inclusive block-height domain from Y=-256 through Y=+256 with sea reference Y=0. These contracts do not allocate the full distant volume. The [geography and habitat catalog](Geography-and-Habitats) records real landforms, biome controls and habitat-aware fantasy fauna for later entity work. Rendering and vertical generation follow in subsequent checkpoints.

All 60 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [2d8234b](https://github.com/Vallemoss/voxel-lab/tree/2d8234badf2969ff50014fc0940f927612bbde1b).

## 3.80 — Add versioned signed-elevation terrain and underground sampling

Adds the opt-in reaches generator profile 7, with broad continental relief above and below sea reference Y=0. Generation supports the inclusive -256..256 domain, three basal support cells and correctly floor-divided negative cave coordinates. Point, column and chunk sampling agree at negative and positive boundaries. Earlier profiles keep their sampling rules and checksums. Playable vertical streaming and save support follow next.

All 61 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [415c408](https://github.com/Vallemoss/voxel-lab/tree/415c4081333ab3c57127c5e7b952274be0aefb5c).
