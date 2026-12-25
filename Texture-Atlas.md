# Texture atlas and tile continuity

The environment uses one padded atlas PNG per quality. Four active materials are uploaded to one OpenGL 2D texture array. Tile-edge corrections address artistic seams separately from the storage and submission change.

## Continuous artwork

The approved reference shapes and palette remain the basis. Only an outer band is corrected, measuring 1, 2 or 4 texels at Low, Medium or High. The central 76.5625% of every tile remains byte-identical. Matching opposing edges are checked in all 36 exports. Grass sides repeat horizontally, retain grass at the top and join the dirt top edge at the bottom. Vertical repetition of a complete grass side is intentionally unsupported.

The following High64 comparisons repeat each tile 3 by 3. Before is on the left and after is on the right. Rows show grass top, dirt and stone. Enlargement uses nearest sampling.

![Before and after tile-border correction](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/atlas-seam-comparison.png)

A single repeating tile still creates periodic motifs. Variants and larger-scale material variation remain future work. Different materials and face lighting can also produce intentional boundaries.

## Atlas contract

| Quality | Tile interior | Atlas PNG | Wrapped gutter |
|---|---:|---:|---:|
| Low, default | 16 × 16 | 80 × 60 | 2 texels |
| Medium | 32 × 32 | 144 × 108 | 2 texels |
| High | 64 × 64 | 272 × 204 | 2 texels |

Runtime files are `assets/textures/{low,medium,high}/atlas.png`. `atlas.json` records the row-major 4-column, 3-row layout. These atlas dimensions include padding and do not change texel density per block face.

| Row | Column 0 | Column 1 | Column 2 | Column 3 |
|---|---|---|---|---|
| 0 | Grass side | Grass top | Dirt | Stone |
| 1 | Sand | Gravel | Oak bark | Oak end |
| 2 | Leaves | Coal ore | Copper ore | Mossy stone |

Only row 0 is active in gameplay. The other eight tiles are prepared artwork. They do not add blocks, ores, trees or furniture to the simulation.

![High atlas at native resolution](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/atlas-layout-high.png)

Each GIMP XCF master and the pre-correction PNGs remain private under `art/earth-canopy-seamless/`. PNG export is lossless. Neither palette compression nor image rescaling is used during this border correction.

## GPU path

`voxel_atlas` decodes the atlas and extracts four tile interiors into bottom-first RGBA layers. The GPU receives a `GL_TEXTURE_2D_ARRAY` with nearest filtering, repeat wrapping and base level only. Equal-sized independent layers prevent sampling an adjacent atlas tile. [Khronos array-texture documentation](https://wikis.khronos.org/opengl/Array_Texture) describes this separation.

The shader selects the layer per face. Packed vertices remain four bytes, with UVs in bits 0–1, the compatibility stone bit in bit 2, normals in bits 3–5 and a four-value material field in bits 6–7. More active layers require a deliberate vertex-format revision.

The CPU retains three contiguous index groups for reference and meshing compatibility. The renderer submits all of a visible chunk's indices in one call. Geometry, world generation, saves, lighting and quality controls are unchanged.

## Validation and measurements

All 59 registered tests passed in Debug, Release, data-only and mesh-demo. The total includes 57 C++ tests and two Python suites. Debug and Release OpenGL probes loaded all three resolutions, checked four GPU layers and compared raw framebuffers. With identical corrected artwork, Low, Medium and High frames match the former multi-texture renderer byte for byte.

[Tile-edge validation](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/atlas-continuity.json) preserves all 36 checks. [Atlas round-trip checks](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/atlas-roundtrip.json) confirm every tile interior and wrapped gutter after reopening the three exported PNGs in GIMP. [Full capture samples and metadata](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/atlas-batching.json) preserve six runs, with seven modes and 240 measured frames per mode per run.

Release, RTX 2060, fixed hidden 960 × 540, Low16, frontier profile 6, seed 1337 and requested swap interval 0. Before and after use the same corrected art. The former executable was compiled at 46a7dc2 and runs against a private overridden asset fixture. Its embedded clean flag describes the compiled source, not that asset override. Three alternating pairs were captured first. After a README-only amendment, the final clean executable was rebuilt and its three after runs repeated. The retained before runs are from the alternating series.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/atlas-draws-dark.svg">
<img alt="Draw calls decrease from 66 to 30 with effects off and from 67 to 31 with noon effects" src="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/atlas-draws-light.svg">
</picture>

| Mode | Draws, before → after | Triangles, both | Host submit ms, before → after | GPU ms, before → after | Synchronous frame ms, before → after |
|---|---:|---:|---:|---:|---:|
| Effects off | 66 → 30 | 36868 | 0.05405 → 0.03560 | 0.028672 → 0.027776 | 0.46985 → 0.45230 |
| Noon effects | 67 → 31 | 36869 | 0.06915 → 0.03985 | 0.058880 → 0.059392 | 0.58500 → 0.49780 |

Medians pool 720 intervals per displayed mode and renderer. Both paths represent 14,288 blocks in this view. The draw reduction is deterministic for this fixture. Thirty visible terrain chunks require 30 draws, with one additional sky draw in the noon mode. Thirty visible terrain chunks require 30 draws, with one additional sky draw in the noon mode. Host submission decreases in these captures. GPU time is close and does not establish a general rendering speedup. The synchronous GPU-query protocol includes waiting and is separate from interactive FPS or whole-game performance.

Final source [5bc20ed](https://github.com/Vallemoss/voxel-lab/tree/5bc20eda6ec85646f2636bef8d50047bde0f614d), with clean metadata in all three final captures. No Minecraft comparison has been performed.

![Corrected High64 artwork in the frontier scene, effects off](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/atlas-frontier-high.png)

Run `.\build\release\voxel.exe --world frontier --textures high` from the project root. F5 disables optional effects for raw-art inspection. Low remains the default.
