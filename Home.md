# Voxel Lab Wiki

Official documentation for the Voxel Lab project.

This wiki contains the detailed technical documentation for Voxel Lab, a C++ voxel-game study project. The repository README provides a short introduction and quick start.

## Current documentation baseline

The current documentation covers checkpoint 3.32: a finite seeded terrain World, textured chunk meshes and safe player spawn/reset against stored blocks. The suite contains twenty-two CPU tests. Normal gameplay uses the generated terrain; the development demo and static benchmark fixtures retain their original scenes. A reconciled islands64 capture checks benchmark compatibility, not generated-terrain performance. Streaming and persistence remain planned.

Source at migration: [checkpoint 3.21, 1556a31](https://github.com/Vallemoss/voxel-lab/tree/1556a314e637800a48b7e2e29e5444f4b63beac9). Future pages may evolve separately from the game code; the source commit identifies this starting point.

Current code baseline: [checkpoint 3.32, 636b936](https://github.com/Vallemoss/voxel-lab/tree/636b936c060406411590ae74af3fb41f8de4c071).

## Documentation

| Page | Contents |
| --- | --- |
| [Getting Started](https://github.com/Vallemoss/voxel-lab/wiki/Getting-Started) | Install dependencies, configure CMake, build, run and set up IntelliSense. |
| [Architecture](https://github.com/Vallemoss/voxel-lab/wiki/Architecture) | Source tree, module boundaries and technical direction. |
| [World and Regions](https://github.com/Vallemoss/voxel-lab/wiki/World-and-Regions) | Known/missing data, signed coordinates, storage and mutation contracts. |
| [Procedural Terrain](https://github.com/Vallemoss/voxel-lab/wiki/Procedural-Terrain) | Seeded sampling, finite World construction, mesh totals and safe spawn against stored blocks. |
| [Player and Collision](https://github.com/Vallemoss/voxel-lab/wiki/Player-and-Collision) | Body authority, fixed-tick physics, safe interpolation, matching visual rays and placement/reset contracts. |
| [Rendering](https://github.com/Vallemoss/voxel-lab/wiki/Rendering) | CPU surfaces, textured meshes, tight geometry bounds, synchronization and selection visuals. |
| [Controls and Editing](https://github.com/Vallemoss/voxel-lab/wiki/Controls-and-Editing) | Camera controls, break/place rules and useful settings. |
| [Testing](https://github.com/Vallemoss/voxel-lab/wiki/Testing) | Data tests and current interactive acceptance checks. |
| [Art Direction and Assets](https://github.com/Vallemoss/voxel-lab/wiki/Art-Direction-and-Assets) | Visual commitments, native 64 × 64 textures and asset workflow. |
| [Roadmap](https://github.com/Vallemoss/voxel-lab/wiki/Roadmap) | Completed features and planned work. |
| [Performance Diagnostics](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics) | Interactive cadence, controlled capture commands, raw CSVs and measurement scopes. |
| [Benchmark History](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History) | Comparison charts, latest results and links to preserved historical observations. |
| [Benchmark Environment](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Environment) | Reference hardware, driver, sources and unrecorded settings. |
| [Learning Log](https://github.com/Vallemoss/voxel-lab/wiki/Learning-Log) | Concepts learned while developing the project. |

## Code, license and notices

- [Source repository](https://github.com/Vallemoss/voxel-lab)
- [Project license](https://github.com/Vallemoss/voxel-lab/blob/main/LICENSE)
- [Third-party notices](https://github.com/Vallemoss/voxel-lab/blob/main/THIRD_PARTY_NOTICES.md)

Original project material, including this documentation, is source-available under the project license. Third-party notices retain their own terms. Editable art masters and personal checkpoint guides remain outside this public wiki.
