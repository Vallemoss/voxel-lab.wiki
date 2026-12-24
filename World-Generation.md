# World generation

Run from the project root with a normal game build. Each profile has a fixed generation rule. Use the same name and seed to repeat the initial landscape. Edits are session-local. The lower and upper height bounds are generator parameters, independent of the 64 by 64 active footprint. All samples use signed global coordinates.

| Profile | Version | Seed 1337 example |
|---|---:|---|
| Classic | 1 | `voxel.exe --world classic --seed 1337` |
| Uplands | 2 | `voxel.exe --world uplands --seed 1337` |

## Measurements

Run `cmake --build build/release --target terrain_benchmark` followed by `.\build\release\terrain_benchmark.exe`. These are median milliseconds per 64 chunks on the [reference PC](Benchmark-Environment). One warm-up round precedes nine timed rounds in rotating profile order. X/Z cover -32..31 and Y covers 0..63. Generation times include filling preallocated chunks. The separate CPU mesh interval includes building and destroying meshes from populated regions. Neither includes OpenGL, cache eviction or presentation. The cell checksum detects fixture drift. It is not a save format. Compare speed only for the same profile and workload.

| Checkpoint | Profile | Blocks | Faces | Generation ms | Mesh ms | Data |
|---|---|---:|---:|---:|---:|---|
| 3.53 | uplands | 69,191 | 13,904 | 2.5445 | 1.8796 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-53.json) |
| 3.53 | classic | 64,659 | 13,708 | 0.4273 | 1.7911 | [JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-53.json) |

## Design and verification

### 3.53 - Add seeded multi-octave uplands and a headless terrain benchmark

Uplands blends value noise at spacings 64, 32, 16 and 8 with integer weights 6, 4, 2 and 1. The second layer is folded around its midpoint to form ridges. Sampling uses floor division at negative coordinates and integer interpolation. The 4 to 30 envelope is independent of the classic 8 to 20 range. Tests cover seed parsing, invalid ranges, signed boundaries, deterministic chunk samples and a supported spawn. World flags are unavailable in fixed benchmark and mesh-demo modes.
