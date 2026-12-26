# Voxel Lab Wiki

Official documentation for the Voxel Lab project.

This wiki contains the detailed technical documentation for Voxel Lab, a C++ voxel-game study project. The repository README provides a short introduction and quick start.

## Current documentation baseline

Checkpoints 3.129–3.138 add the approved [fantasy hotbar, animated held/placed torches and occluded local lighting](Hotbar-and-Torches). The [runtime attribution and sprint baseline](Runtime-Performance-and-Movement) and [streaming contracts](Streaming-Stability) remain covered by regression tests. Earlier pages retain historical captures.

Source at migration: [checkpoint 3.21, 1556a31](https://github.com/Vallemoss/voxel-lab/tree/1556a314e637800a48b7e2e29e5444f4b63beac9). Future pages may evolve separately from the game code; the source commit identifies this starting point.

Current project baseline: checkpoint 3.144, with a [40% responsive hotbar and one selected-slot pointer](Hotbar-and-Torches#3144---responsive-hotbar-and-one-selection-pointer). [Measured lighting acceptance](Hotbar-and-Torches#3143---measured-acceptance-and-remaining-synchronous-cost) retains the synchronous-update limitation; the [reference study](Worldgen-Reference-Study#comparison-and-engineering-review-2026-12-26) informs the provisional next stages.

The hotbar now uses the [original approved concept extracted as PNG](Hotbar-and-Torches#concept-faithful-hotbar-correction), preserving its frame and icon artwork.

The current environment artwork uses reference-derived GIMP textures in 16/32/64px, with [continuous tile borders and atlas batching](Texture-Atlas).

## Documentation

| Page | Contents |
| --- | --- |
| [Getting Started](https://github.com/Vallemoss/voxel-lab/wiki/Getting-Started) | Install dependencies, configure CMake, build, run and set up IntelliSense. |
| [Hotbar and torches](Hotbar-and-Torches) | Creative palette, native HUD art, torch states, animation and bounded occluded lighting. |
| [Wide worlds](Wide-Worlds) | Visual radius, vertical streaming, LOD, fog and measured costs. |
| [Geography and habitats](Geography-and-Habitats) | Planned real landforms, biome controls and habitat-aware fantasy fauna. |
| [Architecture](https://github.com/Vallemoss/voxel-lab/wiki/Architecture) | Source tree, module boundaries and technical direction. |
| [World and Regions](https://github.com/Vallemoss/voxel-lab/wiki/World-and-Regions) | Known/missing data, signed coordinates, storage and mutation contracts. |
| [Procedural Terrain](https://github.com/Vallemoss/voxel-lab/wiki/Procedural-Terrain) | Whole-chunk sampling, region streaming, safe spawn and planned octave/3D-density experiments. |
| [Player and Collision](https://github.com/Vallemoss/voxel-lab/wiki/Player-and-Collision) | Body authority, fixed-tick physics, safe interpolation, matching visual rays and placement/reset contracts. |
| [Rendering](https://github.com/Vallemoss/voxel-lab/wiki/Rendering) | CPU surfaces, textured meshes, tight geometry bounds, synchronization and selection visuals. |
| [Controls and Editing](https://github.com/Vallemoss/voxel-lab/wiki/Controls-and-Editing) | Camera controls, break/place rules and useful settings. |
| [Testing](https://github.com/Vallemoss/voxel-lab/wiki/Testing) | Data tests and current interactive acceptance checks. |
| [Art Direction and Assets](https://github.com/Vallemoss/voxel-lab/wiki/Art-Direction-and-Assets) | Visual commitments, texture quality tiers and asset workflow. |
| [Roadmap](https://github.com/Vallemoss/voxel-lab/wiki/Roadmap) | Completed features and planned work. |
| [World generation reference study](Worldgen-Reference-Study) | Screenshot scope, public engine evidence and engineering priorities. |
| [Performance Diagnostics](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics) | Interactive cadence, controlled capture commands, raw CSVs and measurement scopes. |
| [Benchmark History](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History) | Comparison charts, latest results and links to preserved historical observations. |
| [Benchmark Environment](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Environment) | Reference hardware, driver, sources and unrecorded settings. |
| [Learning Log](https://github.com/Vallemoss/voxel-lab/wiki/Learning-Log) | Concepts learned while developing the project. |

## Code, license and notices

- [Source repository](https://github.com/Vallemoss/voxel-lab)
- [Project license](https://github.com/Vallemoss/voxel-lab/blob/main/LICENSE)
- [Third-party notices](https://github.com/Vallemoss/voxel-lab/blob/main/THIRD_PARTY_NOTICES.md)

Original project material, including this documentation, is source-available under the project license. Third-party notices retain their own terms. Editable art masters and personal checkpoint guides remain outside this public wiki.

[Surface materials and fluids](Surface-Materials-and-Fluids) provides the native atlas decisions, runtime controls, validated images, clean GPU comparisons and terrain coverage audit.
