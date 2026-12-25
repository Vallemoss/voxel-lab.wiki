# Getting Started

## ENVIRONMENT

- Windows 11.
- GCC 16.2.0 from MSYS2 UCRT64, available on PATH.
- C++20 for project code and C11 for the generated GLAD source.
- CMake 4.5.1 and CTest 4.5.1; the build recipe requires CMake 3.26 or later.
- Ninja 1.13.2.
- GLFW 3.5.1.
- GLAD 2.0.8, generated for OpenGL 3.3 Core with no extensions.
- GLM 1.0.3, installed through MSYS2 UCRT64 and used through its headers.
- stb_image v2.34, pinned to commit 1da9ade1e66195252114f5da497f244704a6c58d and compiled with PNG support only.

The OpenGL context version reported at runtime may be newer than 3.3.

## SETTING UP THE WINDOWS TOOLCHAIN

Install the compiler, build tools, GLFW and GLM from the MSYS2 UCRT64 terminal:

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja mingw-w64-ucrt-x86_64-glfw mingw-w64-ucrt-x86_64-glm
```

Use the UCRT64 packages consistently. With the default installation, add `C:\msys64\ucrt64\bin` to your user PATH and open a new terminal if necessary. The environment section records the versions used for this milestone; package-manager versions may change.

GLAD and stb_image are already included in external/ with their notices. GLFW and GLM are discovered through their installed CMake package configurations.

## GLAD DEPENDENCY

The generated GLAD source and headers are included under `external/glad`.

```text
external/glad/
  include/
    glad/gl.h
    KHR/khrplatform.h
  src/gl.c
