# World generation

Run from the project root with a normal game build. Each profile has a fixed generation rule. Use the same name and seed to repeat the initial landscape. Edits are session-local. The lower and upper height bounds are generator parameters, independent of the 64 by 64 active footprint. All samples use signed global coordinates.

| Profile | Version | Seed 1337 example |
|---|---:|---|
| Classic | 1 | `voxel.exe --world classic --seed 1337` |
| Uplands | 2 | `voxel.exe --world uplands --seed 1337` |
| Strata | 3 | `voxel.exe --world strata --seed 1337` |
| Hollows | 4 | `voxel.exe --world hollows --seed 1337` |

## Measurements

Run `cmake --build build/release --target terrain_benchmark` followed by `.\build\release\terrain_benchmark.exe`. These are median milliseconds per 64 chunks on the [reference PC](Benchmark-Environment). One warm-up round precedes nine timed rounds in rotating profile order. X/Z cover -32..31 and Y covers 0..63. Generation times include filling preallocated chunks. The separate CPU mesh interval includes building and destroying meshes from populated regions. Neither includes OpenGL, cache eviction or presentation. The cell checksum detects fixture drift. It is not a save format. Compare speed only for the same profile and workload.

| Checkpoint | Profile | Blocks | Faces | Generation ms | Mesh ms | Data |
|---|---|---:|---:|---:|---:|---|
| 3.53 | uplands | 69,191 | 13,904 | 2.5445 | 1.8796 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-53.json) |
| 3.53 | classic | 64,659 | 13,708 | 0.4273 | 1.7911 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-53.json) |
| 3.54 | uplands | 69,191 | 13,904 | 2.8831 | 1.9822 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-54.json) |
| 3.54 | strata | 69,191 | 13,904 | 2.8762 | 2.0212 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-54.json) |
| 3.54 | classic | 64,659 | 13,708 | 0.7184 | 1.9576 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-54.json) |
| 3.55 | uplands | 69,191 | 13,904 | 2.9669 | 2.0471 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-55.json) |
| 3.55 | strata | 69,191 | 13,904 | 2.9652 | 2.0186 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-55.json) |
| 3.55 | hollows | 58,521 | 18,134 | 6.5607 | 2.3381 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-55.json) |
| 3.55 | classic | 64,659 | 13,708 | 0.9350 | 1.8571 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-55.json) |
| 3.56 | uplands | 69,191 | 13,904 | 1.3448 | 2.3048 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-56.json) |
| 3.56 | strata | 69,191 | 13,904 | 1.4482 | 2.0973 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-56.json) |
| 3.56 | hollows | 58,521 | 18,134 | 2.1573 | 2.6269 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-56.json) |
| 3.56 | classic | 64,659 | 13,708 | 0.3350 | 2.2679 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-56.json) |
| 3.57 | uplands | 69,191 | 13,904 | 1.2919 | 1.9966 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-57.json) |
| 3.57 | strata | 69,191 | 13,904 | 1.3025 | 2.1133 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-57.json) |
| 3.57 | hollows | 58,521 | 18,134 | 2.0714 | 2.4542 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-57.json) |
| 3.57 | classic | 64,659 | 13,708 | 0.3175 | 2.0142 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-57.json) |

## Design and verification

### 3.53 - Add seeded multi-octave uplands and a headless terrain benchmark

Uplands blends value noise at spacings 64, 32, 16 and 8 with integer weights 6, 4, 2 and 1. The second layer is folded around its midpoint to form ridges. Sampling uses floor division at negative coordinates and integer interpolation. The 4 to 30 envelope is independent of the classic 8 to 20 range. Tests cover seed parsing, invalid ranges, signed boundaries, deterministic chunk samples and a supported spawn. World flags are unavailable in fixed benchmark and mesh-demo modes.

### 3.54 - Add editable slate layers and a packed material flag

Strata keeps the uplands height function. The grass cap covers two dirt cells and a slate foundation. A single opaque-cube predicate controls ray selection, editing and face extraction. The new material shares a draw range with dirt. A single spare bit in the four-byte GPU vertex selects blue-gray bands in the fragment shader. Tests drill through the column, place slate, check packed attributes and compare GPU readbacks for dirt, slate and the restored scene.

