# Voxel Lab Wiki

Official documentation for Voxel Lab project.

This wiki contains the detailed technical documentation for Voxel Lab, a C++ voxel-game study project. The repository README provides a short introduction and quick start.

## Current documentation baseline

The current documentation covers checkpoint 3.24: fixed-tick gravity, known-solid ground contact, jumping, horizontal walking, a 32 × 32 test arena and back-face culling. Thirteen independent CPU tests and interactive acceptance checks passed. Visual interpolation, step/slope handling, procedural terrain and persistence remain separate milestones.

Source at migration: [checkpoint 3.21, 1556a31](https://github.com/Vallemoss/voxel-lab/tree/1556a314e637800a48b7e2e29e5444f4b63beac9). Future pages may evolve separately from the game code; the source commit identifies this starting point.

Current code baseline: [checkpoint 3.24, 1c2ff90](https://github.com/Vallemoss/voxel-lab/tree/1c2ff9034855a2d9c2e4a3e7005823a358b3187f).

## Documentation

| Page | Contents |
| --- | --- |
| [Getting Started](https://github.com/Vallemoss/voxel-lab/wiki/Getting-Started) | Install dependencies, configure CMake, build, run and set up IntelliSense. |
| [Architecture](https://github.com/Vallemoss/voxel-lab/wiki/Architecture) | Source tree, module boundaries and technical direction. |
| [World and Regions](https://github.com/Vallemoss/voxel-lab/wiki/World-and-Regions) | Known/missing data, signed coordinates, storage and mutation contracts. |
| [Player and Collision](https://github.com/Vallemoss/voxel-lab/wiki/Player-and-Collision) | Body dimensions, swept collision, fixed-tick gravity, ground contact, jumping and safe placement/reset. |
| [Rendering](https://github.com/Vallemoss/voxel-lab/wiki/Rendering) | CPU surfaces, textured meshes, synchronization and selection visuals. |
| [Controls and Editing](https://github.com/Vallemoss/voxel-lab/wiki/Controls-and-Editing) | Camera controls, break/place rules and useful settings. |
| [Testing](https://github.com/Vallemoss/voxel-lab/wiki/Testing) | Data tests and current interactive acceptance checks. |
| [Art Direction and Assets](https://github.com/Vallemoss/voxel-lab/wiki/Art-Direction-and-Assets) | Visual commitments, native 64 × 64 textures and asset workflow. |
| [Roadmap](https://github.com/Vallemoss/voxel-lab/wiki/Roadmap) | Completed features and planned work. |
| [Performance Diagnostics](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics) | What the counters and timing intervals measure. |
| [Benchmark History](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History) | Raw checkpoint observations and measurement limitations. |
| [Learning Log](https://github.com/Vallemoss/voxel-lab/wiki/Learning-Log) | Concepts learned while developing the project. |

## Code, license and notices

- [Source repository](https://github.com/Vallemoss/voxel-lab)
- [Project license](https://github.com/Vallemoss/voxel-lab/blob/main/LICENSE)
- [Third-party notices](https://github.com/Vallemoss/voxel-lab/blob/main/THIRD_PARTY_NOTICES.md)

Original project material, including this documentation, is source-available under the project license. Third-party notices retain their own terms. Editable art masters and personal checkpoint guides remain outside this public wiki.