```

These files were generated with the [GLAD 2 generator](https://gen.glad.sh/) using these settings.

- Generator set to C/C++.
- API set to gl 3.3 with the Core profile.
- No extensions.
- All optional switches disabled, including loader and header only.

GLFW supplies the function-address lookup used by GLAD. Preserve the notices included in the generated source and headers.

## GLM DEPENDENCY

Using GLM 1.0.3 for vector and matrix calculations, including a right-handed view matrix and a perspective projection with OpenGL's normalized depth range of -1 to +1. The headers are installed in the UCRT64 compiler's standard include path.

GLM is used through its headers, so the build does not require a separate glm.o or -lglm. Its license is preserved in licenses/GLM.txt, and the dependency is listed in THIRD_PARTY_NOTICES.md.

## BUILD, TEST AND RUN

Close the corresponding game executable before rebuilding. Run these commands one at a time from PowerShell in the project root and check `$LASTEXITCODE` after each process; continue when it is 0.

### Debug

Configure the Ninja build with the UCRT64 compilers and installed package prefix:

```powershell
cmake -S . -B build/debug -G Ninja "-DCMAKE_BUILD_TYPE=Debug" "-DCMAKE_C_COMPILER=C:/msys64/ucrt64/bin/gcc.exe" "-DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe" "-DCMAKE_MAKE_PROGRAM=C:/msys64/ucrt64/bin/ninja.exe" "-DCMAKE_PREFIX_PATH=C:/msys64/ucrt64" -DBUILD_TESTING=ON -DVOXEL_BUILD_GAME=ON -DVOXEL_ENABLE_MESH_EDIT_DEMO=OFF
```

Build and run the registered tests:

```powershell
cmake --build build/debug --parallel 2
ctest --test-dir build/debug --output-on-failure --no-tests=error
```

CTest should report 45 passing C++ tests, plus exploration_comparison when Python 3 is detected. Use `ctest --test-dir build/debug -N` to list the tests registered by the current configuration. Run the game from the project root.

```powershell
.\build\debug\voxel.exe
```

The executable path does not change its working directory. The game still loads assets/textures/blocks/ relative to that directory, so start it from the project root. Assets are not copied into build/. A root-level voxel.exe left from manual compilation is a different build output.

### Release

Use a separate build directory:

```powershell
cmake -S . -B build/release -G Ninja "-DCMAKE_BUILD_TYPE=Release" "-DCMAKE_C_COMPILER=C:/msys64/ucrt64/bin/gcc.exe" "-DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe" "-DCMAKE_MAKE_PROGRAM=C:/msys64/ucrt64/bin/ninja.exe" "-DCMAKE_PREFIX_PATH=C:/msys64/ucrt64" -DBUILD_TESTING=ON -DVOXEL_BUILD_GAME=ON -DVOXEL_ENABLE_MESH_EDIT_DEMO=OFF
cmake --build build/release --parallel 2
ctest --test-dir build/release --output-on-failure --no-tests=error
.\build\release\voxel.exe
```

Release uses the toolchain's optimized configuration. Assertion-based tests add -UNDEBUG to keep their checks active in Release. The worker comparison uses explicit exit codes. The scene and control rules remain the same; build configuration alone is not a performance benchmark.

### Optional mesh-edit development demo

Normal Debug/Release builds keep VOXEL_ENABLE_MESH_EDIT_DEMO=OFF. The separate build below enables fixed-scene test keys; it is not ray-based selection, persistence or the gameplay editing interface.

```powershell
cmake -S . -B build/mesh-demo -G Ninja "-DCMAKE_BUILD_TYPE=Debug" "-DCMAKE_C_COMPILER=C:/msys64/ucrt64/bin/gcc.exe" "-DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe" "-DCMAKE_MAKE_PROGRAM=C:/msys64/ucrt64/bin/ninja.exe" "-DCMAKE_PREFIX_PATH=C:/msys64/ucrt64" -DBUILD_TESTING=ON -DVOXEL_BUILD_GAME=ON -DVOXEL_ENABLE_MESH_EDIT_DEMO=ON
cmake --build build/mesh-demo --parallel 2
ctest --test-dir build/mesh-demo --output-on-failure --no-tests=error
.\build\mesh-demo\voxel.exe
```

The configuration enables MeshEditDemo.cpp and its compile definition only for the game target. All data tests remain available. Keep the default arena dimensions and coordinates for the fixed demo positions.

| Key | Development action |
| --- | --- |
| F5 | Toggle the top block at (0,10,0) between Grass and Air, derived from the fixture origin. |
| F6 | Toggle the boundary block at (-1,8,-1), derived from the fixture origin; a missing region rejects the edit without allocation. |
| F7 | Remove arena region (-1,0,-1), or restore its default arena blocks without replacing edits in other regions. This does not restore saved edit history. |
| F8 | Reinitialize the full 1,055-block player arena through the tracked World interface. |

One press triggers one action; holding a key does not repeat the edit every frame. The ordinary body movement and ray-based edit controls remain available. Demo mutations run before player movement and mouse editing. If a demo invalidates the current body volume, the game attempts the collision-checked initial pose; failure ends the application through cleanup instead of enabling noclip. Mesh updates diagnostics are printed only for pending batches; the frame title still updates at its existing cadence.

### Incremental builds and target options

After editing source, build again and run the tests. Ninja rebuilds the affected translation units and dependent targets; an unchanged build reports no work to do. Include dependencies track header changes. Register a new .cpp in the appropriate CMake target when adding source files.

World.cpp, WorldChanges.cpp, Coordinates.cpp, SceneSpace.cpp, Raycast.cpp, BlockEditing.cpp, Collision.cpp, PlayerBody.cpp, PlayerMovement.cpp, PlayerPhysics.cpp, PlayerView.cpp, PlayerTestScene.cpp, Chunk.cpp and Region.cpp belong to voxel_world. Each is compiled once per configuration for reuse by the game, world_tests and chunk_tests. Performance.cpp and StatsPanel.cpp are compiled in voxel_diagnostics, shared by the game and the diagnostics tests. The interactive application and GPU probe also compile StatsOverlay.cpp. Surface.cpp is compiled in voxel_surface, which publicly depends on voxel_world. Mesh.cpp is compiled in voxel_mesh, which publicly depends on voxel_surface and voxel_bounds and is consumed by the game and mesh_tests. Bounds.cpp builds in voxel_bounds; Benchmark.cpp builds in voxel_benchmark, which links voxel_diagnostics. Their independent tests need no graphics context. surface_tests continues to test the extractor directly. The game links voxel_mesh and receives its surface/world dependency chain. GLAD is compiled as C11; stb_image is implemented in one C++ translation unit. Imported glfw/glm targets provide their usage requirements, including GLFW_DLL from the installed glfw target. The game defines GLFW_INCLUDE_NONE.

| Option | Default used here | Purpose |
| --- | --- | --- |
| CMAKE_BUILD_TYPE | Debug or Release in separate directories | Select configuration-specific compiler options. |
| BUILD_TESTING | ON | Build and register 35 C++ tests and the comparison test when Python 3 is available. |
| VOXEL_BUILD_GAME | ON | Build the OpenGL application and its dependencies. Set OFF for data-only work. |
| VOXEL_ENABLE_MESH_EDIT_DEMO | OFF | Add MeshEditDemo.cpp and its compile definition to the game. Use ON only in the separate development-demo build. |

Build caches belong to their build directories. Use a new directory under build/ when selecting a different compiler or generator. The UCRT64 PATH entry supplies the GLFW DLL and compiler runtime libraries for this setup. PNG edits take effect after restarting the application.

## EDITOR CONFIGURATION

CMake generates build/debug/compile_commands.json with the commands used for each translation unit. It supplies the compiler configuration for C/C++ IntelliSense. In the existing configuration in .vscode/c_cpp_properties.json, the property is:

```json
"compileCommands": "${workspaceFolder}/build/debug/compile_commands.json"
```

This is a property inside the configuration object, not a complete JSON file. Generate build/debug first, and preserve valid JSON commas when editing. The compilation database and machine-specific editor configuration remain ignored; CMakeLists.txt is the versioned build description.

## Data-only build

For a configuration that needs only world data, diagnostics, CPU surfaces and CPU meshes:

```powershell
cmake -S . -B build/data-only -G Ninja "-DCMAKE_BUILD_TYPE=Release" "-DCMAKE_C_COMPILER=C:/msys64/ucrt64/bin/gcc.exe" "-DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe" "-DCMAKE_MAKE_PROGRAM=C:/msys64/ucrt64/bin/ninja.exe" "-DCMAKE_PREFIX_PATH=C:/msys64/ucrt64" -DBUILD_TESTING=ON -DVOXEL_BUILD_GAME=OFF -DVOXEL_ENABLE_MESH_EDIT_DEMO=OFF
cmake --build build/data-only --parallel 2
ctest --test-dir build/data-only --output-on-failure --no-tests=error
```

This mode skips graphics-package discovery and game targets. It builds voxel_world, voxel_diagnostics, voxel_bounds, voxel_surface, voxel_mesh, voxel_benchmark, voxel_visibility, voxel_benchmark_scene, voxel_gpu_timing, voxel_terrain, voxel_terrain_regions, voxel_terrain_scene and voxel_terrain_stream plus the C++ test executables, with no voxel.exe or graphics dependencies.

Normal Debug/Release builds start a moving 64 × 64 area of procedural terrain. The separate mesh-demo build without benchmark arguments retains the development arena for F5–F8. Original world/surface/mesh tests retain their 27-block fixture. Startup validates a free body volume with known-solid support; Space jumps, and Shift has no movement action. R searches a safe position in the stored terrain while preserving edits.

Visual interpolation starts enabled. F10 toggles it on a fresh press without requiring mouse capture; F9 reports physical/visual feet, alpha, view mode and validation lookups. The title includes interp on/off. PlayerView remains independent of graphics; terrain integration does not change its physical/visual contracts or require new packages. Separate benchmark sessions are required for isolated ON/OFF measurements.

## Controlled render captures

After a successful Release configuration/build, run one command at a time from the project root. Leave the window active at its default 960 × 540 size:

```powershell
.\build\release\voxel.exe --help
.\build\release\voxel.exe --benchmark overview
.\build\release\voxel.exe --benchmark away
.\build\release\voxel.exe --benchmark overview --no-vsync
.\build\release\voxel.exe --benchmark away --no-vsync
```

Each valid capture requests about two seconds of warmup followed by at least ten sampled seconds, then exports and closes automatically. Run without arguments for the normal game. The default capture requests swap interval 1; --no-vsync requests 0 and requires --benchmark. --help returns 0 without opening a window; invalid arguments return 2. Completed captures return 0; interrupted/failed captures return 1.

Capture folders under benchmark-results/ are unique and Git-ignored. The summary records case and actual build configuration; these are different axes, so overview does not mean Debug and away does not mean Release. See Performance Diagnostics for CSV fields and scope. Reconfigure and rebuild after committing if a new capture needs current source_revision_at_configure/source_tree_at_configure context. Generated BuildInfo.hpp is not edited or tracked; its source template is src/diagnostics/BuildInfo.hpp.in. Git is optional for those fields, which otherwise read unavailable. Data-only builds skip the game/template generation.

## Frustum comparison and build-context refresh

Frustum culling starts enabled. --no-frustum disables it in either the ordinary game or a controlled capture; it leaves back-face culling enabled. Run each command separately:

```powershell
.\build\release\voxel.exe --no-frustum
.\build\release\voxel.exe --benchmark overview --no-frustum
.\build\release\voxel.exe --benchmark away --no-frustum
.\build\release\voxel.exe --benchmark overview --no-vsync --no-frustum
.\build\release\voxel.exe --benchmark away --no-vsync --no-frustum
```

Repeat the overview/away commands without --no-frustum for enabled comparisons in the same executable. New summaries identify frustum_culling=on/off and CSV format_version=4 with nine cadence columns; previous version-1/2 captures remain unchanged. The new visibility library and test add no dependency installation. Normal gameplay and demo controls remain active only outside the static capture path.

Git commits do not rebuild the executable or necessarily trigger CMake reconfiguration. When a new capture should report the latest committed revision/clean state, refresh the already-configured Release cache, build and capture again:

```powershell
cmake -S . -B build/release
if ($LASTEXITCODE -ne 0) { throw 'Configuration failed' }
cmake --build build/release --parallel 4
if ($LASTEXITCODE -ne 0) { throw 'Build failed' }
```

Generated files stay ignored, so this creates no second source commit. Repeated captures with the same build need only the benchmark invocation. A Wiki-only commit occurs in a separate repository and requires no game rebuild. Documentation-only source-repository commits change the report context without changing runtime behavior; refresh for a newly labeled baseline when needed. Dirty context during implementation is expected, and old reports must preserve their original context.

The runRenderBenchmark declaration supplies BenchmarkPlan{} as the default fourth argument. The main call passes that same value explicitly to avoid an editor diagnostic that incorrectly required it. Both call forms are valid C++ with the current declaration and use the same settings; an IntelliSense diagnostic is separate from compiler/linker output.

## Workload selection (checkpoint 3.28)

The default --benchmark overview|away commands still use arena, and a launch without arguments still starts normal gameplay. Select a deterministic benchmark-only fixture explicitly; run each command separately from the project root:

```powershell
.\build\release\voxel.exe --benchmark overview --benchmark-scene islands8 --no-vsync
.\build\release\voxel.exe --benchmark overview --benchmark-scene islands8 --no-vsync --no-frustum
.\build\release\voxel.exe --benchmark away --benchmark-scene islands8 --no-vsync
.\build\release\voxel.exe --benchmark away --benchmark-scene islands8 --no-vsync --no-frustum
.\build\release\voxel.exe --benchmark overview --benchmark-scene islands64 --no-vsync
.\build\release\voxel.exe --benchmark overview --benchmark-scene islands64 --no-vsync --no-frustum
.\build\release\voxel.exe --benchmark away --benchmark-scene islands64 --no-vsync
.\build\release\voxel.exe --benchmark away --benchmark-scene islands64 --no-vsync --no-frustum
```

--benchmark-scene accepts arena, islands8 or islands64 only alongside --benchmark; missing/unknown/repeated values are errors before window creation. The option can appear before or after --benchmark. Defaults, lifecycle guards, warmup/capture duration and the bounded sample budget are unchanged. New fixtures require no dependency installation or increase in WorldRegionLimit.

Read benchmark_scene and scene_id in the summary to identify the workload; folder names retain the camera case rather than the workload name. CSV format_version=4 keeps the nine cadence columns unchanged; additive metadata records expected World counts and actual cache totals. Do not infer the scene from FPS or relabel historical reports.

## Optional GPU elapsed queries (checkpoint 3.29)

No additional dependency installation is required. Add --gpu-timing to a benchmark command; the option alone, or repeated, returns 2 before window creation. It is off by default and does not enable an in-game overlay. Run each example separately from the project root:

```powershell
.\build\release\voxel.exe --benchmark overview --benchmark-scene islands64 --no-vsync
.\build\release\voxel.exe --benchmark overview --benchmark-scene islands64 --no-vsync --gpu-timing
.\build\release\voxel.exe --benchmark away --benchmark-scene islands64 --no-vsync --gpu-timing
.\build\release\voxel.exe --benchmark away --benchmark-scene islands64 --no-vsync --no-frustum --gpu-timing
```

Each run writes a new version-4 report. frames.csv keeps its nine columns. Only --gpu-timing creates gpu_samples.csv, with sample,gpu_status,gpu_elapsed_ns; its zero-based indices match accepted cadence samples. Inspect coverage as well as ready-only GPU statistics. Completed cadence does not guarantee complete GPU coverage. Unsupported timer initialization or GL query failure is an error, not a CPU-time substitute. Preserve flag-off controls and all raw files. See [Performance Diagnostics](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics) for scopes and missing-result rules.

## Optional host wall timing around drawFrame (checkpoint 3.30)

Add --host-timing only alongside --benchmark. The option alone or repeated returns 2 before window creation. It is off by default. No dependency installation is required. Run each example separately from the project root:

```powershell
.\build\release\voxel.exe --benchmark overview --benchmark-scene islands64 --no-vsync --host-timing
.\build\release\voxel.exe --benchmark away --benchmark-scene islands64 --no-vsync --host-timing
.\build\release\voxel.exe --benchmark away --benchmark-scene islands64 --no-vsync --no-frustum --host-timing
.\build\release\voxel.exe --benchmark overview --benchmark-scene islands64 --no-vsync --host-timing --gpu-timing
```

New reports declare format_version=4. frames.csv retains its nine columns; host_samples.csv exists only when host timing is enabled and contains sample,host_draw_seconds. Its indices match accepted cadence samples. GPU export remains optional. Host wall time includes possible driver waits and is not CPU utilization. When both timers are enabled, GPU elapsed includes the host timestamp calls. See Benchmark 3.30 for the three-round protocol and measured results; do not mix its repeated host-only profiles with the separate combined compatibility capture.

## CPU terrain sampling (checkpoint 3.31)

Terrain.cpp and TerrainChunk.cpp build once per configuration in voxel_terrain. The terrain_data test consumes that graphics-independent library; no new dependency installation is required. Use the existing configure/build/CTest commands for data-only, Debug, Release and mesh-demo.

Normal startup samples complete regions through TerrainStream. No terrain/seed command-line option is added: initial settings are the const TerrainSettings terrainSettings{} object in main.cpp and require rebuilding after edits. R preserves edits while restoring the origin area. See [Procedural Terrain](https://github.com/Vallemoss/voxel-lab/wiki/Procedural-Terrain) for settings, limits and scene-mode distinctions.

## Finite terrain integration (checkpoint 3.32)

TerrainScene.cpp builds in voxel_terrain_scene, publicly links voxel_terrain and voxel_world, and is linked into the game. terrain_scene_data links the scene and CPU mesh libraries; all tests remain available in data-only, Debug, Release and mesh-demo builds. The existing configure/build commands remain valid; no dependency installation is needed.

Start Debug/Release without arguments for generated terrain. Start mesh-demo without arguments for the original arena. Any --benchmark invocation uses the requested static arena/islands fixture, including from a demo build. Run from the project root so existing texture paths resolve. Terrain creation and initial uploads happen before the interactive frame loop.

## Whole-chunk generation (checkpoint 3.33)

terrain_chunk_data is the twenty-third CPU test. Its executable links voxel_terrain and voxel_world; the chunk generator itself writes only a local Chunk and requires no new dependency. Use the existing data-only, Debug, Release and mesh-demo commands. Rebuild before testing so the compilation database includes TerrainChunk.cpp.

Normal gameplay retains the version-1 terrain and spawn, and static benchmark modes retain their fixtures. No CLI option, capture format or texture changes. Octaves and volumetric density are planning topics only; no configuration switch enables them yet.

## Region lifecycle tests (checkpoint 3.34)

The existing build commands include `voxel_terrain_regions` and the new CPU test. To run only this test after configuring Debug, use the following commands from the project root.

```powershell
cmake --build build/debug --target terrain_regions_tests
ctest --test-dir build/debug -R '^terrain_regions_data$' --output-on-failure --no-tests=error
```

Expect one passing test. The full suite contains 35 C++ cases and one optional Python case. No new dependencies or gameplay flags are required.

## Streaming terrain (checkpoint 3.35)

Build normally and run `voxel.exe` from the project root. Expect `Streaming terrain: 64x64` in Debug and Release. Walk away from the spawn point and press F9 to inspect the loaded X/Z region ranges. R requests a safe return. The development arena and static benchmarks do not stream terrain.

After building, run `ctest --test-dir build/debug -R '^terrain_stream_data$' --output-on-failure --no-tests=error` for the traversal and recovery checks.

## Incremental streaming and source layout (checkpoint 3.36)

Reconfigure existing build directories after moving to the new source layout. CMake exposes the `src` include root. Cross-directory includes use paths such as `world/World.hpp`. Regenerate the compilation database before troubleshooting stale editor diagnostics.

The default CTest suite runs 26 graphics-independent tests. With both `VOXEL_BUILD_GAME` and `BUILD_TESTING` enabled, the following commands build and run the optional GPU test from the project root.

```powershell
cmake --build build/release --target terrain_gpu_tests --parallel 4
.\build\release\terrain_gpu_tests.exe
```

The test needs a desktop OpenGL 3.3 context and the game assets. It creates a hidden window and exits with code zero on success. It is excluded from the default build and from CTest.

## Capture an automated walk (checkpoint 3.37)

Build normally with `VOXEL_BUILD_GAME=ON`. From the project root, start the dedicated executable.

```powershell
.\build\release\exploration_benchmark.exe
```

Keep the 960 × 540 window focused until it closes. A completed default flat run has 5,760 frames and eight transitions. Files appear in a unique `benchmark-results/exploration-*` directory. No prior capture is overwritten.

Use `--no-vsync` to request uncapped presentation. For automated unattended checks, `--hidden --no-vsync` creates a hidden context. Reports record both options. Each update advances 1/60 second of simulation, so an uncapped run traverses the route faster in real time. The route represents 96 simulated seconds plus 120 warmup updates.

Window closure, focus loss in visible mode, or a framebuffer size change interrupts the capture. Completed reports have status `completed`. Interrupted reports are partial and the executable returns 1. Invalid command-line options return 2. Closing the terminal forcibly can prevent report export.

## Repeat exploration scenarios (checkpoint 3.38)

```powershell
python tools/capture_exploration.py --scenario hills --runs 3
python tools/capture_exploration.py --scenario flat --runs 3 --hidden
python tools/capture_exploration.py --scenario hills --runs 3 --hidden --no-vsync
```

The first command opens three successive visible captures. Keep each window focused. The other commands use a hidden window for unattended checks. Run the script from any directory; it locates the project root from its own path. Use `--executable build/debug/exploration_benchmark.exe` to select another build.

Each successful run gets its own directory. The final `exploration-series-*.json` contains the summaries, transition records and the worst raw frame from each run. A failed capture or reconciliation stops the series. No aggregate is published for an incomplete series. Runs must share route, source context, build, visibility, requested swap interval, framebuffer and work budgets.

## Detailed loading captures (checkpoint 3.39)

Use the existing capture commands after rebuilding. New reports declare `exploration_v4` and include host timing, air-only probes and visited keys in frames.csv. The Python verifier also reads versions 1 through 3. A repeated series requires matching report format as well as route, build and presentation settings.

The series JSON includes each component's total host duration and the complete raw row where that component was largest. Retain the matching summary and frames.csv when investigating a spike.

## World settings

Pass `--world uplands --seed 1337` to the normal executable. See [World profiles](https://github.com/Vallemoss/voxel-lab/wiki/World-Generation) for all profiles. The optional headless benchmark target is `terrain_benchmark`. Fixed benchmark scenes and the mesh demo reject the gameplay options.

## Default landscape from checkpoint 3.57

The normal executable starts the hollows profile with seed 1337. Use --world classic for the earlier terrain or --world uplands, --world strata and --seed N for the other profiles. Profile selection does not change the fixed benchmark scenes. Run python tools/capture_exploration.py --scenario hollows --runs 3 --hidden --no-vsync to capture the fixed aerial survey. Use --scenario hills for the physical walking control.

## Explicit world snapshots

Create world-saves locally. Start voxel.exe --save world-saves/first.vlw and close normally. Resume with --load world-saves/first.vlw --save world-saves/second.vlw. Existing files are never overwritten. Parent directories must exist. See [World storage](World-Storage) for format, cache and spawn limits.

## Environment texture quality

Use --textures low, medium or high with a normal game build. These select native 16, 32 or 64px block textures recovered directly from the approved reference. High best preserves the source artwork. Low remains the default. See [Texture reconstruction](Texture-Reconstruction) for comparisons and PNG/color validation.

## Current natural terrain launch

```powershell
.\build\release\voxel.exe --world natural --texture-quality low
.\build\release\voxel.exe --help
```

--textures remains a compatible alias for --texture-quality. Start the executable from the project root so the atlas paths resolve.
