# Architecture

## TECHNICAL DIRECTION

- Write the game and its renderer in C++20.
- Start with OpenGL 3.3 Core features.
- Use GLFW for windows, context creation and input.
- Use GLAD 2 to load OpenGL functions.
- Use GLM for vector, matrix and camera calculations.
- Keep world data independent of rendering details.
- Develop through small, working milestones with explicit tests and Git history.

The long-term performance goal of this project is lower resource consumption in scenarios comparable to Minecraft Java Edition with optimization mods. I have not made that comparison yet. I will document hardware, settings, scene complexity and simulation differences when measuring it.

## PROJECT STRUCTURE

```text
voxel-lab/
  CMakeLists.txt
  main.cpp
  src/
    Block.hpp
    Coordinates.hpp
    Coordinates.cpp
    SceneSpace.hpp
    SceneSpace.cpp
    Raycast.hpp
    Raycast.cpp
    BlockEditing.hpp
    BlockEditing.cpp
    Collision.hpp
    Collision.cpp
    PlayerBody.hpp
    PlayerBody.cpp
    Chunk.hpp
    Chunk.cpp
    Region.hpp
    Region.cpp
    World.hpp
    World.cpp
    WorldChanges.hpp
    WorldChanges.cpp
    Surface.hpp
    Surface.cpp
    Mesh.hpp
    Mesh.cpp
    Camera.hpp
    Camera.cpp
    Input.hpp
    Input.cpp
    Renderer.hpp
    Renderer.cpp
    MeshEditDemo.hpp
    MeshEditDemo.cpp
    Performance.hpp
    Performance.cpp
  tests/
    world_tests.cpp
    chunk_tests.cpp
    performance_tests.cpp
    surface_tests.cpp
    mesh_tests.cpp
    world_changes_tests.cpp
    raycast_tests.cpp
    editing_tests.cpp
    collision_tests.cpp
  assets/textures/blocks/
  external/glad/
  external/stb/
  licenses/
  README.md
  LICENSE
  THIRD_PARTY_NOTICES.md
```

| Module | Responsibility |
| --- | --- |
| CMakeLists.txt | Build targets, dependency discovery, language standards, options and CTest registration. |
| main.cpp | Window/context setup, frame timing, orchestration and shutdown order. |
| Block | Shared prototype cell types; independent of storage and rendering. |
| Coordinates | Integer grid positions and signed block/chunk/region address conversion. |
| SceneSpace | Inverse position translations between global World data and the fixture rendering frame; standard-library only. |
| Raycast | Bounded read-only centered-cell traversal, hit/availability/limit results, entry normals and English diagnostic formatting. |
| BlockEditing | Fresh ray queries, checked placement neighbors, mutation validation and typed edit results; standard-library/world data only. |
| Collision | Finite AABBs, strict positive-volume overlap and bounded read-only World occupancy queries; no graphics dependency. |
| PlayerBody | Global bottom-center feet, dimensions and validated feet/eye/bounds conversion; not yet owned by the runtime controller. |
| Chunk | Fixed cell storage with checked local block access and occupied-cell counts. |
| Region | Positioned chunk grouping; resolves global block coordinates within that region. |
| World | Owned region collection, explicit allocation/removal, global queries, mutation notifications, tracked clear/reset and world-wide occupied-cell counts. |
| WorldChanges | Deduplicated changed-chunk keys; block-face and region-face invalidation rules, independent of graphics. |
| Camera | Pose, direction, normalized movement and rotation math; depends on GLM. |
| Input | Camera controls, capture/focus/activity state, single-press edit intent and persistent Grass/Dirt selection; it does not write World data. |
| Renderer | Textured chunk draws, staged mesh synchronization, a static line pass for crosshair/outline, depth-state control and complete GPU resource cleanup. |
| MeshEditDemo | Optional development-only F5-F8 key transitions for fixed-scene block/region edits; excluded from normal builds. |
| Performance | Frame-duration aggregation, report/session statistics and counters for indexed triangles plus line draws/vertices; standard-library only. |
| Surface | CPU unit-face descriptors for a target chunk, using global World neighbors and explicit missing/out-of-range policies. |
| Mesh | CPU chunk-local vertices, UVs, 32-bit indices, per-material index ranges and counts of blocks represented by faces; independent of graphics. |
| tests/world_tests.cpp | Missing/known data, region collection limits/lifetime, signed border routing, extreme coordinates and fixture regressions. |
| tests/chunk_tests.cpp | Chunk/region storage, signed conversions, boundary and invalid-write checks. |
| tests/performance_tests.cpp | Deterministic timing, counter, report reset, formatting and invalid-sample checks. |
| tests/surface_tests.cpp | Opaque occlusion, descriptor validity, seam ownership, missing-neighbor transitions, complete chunks and coordinate boundaries. |
| tests/mesh_tests.cpp | Local geometry, UVs, outward winding, index bounds/ranges, material routing, negative-coordinate seams and represented-block counts. |
| tests/world_changes_tests.cpp | Mutation footprints, no-op/failure rules, availability transitions, signed region seams and incremental-cache equivalence to a complete rebuild. |
| tests/raycast_tests.cpp | Centered cells, reach, normals, exact ties, signed borders, unknown data, numerical/traversal limits, underside selection and an independent ray/box oracle. |
| tests/editing_tests.cpp | Break/place results, current-world targets, rejected edits without mutation, candidate availability/occupancy, camera-point overlap, reach and signed chunk/region borders. |
| tests/collision_tests.cpp | Player bounds/eyes, contact/penetration, availability and purity, budgets, signed borders, int limits and 500 independent occupancy-oracle queries. |

Only runtime assets are included in this public tree. I keep editable art masters locally under art/textures/blocks/, which is ignored by Git and backed up separately. They are not required to build or run the program.

Headers declare interfaces and shared types. Each implementation is compiled separately and linked once. Personal checkpoint guides and reference solutions remain outside this repository.