### 3.55 - Carve seeded caves and overhangs into layered terrain

Hollows samples a seeded volume field on a 12 by 7 by 12 lattice and interpolates cubic weights using integers. The threshold removes cells inside the height envelope, including surface openings and roofs. Three basal cells and a seven by seven column around the spawn remain solid. This is an explicit initial spawn constraint. Tests verify underground air reachable from the surface with two-cell clearance, overhangs, signed boundaries, independent seeds and safe spawning. The camera image is a real 960 by 540 OpenGL capture. Height sampling returns the uncarved envelope. Ground and collisions query the stored world. The versioned profile is experimental. There are no biomes, water, ores or persistent saves yet.

![Hollows in the OpenGL test scene](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/world-55.png)

### 3.56 - Reuse cave lattice planes and skip empty vertical chunks

A column keeps its two adjacent cave planes until its Y lattice interval changes. The point sampler remains an independent reference for batched output. Bounds validation precedes the empty-chunk exit. Tests cover signed coordinates, extreme horizontal integers, seeds, all profiles, chunk boundaries and clearing previously occupied output. Alternating six runs of each executable, with nine timed rounds per profile per run, produced these generation medians for the same 64 chunks. classic 0.9367 to 0.3208 ms; uplands 2.9902 to 1.3283 ms; strata 3.0130 to 1.3478 ms; hollows 6.7957 to 2.1479 ms. All cell checksums, block totals and face totals match. The full 960 by 540 GPU readback is byte-identical. These host measurements do not establish an FPS gain or a comparison with Minecraft.

### 3.57 - Validate diagonal exploration and enable the hollows landscape

The default world now uses seed 1337 and generator profile 4. Launch with --world classic to reproduce the earlier terrain. The fixed aerial survey is selected through exploration_benchmark --scenario hollows. Each of 5,760 positions is derived from its sample index, independent of presentation rate. CSV rows now include Z, region Z and submitted indices. The capture verifier checks the entire path, matching X/Z region centers and the return to the origin. CPU tests repeat the route and verify edit restoration and bounded region caching. The interactive game still uses collision, gravity and jumping. The survey is a separate diagnostic. Water, biomes, ores, NPCs, combat and disk saves remain future features. The active world is still a bounded moving window. No controlled Minecraft Java comparison has been performed. Three hidden 960 by 540 Release captures without VSync passed for each of hollows and classic hills. Reports record the committed revision and clean source tree. Raw frame intervals, submitted indices, memory samples and nested loading scopes are recorded locally under benchmark-results. The archived JSON includes reconciled statistics and transition evidence. The new route is a fixed aerial survey at feet Y=34 along X=Z from 0 to 144 and back, with eight diagonal region transitions and two retained edits. It measures streaming and rendering. The hills route continues to test physical walking and jumping. These workloads do not establish a speedup over each other.

![Paired terrain generation timings](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/terrain-generation-3-56.svg)

## Versioned surface biomes

New worlds default to wilds (profile 8), blending Plains and Highlands. --world plains (9) and --world highlands (10) provide forced-biome fixtures. --world reaches preserves profile 7. The new density contract protects six surface cells from cave noise except rare entrance candidates; three dirt cells separate grass from deep stone. Rocky exposure is confined to highland slopes and outcrop shapes. Sea reference remains Y=0; water and vegetation entities are not implemented. Profiles remain encoded in saves, so old worlds retain their original generation rules.

## Landscape material revision

New profile IDs 11 (natural), 12 (plains-v2) and 13 (highlands-v2) connect the continentalness, erosion, ridge and river-distance fields to terrain. New unsaved sessions default to natural. Previous profile IDs 1-10 retain their generation rules. Foothills retain grass and three soil cells; coherent altitude/slope exposure gradually introduces smooth Stone on peaks and steep walls. Beaches and submerged beds use Sand. Sea-level water and rare deep cave lava are stored as fluid cells; the dedicated fluid presentation stage follows. Fluids are not solid collision or ray targets. These profiles provide static bodies, not a fluid simulation or watershed solver.
