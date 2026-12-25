# Cave regressions, diagnostics and surface biomes

This series separates the bounded interactive voxel window from distant visual terrain. View distance is a horizontal radius in 16-block chunks. Distant surfaces are simplified views of the deterministic generator. They do not simulate entities or replace nearby editable voxel meshes.

## 3.89 — Fix underground visibility of distant terrain proxies

Reproduces the reported ceiling leak with a sealed roof viewed from below. The old renderer leaves the center depth at the sky value, and the regression fails before the fix. Distant heightfield proxies now remain opaque from both sides, with face-aware lighting. Detailed voxel meshes retain normal back-face culling. A second assertion verifies that a real edited shaft still exposes the sky. This corrects the distant proxy visibility contract without claiming detailed remote cave geometry.

All 69 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [930621e](https://github.com/Vallemoss/voxel-lab/tree/930621e0b7d0a57ff93e51ebf7d93d5fdca84f3f).

## 3.90 — Rebase rapid edits into staged terrain transitions

Repeated edits no longer cancel an entire terrain transition. A validated edit is replayed into the private candidate and invalidates only affected prepared meshes, while generation and unaffected uploads retain progress. Allocation or replay refusal still falls back to safe cancellation. The GPU regression reproduces starvation under the old cancellation policy for 200 frames, then requires completion under the same edit stream and compares every committed GPU buffer with fresh CPU extraction.

All 69 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [ffe3568](https://github.com/Vallemoss/voxel-lab/tree/ffe3568ce2a701d63e750c1959b93d9aadcc760e).

## 3.91 — Retain bounded excavation edits throughout signed world depth

Signed-height worlds now retain up to 32 inactive regions, while legacy profiles retain their existing eight-region contract. The extra dense cell capacity is bounded to one MiB and avoids the previous early cache refusal during a single deep shaft. Activation, transition trimming and save/load share the instance limit. A regression excavates to Y=-254, checks body availability throughout and round-trips the full edit set before resetting. This remains a finite cache, not unbounded persistence.

All 70 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [3bd5a84](https://github.com/Vallemoss/voxel-lab/tree/3bd5a841787fe6b7744b5e61517a668dff711818).

## 3.92 — Add chunk borders and an extended spatial debug view

Adds F3+G chunk/region wireframes, F3+H compact chunk/local/region/facing information and F3+C explicit clipboard copying. F9 prints the same spatial description. Debug geometry is cached until the loaded center changes, remains disabled by default and restores depth state after drawing. GPU tests verify visible lines and unchanged output after disabling them. Signed coordinate and invalid-input tests protect the diagnostics.

All 71 regression entries passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [39a1c2a](https://github.com/Vallemoss/voxel-lab/tree/39a1c2a5ab679d026346e96a92ade00cae1670fc).

## 3.93 — Organize durable regressions into semantic labeled suites

Replaces the historical checkpoint-named executables with subsystem suites and descriptive source paths. Existing correctness, benchmark and debug-tool cases remain covered, while redundant executable wrappers and stale artifacts are removed. The manifest makes coverage traceable, and CTest labels support focused checks. This reduces test-discovery clutter without deleting protections needed for reliable optimization.

All 11 registered suites passed, covering 69 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [c9d201c](https://github.com/Vallemoss/voxel-lab/tree/c9d201c41865a67b1b050ccc68556b5839f7f5b9).

## 3.94 — Define seeded Plains and Highlands biome fields

Introduces continuous deterministic biome influence, bounded climate fields, low-relief Plains, ridged Highlands, rare rock-outcrop shapes and dry-swale/entrance candidates. Forced biome modes provide repeatable debug fixtures. Existing saved generator profiles remain unchanged because these fields are not connected to gameplay until a separately versioned generator is added.

All 11 registered suites passed, covering 70 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [adafdad](https://github.com/Vallemoss/voxel-lab/tree/adafdadcd5620f786b78f4c1536f394d91f6811f).

## 3.95 — Generate versioned Plains and Highlands with protected topsoil

Adds a new default Wilds generator and forced Plains/Highlands fixtures. Continuous biome weights blend low-relief grassland into ridged highlands; localized outcrops and steep slopes expose stone while dirt covers normal ground. Six-cell surface protection prevents ubiquitous cave holes without removing underground 3D caves. Profiles 1–7 and their saved sampling contracts remain unchanged.

All 11 registered suites passed, covering 71 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [3024482](https://github.com/Vallemoss/voxel-lab/tree/3024482a16ef6b4eefff5acb0a4cbc6b51610afd).

## 3.96 — Expose biome surface surveys and headless geographic fixtures

Adds deterministic surface-feature classification, a CSV terrain_probe tool and F9 biome diagnostics. Feature tags reflect existing generator geometry and remain independent of player edits. Tests cover all six implemented tags, negative chunk/region boundaries and extreme valid coordinates, without changing generation rules.

All 11 registered suites passed, covering 72 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [af4abed](https://github.com/Vallemoss/voxel-lab/tree/af4abed908806dbe89ea9726b72b507f47860885).

## 3.97 — Use measured spare time to schedule coarse horizon tiles

Raises the coarse-tile cap from four to sixteen after near coverage is ready, retaining the existing soft two-millisecond CPU limit. Foreground terrain transitions keep the four-tile cap. No geometry, radius or LOD rule changes. The wide-world tool now names the generator and scheduling policy and normalizes fog state before comparing images.

All 11 registered suites passed, covering 73 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [f5914e2](https://github.com/Vallemoss/voxel-lab/tree/f5914e259ed07ab0d1e01189913e83224f21c1a6).

## Controlled coarse-loading comparison

Release; three repetitions per policy, alternating order; same profile 7, seed 1337, Low textures, 960x540, VSync off. Final frame hashes and CPU/GPU mesh payloads are identical at all radii. The soft CPU budget excludes GL upload and cannot split one tile.

| Radius | Policy | Median loading updates | Nominal readiness at 60 updates/s | Median CPU+upload total (ms) | Median p99 update (ms) |
| --- | --- | ---: | ---: | ---: | ---: |
| 12 | fixed4 | 157 | 2.62 s | 84.01 | 1.91 |
| 12 | adaptive | 94 | 1.57 s | 88.00 | 2.04 |
| 20 | fixed4 | 421 | 7.02 s | 118.68 | 1.25 |
| 20 | adaptive | 160 | 2.67 s | 121.05 | 1.73 |
| 32 | fixed4 | 1057 | 17.62 s | 239.85 | 1.06 |
| 32 | adaptive | 319 | 5.32 s | 240.75 | 1.30 |

Nominal readiness is updates / 60, not measured elapsed gameplay time. Total generation work is comparable; the scheduler uses idle budget to complete coarse coverage in fewer frames. GPU medians remain separately recorded in the raw data and are not presented as an FPS improvement.

[Raw summaries and compressed per-update/frame CSV](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/horizon-scheduling-f5914e2/summary.json).

## 3.98 — Automate clean regression captures and publish biome baselines

Adds a provenance-aware CPU/GPU validation tool, focused case selection and round-trip tests for all new biome profiles across three seeds. Final captures repeat the underground, real-shaft, rapid-edit and border probes. Independent Plains and Highlands render fixtures establish new baselines; their different geometry is not treated as an optimization comparison.

All 11 registered suites passed, covering 74 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [7b050c3](https://github.com/Vallemoss/voxel-lab/tree/7b050c36bce7947a85b802c943536aa182faff8d).

## Final reproducible battery and biome baselines

Release captures record the committed revision and a clean tree. The regression tool preserves return codes, elapsed validation time and the exact commands in validation.json; validation duration is not a gameplay benchmark. Sealed distant roofs write depth, a real excavated shaft remains open, continuous edits complete staged transitions, border overlays restore their previous frame, and GPU buffers match fresh CPU meshes.

The 32-region inactive cache is bounded (1 MiB of dense cell payload with the explicit 8-bit storage introduced in 3.102; earlier 32-bit cells required 4 MiB, excluding metadata); it can still refuse travel when filled with edited regions. The visual radius is separate from the 64×64×64 detailed voxel window. Distant terrain is still a heightfield proxy: two-sided rendering corrects the reported sky leaks but does not add a complete distant cave model.

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/horizon-scheduling-3-98-dark.svg">
<img alt="Equivalent coarse loading policies: readiness and p99 update time" src="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/horizon-scheduling-3-98-light.svg">
</picture>

New biome captures use adaptive scheduling, Low textures, 960×540, VSync off and serialized GPU queries. The following values are separate geometry baselines, not a performance comparison between biomes.

| Biome | Radius | GPU median ms | Host submission median ms | GPU payload MiB |
| --- | ---: | ---: | ---: | ---: |
| plains | 12 | 0.1679 | 0.1447 | 9.47 |
| plains | 20 | 0.2350 | 0.3824 | 17.32 |
| plains | 32 | 0.4524 | 1.0429 | 36.08 |
| highlands | 12 | 0.1883 | 0.1530 | 10.34 |
| highlands | 20 | 0.3154 | 0.4086 | 17.55 |
| highlands | 32 | 0.5919 | 1.0686 | 34.85 |

[Raw biome records](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/biome-baselines-7b050c3/summary.json). Timing is host/GPU work in the stated hidden synchronous scope, not unrestricted gameplay FPS.

![Plains fixture](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/plains-3-98.png)

![Highlands fixture](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/highlands-3-98.png)

## Underground regression fixture

A sealed distant roof previously left sky visible from below. Its corrected two-sided visual proxy writes depth, while a separately excavated real shaft still leaves the sky visible. Near opaque voxel meshes retain back-face culling. The following 320×180 frames use the same controlled roof fixture before and after the correction.

| Before | Corrected |
| --- | --- |
| ![Missing proxy backside](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/ceiling-before-3-98.png) | ![Sealed roof preserved](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/ceiling-after-3-98.png) |

The rapid-edit regression applies an edit every other update. The cancellation reference does not finish in 200 updates; replaying edits into the staged candidate finishes in 46 updates in this fixture, with final GPU buffers checked against freshly extracted CPU meshes. This is a transition-completion test, not a frame-rate benchmark. Full-depth CPU excavation reaches Y=-254 and verifies save/restore and returning to edited columns.

## 3.99 — Preserve exact underground geometry across vertical streaming

Adds bounded full-height visual columns so deep shafts and caves retain their real materials and exposed faces outside the physical Y window. Completed columns suppress overlapping heightfield proxies and provisional region cut planes. Local edits selectively refresh both retained and staged visual geometry.

All 11 registered suites passed, covering 75 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [04c2f08](https://github.com/Vallemoss/voxel-lab/tree/04c2f08871ff573426841a4e6a7d8b27e1edefb9).

## 3.99 vertical continuity correction

The earlier two-sided heightfield fix did not preserve underground material or cavity geometry when the physical Y window moved. Exact full-height visual columns now use retained edits and generated voxel neighbors. Completed columns replace physical provisional cut planes and suppress overlapping surface proxies at every Y. Six neighboring chunks are sampled before extraction. A bounded cache retains at most 32 columns during horizontal replacement; only nearby physics remains active. Editing refreshes affected visual chunks without restarting a whole column. The GPU depth/material fixture compares the same buried stone roof from multiple depths and verifies an actual open shaft separately.

## 3.100 — Measure full-height visual costs and guard sealed chunk seams

Adds a clean reproducible cost baseline for exact visual columns, including startup work, per-update latency, resident GPU bytes and separate surface/room GPU scopes. A sealed-neighborhood regression rejects fabricated chunk cut planes, and the standard capture tool now includes the vertical material fixture.

All 11 registered suites passed, covering 76 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [635b556](https://github.com/Vallemoss/voxel-lab/tree/635b556f71fb228ede5542e4f5460bc6ab868940).

## Full-height visual cost baseline

A dedicated hidden Release fixture records per-update CPU plus upload time, resident mesh bytes and serialized GPU/host timings for a surface view and an enclosed excavated room. All three runs record the committed clean source revision. This measures the cost of the corrected representation; the old surface-only proxy is not used as an equivalent underground baseline. The automated regression-capture tool now includes vertical material/depth continuity. [Raw records](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/volume-baseline-635b556.json).

## 3.101 — Separate deterministic landform fields from biome and surface rules

Introduces fixed-point 2D/3D gradient noise and independent continentalness, erosion, ridge, climate and drainage-candidate fields. Existing saved profiles and gameplay remain unchanged while the new terrain foundation is validated. The reference study distinguishes public Minecraft-related source from Hytale documentation and records the staged design decisions.

All 11 registered suites passed, covering 77 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [5e6f8da](https://github.com/Vallemoss/voxel-lab/tree/5e6f8da5831153ab24ee463db32eee2691f652d1).

## 3.102 — Reuse exact visual samples and compact voxel cell storage

Keeps exact geometry while replacing temporary World neighborhoods with direct chunk views, caching deterministic chunk samples and using explicit one-byte block IDs. Edits invalidate the owning cached chunk before neighbor extraction. The cache is bounded, and the draw path uses a fixed column-uniform array. Paired captures separate uncached extraction from sample reuse.

All 11 registered suites passed, covering 78 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [6cce229](https://github.com/Vallemoss/voxel-lab/tree/6cce229cb15900d642771e8af59b453b588b218d).

## Exact-column sample reuse

Three interleaved clean Release repetitions use identical profile 8, seed 1337, edited-room geometry and fixed cameras. Submitted counters and GPU mesh payload match across all modes. Before uses 32-bit cells and temporary World neighborhoods; uncached uses 8-bit cells and direct neighborhoods; cached additionally reuses source chunks. These are CPU construction measurements, not gameplay FPS.

| Mode | Median total construction ms | Median p99 update ms | Cell bytes |
| --- | ---: | ---: | ---: |
| before | 1265.29 | 9.80 | 4 |
| uncached | 1142.62 | 9.56 | 1 |
| cached | 391.16 | 5.54 | 1 |

[Full records](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/volume-cache-6cce229.json). The cache holds at most 4096 chunks (16 MiB of cell payload); it is owned by the render thread and invalidated on local edits. GL upload remains in the timed update scope.

## 3.103 — Integrate approved material atlases and compact extended material IDs

Adds the approved 69-layer native atlases, distinct Stone/Cobblestone, oak planks/logs and animation assets. A revised 32-bit vertex layout retains the four-byte stride while extending material addressing. Stable appended block IDs, session-local drops and log-to-plank processing are validated without changing old saved numeric IDs.

All 11 registered suites passed, covering 79 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [9251be1](https://github.com/Vallemoss/voxel-lab/tree/9251be14e678209dcc2ffa3981fd237079ac68cd).

## 3.104 — Connect landform fields to soil-covered plains and highlands

Adds versioned natural, plains-v2 and highlands-v2 generation with soil-covered foothills, coherent rocky peaks, sandy water beds and stored water/lava cells. Existing generator IDs remain unchanged. Point/column sampling agrees across signed heights and mixed surfaces.

All 11 registered suites passed, covering 80 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [07264e4](https://github.com/Vallemoss/voxel-lab/tree/07264e4a8dc78a8807b8d273af1e46494ce0b9ec).

## 3.105 — Render instanced volumetric grass and flowers with a flat quality mode

Adds deterministic supported short grass, two-block tall grass and three flowers. Native pixel-run models provide real thickness; F2 switches between volumetric, flat and disabled presentation. Instanced prototypes reuse the approved texture array at every quality tier.

All 11 registered suites passed, covering 81 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [8bc8a30](https://github.com/Vallemoss/voxel-lab/tree/8bc8a30aee808be5f3df27ac2c4ebdd84e71d88c).

## 3.106 — Render animated water and lava with separate fluid surfaces

Adds seam-aware liquid meshes to complete visual columns, oriented eight-frame animations, emissive lava and transparent water. Opaque cells, collision and ray targets remain independent of fluid presentation. Dry spawn selection excludes liquid columns.

All 11 registered suites passed, covering 82 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [bad4064](https://github.com/Vallemoss/voxel-lab/tree/bad4064f9729bddaa078cacfa61f3a6333ec1380).

## 3.107 — Add animated waterfall foam and water impact ripples

Adds bounded impact detection for descending water meeting open pools. Transparent billboard foam and horizontal ripple animation reuse the approved native assets, update after edits and respect opaque depth.

All 11 registered suites passed, covering 83 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [0d45026](https://github.com/Vallemoss/voxel-lab/tree/0d45026dcbde41e9887b7dda30e684b3b57007bd).

## 3.108 — Validate surface materials, liquid effects and subterranean continuity

Adds a controlled 960x540 OpenGL fixture covering native texture tiers, volumetric/flat/off plants, transparent water, emissive lava, waterfall effects and animation. The regression runner includes this probe alongside rapid digging and vertical material continuity. Fixes submerged column bounds and removes per-frame fluid draw-list allocation.

All 11 registered suites passed, covering 84 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [e89d109](https://github.com/Vallemoss/voxel-lab/tree/e89d1095a88f62e50cfce128bb492e758d8e4319).

## 3.109 — Add moving-camera material oracles for streaming regressions

Introduces a 24-pose source-versus-GPU material probe, flat-tile depth auditing and a documented ten-stage stabilization plan. Baseline failures remain visible in raw records rather than being hidden by fog or counted as fixed.

All 11 registered suites passed, covering 85 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [97cfdff](https://github.com/Vallemoss/voxel-lab/tree/97cfdff6942f2081fc1160c4e3981a4b48ad0fae).

## 3.110 — Stitch surface LOD edges without artificial deep chunk walls

Removes the per-tile walls extending to bedrock. A native one-block perimeter shares exact boundary samples across all surface LODs, while coarser interior patches retain bounded geometry. Wall spans connect represented neighboring heights rather than an invented world-bottom skirt.

All 11 registered suites passed, covering 86 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [dd81bb7](https://github.com/Vallemoss/voxel-lab/tree/dd81bb7135d53dde9fb4ad9c130632d72ad7e893).

## 3.111 — Select exact-column ownership before submitting distant tiles

Completed exact columns now suppress the corresponding horizon tile on the CPU. The fragment shader no longer scans a fixed 32-column array, removing overlapping ownership and the previous shader-side column limit. Physical fallback clipping remains active until exact columns are committed.

All 11 registered suites passed, covering 86 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [70756cf](https://github.com/Vallemoss/voxel-lab/tree/70756cfa7e377c7b8955b2a6cd9d8c46420f9b5a).

## 3.112 — Prefetch full-height exact geometry around the camera

Gameplay maintains a camera-centered nine-by-nine column target with at least 64 blocks of horizontal margin, independent of the physical region center. Previous columns remain during replacement, with a hard 162-column cap. Legacy fixed fixtures retain their smaller explicit coverage. The moving material oracle must now pass with effects disabled.

All 11 registered suites passed, covering 87 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [4d99599](https://github.com/Vallemoss/voxel-lab/tree/4d99599bc50af0baf9265112b359ad1627337a55).

## 3.113 — Prioritize current-altitude mesh work within a soft frame budget

Vertical work now starts near the camera altitude and tracks every prepared slice explicitly, including empty slices that can receive edits. Full-column publication remains atomic. Interactive updates stop between meshes at a soft two-millisecond budget; initialization and deterministic bulk tests can explicitly remain unbudgeted.

All 11 registered suites passed, covering 87 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [5bbe649](https://github.com/Vallemoss/voxel-lab/tree/5bbe6495dd43eee3fe10d8b4e3fbffa36d3d7b30).

## 3.114 — Use density-based distant geometry for underground views

Underground views now request a separate four-block volumetric LOD, including genuine downward-facing cave ceilings and retained edits. Surface views keep native-perimeter height fields with a wider one-block detail zone. An eight/four-block depth hysteresis avoids mode oscillation. The oracle checks geometry distance as well as material; the obsolete cave camera is placed inside its actual excavation.

All 11 registered suites passed, covering 88 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [21f3dd7](https://github.com/Vallemoss/voxel-lab/tree/21f3dd7efedc246a3bea3b760549817be51c8e02).

## 3.115 — Reduce ground-cover density and make flower placement sparse

Ground cover now has one deterministic candidate per four-by-four cell, with half the cells selected. Most plants are short grass, tall grass is less common and flowers occupy only one selection in 32. Support queries include retained or generated cells through a separate bounded CPU cache, invalidated on edits.

All 11 registered suites passed, covering 89 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [850af7a](https://github.com/Vallemoss/voxel-lab/tree/850af7a00afac139f7625bf586adb289e534d8cb).

## 3.116 — Extend vegetation coverage with bounded volumetric and flat LODs

Gameplay preloads sparse vegetation to 104 blocks and fades it over 80-96 blocks. Volumetric plants blend into flat distant cards over 24-32 blocks using complementary screen-door masks. Only nearby instances enter the expensive model buffer; flat quality keeps cards throughout. The four-block anchor has a preload margin, and support is sampled beyond the physical window.

All 11 registered suites passed, covering 90 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [a146914](https://github.com/Vallemoss/voxel-lab/tree/a146914234415f346448989f44c3f5eeef0f9b4d).

## 3.117 — Reuse prepared vertical terrain fields in distant cave sampling

Distant volumetric columns now prepare height, material and cave-plane context once for the full signed vertical span, then overlay stored edits. The new bounded range sampler is checked cell-for-cell against existing sixteen-cell columns across legacy and current profiles. Source geometry and material acceptance remain unchanged; paired captures measure construction cost.

All 11 registered suites passed, covering 91 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [0aa8b08](https://github.com/Vallemoss/voxel-lab/tree/0aa8b08740aa5094ac989ef6b6c8c0b39ebeead9).

## 3.118 — Validate streaming coverage and preserve unbiased terrain depth

The durable GPU regression now checks source hit distance and material, moving-camera coverage, natural surface boundaries and the fallback-only ceiling beside a known-Air physical window. Solid ownership determines boundary clipping. Filled terrain no longer receives slope-dependent polygon offset; only selection lines receive a small clip-space bias. F9 distinguishes native coverage from distant loading.

All 11 registered suites passed, covering 92 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [9dc378f](https://github.com/Vallemoss/voxel-lab/tree/9dc378fbf7bec2e8a916b97a133a92525e8e5bad).
