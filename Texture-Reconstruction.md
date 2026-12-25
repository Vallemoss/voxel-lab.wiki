# Reference-faithful texture reconstruction

This page records the reference-recovery stage. The current exports additionally use [border corrections and atlas packaging](Texture-Atlas). Original sample-identity checks below apply to the preserved pre-correction masters.

The approved ImageGen concept is the source of the block texture artwork. The previous manually redrawn pixel maps are superseded. The recovery uses the same original shapes and colors, without a replacement palette.

## Source and export

The original sheet measures 1448 by 1086 pixels. Its twelve swatches do not form a uniform 16px source grid, and their bounds are slightly rectangular. Each texture interior is cropped in GIMP, excluding the presentation frame and labels. The unscaled crop is preserved as an exact source master. Each square target is then sampled directly from that crop with interpolation NONE.

| Environment quality | Exact dimensions | Command |
|---|---:|---|
| Low, default | 16 by 16 | --textures low |
| Medium | 32 by 32 | --textures medium |
| High, closest to the concept | 64 by 64 | --textures high |

Every resolution is derived independently from the original crop. No tier is enlarged from Low. A smaller grid necessarily discards information, so pixel identity with the larger reference cannot be promised. The 64px rendition preserves the most detail.

PNG compression is lossless. Export disables palette optimization and retains the color profile. Reopening all 36 PNGs in GIMP reproduced the export pixels exactly. Every target pixel also matched its corresponding nearest source sample. Native-size XCF files, exact-crop XCF masters, the original reference and the reconstruction script remain private under art/earth-canopy-reference.

## Run and compare

From PowerShell in the repository root, run the following command.

    .\build\release\voxel.exe --world frontier --textures high

Medium and Low use the same option with medium or low. The setting selects environment textures and does not alter world generation, saves, UV coordinates or geometry. The character/equipment/tool policy remains 32/64/128 and those assets are planned separately.

F5 disables optional lighting, sky and fog for an albedo comparison. Active lighting intentionally changes how texture colors appear in the world. Nearest filtering keeps individual texels sharp. The existing fixed render-benchmark mode retains Low and rejects an explicit texture override. The texture-review probe validates each tier separately.

## Validation

All 58 registered tests passed in Debug, Release, data-only and mesh-demo. Debug and Release OpenGL reviews loaded 16, 32 and 64px images into the GPU and confirmed their dimensions. The reference recovery includes grass top, grass side, dirt, stone, sand, gravel, oak bark, oak end, leaves, coal ore, copper ore and mossy stone. Prepared future assets do not imply implemented gameplay.

[Recovery validation data](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/texture-reference-recovery.json) record the source revision, crop bounds and exact sample/PNG checks. The following captures use one fixed 960 by 540 camera with effects disabled.

### Low

![Reference-derived Low](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/texture-reference-low.png)

### Medium

![Reference-derived Medium](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/texture-reference-medium.png)

### High

![Reference-derived High](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/texture-reference-high.png)

Validated source revision: [46a7dc2](https://github.com/Vallemoss/voxel-lab/tree/46a7dc245c3d1df0220d8aa2469091b5a92d832e).
