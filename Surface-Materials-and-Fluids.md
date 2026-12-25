# Surface materials, vegetation and liquids

The approved first smooth Stone is the active material. The second Stone concept remains private and unused. Original grass, dirt and old stone artwork remain unchanged; the former stone now represents Cobblestone. Native Low/Medium/High environment textures are 16/32/64 pixels. Editable references, reconstruction scripts and XCF masters remain under ignored art/earth-canopy-surface.

## Runtime controls and scope

| Control | Result |
| --- | --- |
| --world natural | Default mixed landforms, soil, coast substrate and static water |
| --world plains-v2 | Controlled lowland profile |
| --world highlands-v2 | Controlled highland profile |
| --texture-quality low/medium/high | Independent native texture density |
| F2 | Volumetric plants, off, flat plants |
| 4 / 5 / 6 / 7 / 8 | Cobblestone / Oak Planks / Oak Log / Sand / Gravel |
| P | Convert one collected Oak Log into four Oak Planks |

Short grass, two-block tall grass and three flowers use deterministic supported placement and shared instanced models. Volumetric mode uses native pixel-run relief boxes; flat mode uses crossed alpha-cutout cards. Geometry is shared across texture tiers. Plant placement remains decorative. Sparse support is preloaded to 104 blocks, visible to 96 blocks and faded over 80-96 blocks. Volumetric models transition to flat cards over 24-32 blocks; see Streaming-Stability for current coverage and measurements. Drops and processing use a session-local inventory; creative placement remains unlimited.

Water/lava surface and vertical-flow sequences each contain eight native frames. Lava writes depth and remains emissive. Water blends after opaque geometry, with depth testing and no depth writes. Waterfall impact foam and horizontal ripples use separate transparent eight-frame sequences and at most 64 markers. Fluid chunks sort from far to near; intersecting transparency within a chunk is not fully sorted.

Static fluid cells and presentation are implemented. Fluid propagation, swimming, buoyancy, damage, dynamic lighting emission, spray simulation, hydrological routing and aquifers are not implemented. A noise-contour lowland is a drainage candidate rather than a complete river network. Previous generator IDs 1-10 retain their original rules.

## Historical controlled GPU comparison

Three clean Release repetitions use an identical flat Reaches fixture with water, lava, a waterfall, supported plants and material samples. Each of nine tier/mode pairs warms up for 32 frames and measures 96. GPU queries serialize readback; these are component timings, not gameplay FPS or a Minecraft comparison. Host time excludes query waiting. Lower elapsed time is better.

| Texture tier | Vegetation | GPU median ms | Host median ms | Draws | Submitted triangles | Plants |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| low | off | 0.0555 | 0.0872 | 48 | 36739 | 0 |
| low | flat | 0.0569 | 0.0798 | 53 | 37219 | 104 |
| low | volumetric | 0.0699 | 0.0836 | 53 | 99259 | 104 |
| medium | off | 0.0564 | 0.0755 | 48 | 36739 | 0 |
| medium | flat | 0.0573 | 0.0784 | 53 | 37219 | 104 |
| medium | volumetric | 0.0703 | 0.0788 | 53 | 99259 | 104 |
| high | off | 0.0574 | 0.0753 | 48 | 36739 | 0 |
| high | flat | 0.0589 | 0.0781 | 53 | 37219 | 104 |
| high | volumetric | 0.0716 | 0.0786 | 53 | 99259 | 104 |

[Raw timing records](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/surface-features-3-108.json). Captures record the source revision, clean state, build, renderer, resolution and timing scope. The automated probe also checks distinct material codes, animation changes, all texture tiers, flat/volumetric image differences and a single detected waterfall impact.

![Surface fixture GPU comparison](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/surface-3-108-gpu.svg)

## Surface coverage audit

The 2,048 by 2,048 block extent is sampled on an inclusive 16-block lattice for three seeds. Counts classify upper-envelope substrate; water columns have terrain below sea level. They do not measure full 3D cave volume. These fixtures verify soil/rock/coast balance without a universal target percentage for every biome or seed.

| Profile | Seed | Grass % | Stone % | Sand % | Water columns % | Height range |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| natural | 1337 | 63.2 | 13.4 | 23.4 | 16.9 | -22 to 113 |
| natural | 42 | 76.5 | 5.8 | 17.7 | 11.9 | -9 to 107 |
| natural | 2026 | 66.5 | 4.9 | 28.6 | 19.1 | -18 to 114 |
| plains-v2 | 1337 | 36.0 | 0.0 | 64.0 | 44.9 | -27 to 10 |
| plains-v2 | 42 | 44.5 | 0.0 | 55.5 | 33.4 | -15 to 11 |
| plains-v2 | 2026 | 40.1 | 0.0 | 59.9 | 36.1 | -18 to 8 |
| highlands-v2 | 1337 | 74.5 | 25.5 | 0.0 | 0.0 | 18 to 116 |
| highlands-v2 | 42 | 75.3 | 24.7 | 0.0 | 0.0 | 32 to 117 |
| highlands-v2 | 2026 | 77.2 | 22.8 | 0.0 | 0.0 | 23 to 114 |

[Raw coverage and CPU sampling records](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/surface-coverage-3-108.json). Sampling elapsed time includes material and slope queries; it is not chunk-generation time.

## Regression and provenance

The subsystem suites cover chunk/region seams, negative coordinates, cached versus uncached equivalence, soil depth, fluid contacts, native material IDs, drops, processing, plant support, effect detection and safe dry spawn. OpenGL probes verify rapid digging, retained vertical edits, Stone continuity at multiple depths and the real shaft opening. Exact visual geometry spans the full signed vertical domain inside a bounded horizontal footprint. Distant height fields remain simplified surface views.

See [worldgen reference study](Worldgen-Reference-Study) for the Minecraft/Hytale investigation and [caves and biomes](Caves-and-Biomes) for the separately measured exact-column cache improvement.

## Validated runtime images

These images use the fixed material/effect fixture from the first clean capture. They demonstrate presentation and do not represent the natural terrain distribution.

![Low 16px with volumetric vegetation](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/surface-3-108-low-2.png)

![High 64px with the same volumetric models](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/surface-3-108-high-2.png)

![Low 16px with flat vegetation](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/surface-3-108-low-1.png)

[Automated acceptance report](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/acceptance-3-108.json) records successful CPU, graphics, liquid/plant, rapid-edit, cave, horizon and vertical-material checks against the same clean source revision.

## Command-line compatibility fix

The texture-quality spelling documented on this page is accepted alongside the original --textures option. Main now prints expanded startup help and points invalid commands to --help. The additional regression covers every quality, both names, the exact natural-world command, malformed values, missing values, mixed duplicates and fixed-benchmark restrictions. All 11 suites passed in Debug and Release. Both Release launch spellings stayed running for six seconds and were then stopped by the test harness; these were startup checks, not performance captures. Source [5d88716](https://github.com/Vallemoss/voxel-lab/tree/5d8871628118cc88850de1debe709b33d48fc2ca).
