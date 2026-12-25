# Wide worlds, vertical range and horizon

This series separates the bounded interactive voxel window from distant visual terrain. View distance is a horizontal radius in 16-block chunks. Distant surfaces are simplified views of the deterministic generator. They do not simulate entities or replace nearby editable voxel meshes.

## 3.79 — Define bounded view distance and signed world-height contracts

Defines a 12–32 chunk horizontal visual radius, default 12, and an inclusive block-height domain from Y=-256 through Y=+256 with sea reference Y=0. These contracts do not allocate the full distant volume. The [geography and habitat catalog](Geography-and-Habitats) records real landforms, biome controls and habitat-aware fantasy fauna for later entity work. Rendering and vertical generation follow in subsequent checkpoints.

All 60 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [2d8234b](https://github.com/Vallemoss/voxel-lab/tree/2d8234badf2969ff50014fc0940f927612bbde1b).

## 3.80 — Add versioned signed-elevation terrain and underground sampling

Adds the opt-in reaches generator profile 7, with broad continental relief above and below sea reference Y=0. Generation supports the inclusive -256..256 domain, three basal support cells and correctly floor-divided negative cave coordinates. Point, column and chunk sampling agree at negative and positive boundaries. Earlier profiles keep their sampling rules and checksums. Playable vertical streaming and save support follow next.

All 61 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [415c408](https://github.com/Vallemoss/voxel-lab/tree/415c4081333ab3c57127c5e7b952274be0aefb5c).

## 3.81 — Preserve signed terrain saves and cache negative cave planes

Save decoding now reconstructs signed elevation settings without changing the existing little-endian format or earlier profiles. Reaches edits outside -256..256 are rejected, and bounded worlds report outside cells as unavailable. Signed column generation caches adjacent cave lattice planes, while differential tests retain point-sampler equivalence.

All 62 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [ebcd7fb](https://github.com/Vallemoss/voxel-lab/tree/ebcd7fb5ed08c89f3774d283564f37b7a56de8c9).

Paired CPU column timing, three alternating launches per path and 27 samples per path, produced 21.3038 → 6.9570 ms per identical 64 chunks. [Raw samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/signed-column-3-81.json) retain the matching cell checksum. This is CPU generation only.

## 3.82 — Stream the player window vertically and spawn in signed terrain

The default new-world profile is reaches. The eight-region detailed window now follows the player vertically as well as horizontally for profile 7, with hysteresis and the existing transactional mesh publication. Safe spawn, reset, local edits and save restoration work at negative and positive elevations. Legacy worlds retain their original vertical layout. The bounded edit cache remains unchanged and can still refuse shifts when full.

All 63 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [1770068](https://github.com/Vallemoss/voxel-lab/tree/17700687ec59218f076e4f7a12a7b0e0283fed9e).

## 3.83 — Build textured distant terrain with bounded level-of-detail meshes

Adds CPU-only distant meshes at 1, 2 or 4 block sampling steps. Columns find the actual uppermost generated solid, including surface cave cuts. The representation is still a heightfield, so distant cave interiors and overhangs remain approximate. Repeated UVs retain texel density, directional faces preserve lighting, and layered skirts cover tile/LOD gaps. Near meshes continue to represent editable full voxels. Tests check winding, material ranges, index bounds, signed sampling and invalid coordinates.

All 64 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [02a831e](https://github.com/Vallemoss/voxel-lab/tree/02a831e7e827a0dc9b12d8bb4ec7f3723aed1f63).

## 3.84 — Prioritize and bound distant terrain cache work

Adds near-first square-ring requests, 1/2/4-block LOD selection, explicit per-step tile budgets and bounded cache eviction for radii 12–32. A changed destination supersedes unfinished requests, while retained tiles survive until their replacement is ready. Coverage tracks complete rings, allowing fog to hide incomplete outer terrain later. Tests cover negative coordinates, budget refusal, cancellation, seed changes, movement and maximum queue size. GPU publication follows next.

All 65 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [f46330f](https://github.com/Vallemoss/voxel-lab/tree/f46330f3f15b108f48ea83d410ba4a684299d707).

## 3.85 — Render a streamed 12-to-32-chunk horizon on the GPU

Gameplay now accepts --view-distance 12..32, default 12. Detailed voxels retain the bounded interactive window, while distant tiles are generated and uploaded incrementally with their own vertex layout and the shared texture array. The shader clips the distant representation inside the committed detailed volume. Frustum culling applies to both paths, and the far plane follows the requested radius. Fixed benchmark fixtures reject view overrides. New OpenGL probes verify actual distant pixels, buffer ownership and cleanup.

All 66 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [d083191](https://github.com/Vallemoss/voxel-lab/tree/d08319156e1d36f3c97dfeccbb764693ba6f8c91).

## 3.86 — Blend the loaded horizon with adaptive distance fog

Gameplay horizon fog now measures horizontal distance and reaches full opacity before the requested outer edge. Its safe range also follows complete cache rings and the committed detailed footprint. Lost coverage contracts immediately, while expanding coverage eases outward over time. Fog matches the time-dependent sky horizon, or the flat background when sky is disabled. F5 and F8 still control effects and fog. Disabling fog can expose ordinary LOD/loading transitions.

All 67 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [c765d46](https://github.com/Vallemoss/voxel-lab/tree/c765d46d95aa847f8cf9ef28574ccc2ea0abe2dd).

## 3.87 — Preserve edited distant surfaces and expose view-distance controls

Distant top surfaces now consult active and cached edited regions before falling back to the deterministic generator. Local edits invalidate their tile and four adjacent tiles. F12 and Shift-F12 adjust the visual radius, and F3 reports requested radius, complete rings, distant submissions and pending work. Distinct counters keep nearby represented voxels separate from heightfield tiles. The finite edited-region cache and distant-heightfield limitations remain explicit.

All 68 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [8628978](https://github.com/Vallemoss/voxel-lab/tree/8628978fe729d9e217f032b2af15577d2605c7d7).

## 3.88 — Measure wide-world costs and budget horizon generation

Adds a repeatable 12/20/32-chunk GPU and cache benchmark with provenance, per-update loading timings, geometry payload, process memory and movement/eviction checks. CPU generation now observes a soft 2 ms budget as well as the four-tile gameplay limit. A tile already in progress is not preempted, and GPU upload cost is included in measured update-call totals. Maximum-radius tests verify bounded residency and progress. This series implements visual reach, not full-volume simulation at the requested radius.

All 69 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [26aea93](https://github.com/Vallemoss/voxel-lab/tree/26aea93c4df71143c8ee65d978d4ed62e77804f9).

### Final clean captures

Final source [c272940](https://github.com/Vallemoss/voxel-lab/tree/c2729401dd86cb49490a554e1cf0e26073db4f21) includes a guarded Windows platform macro and a clarification of distant LOD limits. Release, Debug and mesh-demo were rebuilt without warnings. The engine code passed all 69 CTest entries in all four configurations and the Debug/Release OpenGL probes. Three final clean Release launches repeated the capture.

| View radius | Resident tiles | GPU geometry MiB | Host median ms | GPU median ms | Maximum cold update ms |
|---|---:|---:|---:|---:|---:|
| 12 | 625 | 12.34 | 0.0859 | 0.1044 | 3.017 |
| 20 | 1681 | 22.26 | 0.2443 | 0.1595 | 3.558 |
| 32 | 4225 | 46.07 | 1.0295 | 0.2913 | 2.104 |

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/wide-worlds-3-88-dark.svg">
<img alt="Host and GPU render costs and geometry payload at view radii 12, 20 and 32" src="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/wide-worlds-3-88-light.svg">
</picture>

Bars show pooled interval medians and dots show per-launch medians. Three clean Release launches provide 720 measured intervals per radius. The fixed hidden 960×540 aerial view uses reaches profile 7, seed 1337, Low16, phase 0.45, effects enabled and requested swap interval zero. Each radius has 120 warm-up frames and 240 measured frames per launch. The GPU query serializes each measured frame, so these figures are separate from gameplay FPS.

The CPU retains a matching geometry payload. Payload bytes exclude vector capacity, map nodes, textures and driver allocations. Process working set and private bytes are also recorded. Every loading update and four cache shifts per radius are preserved. Loading update totals exclude presentation waits and are not seconds to readiness at 60 FPS. The 2 ms CPU target is soft, permits one indivisible tile and excludes upload cost; cold-update maxima include upload and scheduling.

[Full final samples and metadata](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/wide-worlds-3-88.json) and the [original pre-cleanup captures](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/wide-worlds-3-88-26aea93.json) retain both source revisions. No controlled Minecraft comparison has been performed.

### Visual comparison

The camera and generation seed are identical. These native-size captures use the final build and Low16.

![Twelve-chunk view with horizon fog](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/wide-view-12-3-88.png)

![Thirty-two-chunk view with horizon fog](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/wide-view-32-3-88.png)

### Limits and next measurements

- View distance is a horizontal radius of 12–32 chunks, equivalent to 192–512 blocks. Each chunk measures 16 blocks per side.
- Reaches uses the inclusive block-height domain -256..256, with sea reference zero. Water is planned and no water body is implied by the height reference.
- Full collision, selection and editing use the eight-region detailed window, which follows all three axes. The complete visual radius is not a fully simulated voxel volume.
- Distant geometry is a heightfield. It cannot preserve cave interiors or overhangs, and coarse sampling can omit small edits visually. Stored edits are retained by the existing near/cache system and restored on return.
- The finite edited-region cache can refuse a shift when full. Unbounded edit persistence and background workers remain separate work.
- Fog hides incomplete outer coverage when enabled. Turning off F5/F8 effects can reveal loading and LOD changes.
- The current two-bit packed near-material field still supports four active texture layers. Future materials need an explicit format revision.
- Batch submission and a hierarchical far-terrain representation are candidates for larger radii. Their value should be measured against this baseline.

Run the benchmark from the project root with a new destination directory.

    .\build\release\wide_world_benchmark.exe benchmark-results\my-wide-capture

The executable refuses to overwrite an existing destination. Gameplay uses --view-distance 12..32. F12 increases the radius by four chunks, Shift-F12 decreases it and the value wraps within the limits. F3 reports view, loaded rings and queued work. Small edits are consulted by the distant sampler, while detailed voxel geometry remains authoritative near the player.

[Geography and fantasy habitat catalog](Geography-and-Habitats) records the future landform, climate, water and species layers.
