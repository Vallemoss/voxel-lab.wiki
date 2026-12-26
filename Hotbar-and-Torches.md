# Hotbar, torches and local lighting

Latest measured lighting acceptance is checkpoint 3.143 (clean source f45ebbc). Current HUD sizing is checkpoint 3.144: 40% of usable viewport width, one selected-slot pointer and independently scaled centered names. Checkpoint 3.142 adds a configurable near-only cave visibility cue and occluded body lighting; 3.141 provides approved bodies, cached volumetric fire and bounded analytic smoke. Historical sections below retain earlier implementation contracts.

Current HUD contract: [3.144](#3144---responsive-hotbar-and-one-selection-pointer) supersedes the sizing and label rules in the historical concept-faithful correction below. Its original frame, icons, numbers and selected-slot sprite remain intact.

Original Earth & Canopy art: aged metal, jade accents, oak, flax and warm fire. The approved creative palette has nine slots; a full inventory and character rig remain separate work.

## 3.129 — Add nine-slot selection and transient item names

Number keys 1–9 and fractional mouse-wheel steps select the creative palette while the cursor is captured. Activation absorbs held keys. Names use a 1.5-second timer with a final 0.3-second fade; focus pauses the timer. CPU regression tests cover wrap, fractional wheel input, invalid input and timer expiry. Torch selection is reserved until the placed-item implementation.

## 3.130 — Author native pixel hotbar and torch assets

GIMP-authored transparent runtime PNGs preserve the approved bronze/jade frame and oak/flax/copper torch palette. The hotbar uses a 344×56 logical grid. The tool atlas is native 32×32; the flame sheet contains eight distinct native 32×32 frames at 12 fps. XCF masters remain private in Git-ignored art/earth-canopy-ui. The UI grid is independent of environment texture quality. Asset tests validate PNG dimensions, RGBA encoding and animation metadata.

## 3.131 — Render the approved fantasy hotbar

The bottom-centered HUD uses an integer-scaled transparent GIMP frame, cached isometric previews sampled from the actual Low material atlas, nine numbers, amber selection cues and transient bitmap names. One blended quad draws the HUD; icons are not rerendered as 3D models every frame. Windows below 344×88 omit the bar rather than crop controls. A full inventory, menus and character rig remain deferred.

## 3.132 — Add supported non-cube torch block states

Appended IDs 11–15 encode the floor and four wall mounts without changing existing IDs or version-1 save records. New builds read older saves; older builds reject unknown torch IDs. Torches are non-collidable and do not hide adjacent cube faces. A slab intersection targets the actual torch body inside its DDA cell; selection bounds follow the shape. Placement requires a full opaque support and rejects ceilings. CPU tests cover ray misses through empty cell space, placement and all five saved states.

## 3.133 — Render solid torch bodies and the held item

One cached world batch renders floor/wall oak handles, charred heads, flax bands and copper mounts. The selected torch has a first-person model without requiring character animation. The registry refreshes after edits or a committed stream shift, rather than scanning world storage every frame. Geometry tests check native UV bounds, mount bounds and signed-coordinate lookup. The Low32 tool atlas is shared by held and placed models; higher tool tiers remain future art work.

## 3.134 — Animate held and placed torch flames

Eight alpha-cutout frames advance at 12 fps from active elapsed time, independently of render FPS. Placed flames face the camera; the held flame shares the first-person transform. All placed bodies and all placed flames each use one cached batch; a held torch adds one body and one flame draw. No per-torch CPU particle simulation, transparent sorting or mandatory bloom is introduced. The flame remains visible in raw/unlit art-inspection mode.

## 3.135 — Compute occluded skylight and RGB voxel emission

A graphics-independent 33³ local field stores four 0–15 channels: sky, red, green and blue. Direct sky requires an unobstructed column; six-neighbor propagation attenuates around corners and stops at opaque or unavailable cells. Torches, lava and the held torch seed emission. Complete replacement recomputation removes stale light after source removal. Tests cover sealed cavities, daylight, full separating walls, signed coordinates, unknown cells and held-source removal. This is voxel skylight plus emissive propagation, not a complete diffuse-bounce GI implementation.

## 3.136 — Apply cave occlusion and held-torch light in the terrain shader

The interactive renderer samples an occluded sky/RGB field and a cached 129×129 opaque-column roof map. The held torch participates as a moving emissive source; changing slots removes that source. Sky and local light are sampled on the air side of each face, preserving the four-byte terrain vertex format. Lava remains self-lit. F5 off or F7 off preserves raw/unlit inspection; normal lit caves receive only a small visibility floor when no sky or source reaches them. The detailed light field has a bounded 16-cell radius; distant LOD uses direct roof visibility, not full cave light propagation. Sun-direction shadow maps, diffuse bounce GI and higher tool tiers remain pending.

## 3.137 — Retain sky caches and remove unsupported torches

Breaking a known support removes adjacent mounted torches through tracked World mutations. Unavailable supports are retained until they can be queried. Geometry/light registries refresh after edits, reset or committed stream changes. Local lighting now uses four-cell anchors and invalidates only the edited roof column; moving emissive sources still follow the camera cell. An explicit full-invalidation control remains available for paired measurements in lighting_benchmark. CPU tests cover shared supports and unknown signed-region borders. The update path remains synchronous; measured costs and future work budgets must be reported rather than described as asynchronous.

The unallocated Natural-world lighting workload exposed repeated 3D density evaluation. A bounded 128-chunk cell cache now reuses exact generated/stored cells. In the same Release executable (RTX 2060, seed 1337, eight repeated invalidations), full cache invalidation had a 191.96 ms median versus 9.84 ms for one-column/neighbor-chunk invalidation. Cold initialization was 189–233 ms. This is a deliberately unallocated CPU-heavy fixture, not gameplay FPS; normal resident-world and idle-path measurements are separate. Both cache modes still passed the cave/removal GPU checks. Raw local observations: benchmark-results/lighting-3-137-cached.csv.

## 3.138 — Validate the hotbar and torch lighting integration

The durable GPU runner now covers HUD state/size behavior and sealed-cave, placed-source, held-source and exact-removal rendering. Placed torches use the same projection as terrain; the held model has a separate compact first-person presentation. The HUD reserves space for optional diagnostics and restores texture, blend and depth/cull state. Release, Debug, data-only and mesh-demo builds keep CPU assertions active. The test inventory contains 108 C++ cases plus asset/capture-tool suites. Native assets and private XCF masters are retained; no character rig or full inventory is required. Advanced indirect GI, directional shadow maps, smooth voxel light reconstruction and asynchronous/budgeted light jobs remain future measured work.

## 3.139 - Restore bounded lighting continuity

Exterior heightfield tiles now retain explicit provenance through GPU upload. Their coarse 2/4-block patches can lie below unrelated exact roof columns; those exterior tiles receive direct skylight without testing the synthetic patch against exact roofs. Density/cave horizon tiles retain occlusion, including during mixed asynchronous tile transitions. Detailed voxel faces still query the adjacent air side. Native plant crowns sample their placement root rather than drifting into uphill roof columns.

The roof footprint is now 209x209, covering the complete 96-cell plant visibility range and four-cell anchors. It stores 43,681 columns / 174,724 bytes, compared with the earlier 129^2 map. A four-cell horizontal shift reads exactly 836 new columns; unchanged idle calls rebuild nothing. The exact-cell cache remains bounded at 128 chunks. Cold and full-invalidation work grows with this footprint; no performance improvement is claimed.

Eight local light taps are reconstructed only through connected air corners. Occupancy is separate from CPU radiance and encoded in reserved sky bit 4 on GPU upload. An exhaustive CPU cube-graph test proves four connectivity iterations suffice; GPU tests cover a full separating wall, disconnected diagonal pockets, the longest four-edge detour and unequal RGB levels across cell boundaries. RGB is never temporally blended or faded at the field shell. Outside local reconstruction support, exterior LOD uses a no-texture-read sky path; other geometry uses conservative roof visibility.

Scattered sky converges to the finite roof fallback in a four-cell spatial shell. Anchor publication blends previous/current **sky only** over 0.15 active seconds. Rapid ordinary anchor changes queue until the current presentation settles; held-source cells can still rebuild current RGB. Geometry edits and successful resets discard history immediately. Anchor teleports greater than eight cells on any axis intentionally reset it. Focus/minimize contributes zero active time. The deterministic covered-point probe reports sky 255 before publication, 255 on its first frame, 127 at its midpoint and 0 after convergence. This smooths a bounded presentation transition; it does not create stable world-global indirect illumination.

Release acceptance includes 13 CTest groups / 110 enumerated C++ cases, the original concept-pixel HUD runner, and the expanded torch/lighting GPU runner. Source removal, held-source removal, signed borders, opened/restored roofs and exact sealed-cave framebuffer restoration remain covered. A fixed camera viewing actual 96x64 stepped terrain and native plant prototypes produces identical daylit frames at six signed light anchors (-4, 0, 4, 28, 36, 64); it also requires positive daylight brightness, so identical darkness cannot pass.

Source [7c12ccf](https://github.com/Vallemoss/voxel-lab/tree/7c12ccf2416c9760a7c381ee96dbd0aed79399da) passed the clean-source GPU recapture. [Machine-readable acceptance and bounds](data/lighting-continuity-3-139.json) identify binary/image hashes and test scope.

![Fixed-camera daylight steps and native plants](images/daylight-lighting-3-139.png)

Preliminary observations, collected during implementation rather than a final controlled benchmark: scoped 960x540 cave GPU median increased from 0.0353 to about 0.0931 ms. The larger roof map increased unallocated cold initialization from about 193 to 412 ms and warm full invalidation from about 186 to 414 ms; one-column invalidation changed from about 10.88 to 12.55 ms. Resident one-column observations were about 4.76 and 5.79 ms. These are synchronous workload observations with potentially concurrent authoring activity, not gameplay FPS or clean-source comparative performance claims. The final acceptance phase will repeat controlled median/tail measurements, including moving anchors and transient sky-history cost.

Remaining limits: static/emissive propagation retains the 33^3 domain and does not import sources outside that domain; scattered skylight beyond it is conservative. Sky presentation may retain an anchor for up to 0.15 active seconds. One-cell interpolation and temporal presentation are not diffuse-bounce GI, sun shadow maps or artistic cave-readability approval. No ambient floor or torch color calibration changed here. Model/texture fidelity, volumetric fire and smoke remain subsequent checkpoints.

## 3.140 - Integrate the approved torch body

The runtime now imports the approved Astra `TorchModel.inc` and native `torch_low.png` unchanged. The floor body has 67 quads and the authored wall body has 85, including its 16.5-degree rigid tilt and bracket. East is canonical; South, West and North use quarter-turn yaw only. The former procedural three-ring body and wall shear are removed. Each triangle normal is derived from the actual exported geometry; held roll transforms its normals as well. Raw F5/F7 inspection preserves body artwork without the optional form cue.

The body and fire visual bounds drive held-item translation and, when necessary, scale. CPU checks cover UV range, all five selection/support bounds, nondegenerate triangles, normalized geometric normals and five viewport aspects. GPU checks exercise all five mounts and all eight current animation frames in front of and behind terrain, plus all eight frames at exact 960x540, 640x360, 1920x1080 and 360x640 offscreen viewports. These test the renderer's projection and pixels; they do not claim native desktop window-resize/event validation. The original concept-pixel HUD check remains unchanged.

![Approved body in the running renderer](images/held-model-3-140.png)

[Body integration evidence and source hashes](data/torch-body-3-140.json) identify the exact source and runtime scope.

The screenshot contains the old billboard fire: flame fidelity, volume and smoke are explicitly outside this body's checkpoint. The exported future flame arrays are retained unchanged with the model include, but are not rendered yet. Blender/GIMP masters and private authoring metadata remain outside tracked runtime files. Runtime asset hashes are validated by the UI asset suite and recorded in `assets/ui/manifest.json`.

## 3.141 - Render cached volumetric fire and bounded smoke

Eight authored closed flame meshes now replace the camera-facing quad. The 186-259 quads per frame share one immutable prototype VBO (330,624 bytes); world sources supply only cached attachment instances. Animation selects a cached vertex range at 12 fps. Full-sheet UVs are absolute and are never remapped by frame in the shader. Closed counterclockwise surfaces use back-face culling. Fire remains world-up on every wall mount; the held flame translates/scales from its transformed attachment without inheriting the body's roll. CPU rays through the actual head triangles prove attachment overlap for all five mounts and eight frames.

Smoke has its own four-frame straight-alpha path; authored alpha never reaches the old fire cutout threshold, so it is not passed through that cutout shader. Depth testing remains enabled and depth writes are disabled during smoke. Sprites sort from far to near and GL state is restored, including caller blend factors, depth test/write, culling/front-face mode, program, VAO, array buffer and active texture. World smoke is drawn before the held overlay. F5 off hides smoke and preserves the fire/body for raw inspection.

| Budget | Current limit |
| --- | ---: |
| Nearby selected sources, including held | 24 |
| Simultaneous sprites, including held | 48 |
| Live sprites per source | 2 |
| Authored lifetime | 0.86 active seconds |
| Spawn interval | 0.52-0.78 active seconds |
| Distance fade | 20-24 cells |
| Smoke stream buffer | 6,912 bytes |

Fire renders all registered active placed sources; its triangles scale with their count. Only smoke is limited to 24 selected sources. The helper scans the cached placed-source registry in O(N), selects the nearest eligible sources with fixed arrays, and analytically evaluates bounded particle slots. It does not allocate particle objects or voxelize meshes per frame. When held smoke is active, it reserves one source and two sprites from the same global budget. Source rank 24/25 can change abruptly; the distance fade does not make that rank transition continuous. Coordinates/orientation seed each source's emission phase, so a source never inherits another source's aged puffs. A newly placed source intentionally joins its stable phase with already-aged sparse puffs; this is a presentation effect rather than physical combustion simulation. Removing a source removes its smoke immediately.

The visual clock is unwrapped active time. Focus/minimize adds zero time, and each render stall contributes at most 0.25 seconds. CPU checks compare 30/60/144-fps partitions at the same accumulated time, repeated timestamps, invalid input, source removal/caps and the former 3600-second wrap boundary. Frame selection tolerates sub-nanosecond floating accumulation error at exact frame boundaries.

[Source, asset hashes, acceptance and budgets](data/torch-fire-smoke-3-141.json) record the checkpoint scope.

![Volumetric fire and sparse smoke in the runtime](images/held-fire-smoke-3-141.png)

GPU acceptance covers all five mounts, all eight fire frames and eight viewing angles; front/hidden terrain depth; all eight frames at four exact viewport sizes with smoke both off and on; visible smoke pixels; and hostile inherited GL state. Those offscreen tests prove renderer pixels/projection, separately from native window event behavior. The Low32 source PNGs and model include remain byte-identical to the approved exports. Cave material/readability calibration is the next checkpoint.

## 3.142 - Calibrate dark but readable nearby caves

A configurable `Environment::caveVisibility` presentation cue defaults to 0.045 in linear illumination. It fades from four to eighteen cells, with restrained face/view orientation cues. Setting it to zero disables it. It does not seed sky/RGB, alter propagation, pass through walls or provide distant daylight. The physical sealed-cave light field remains dark. Raw F5/F7 output bypasses it, and directly daylit exterior pixels are unchanged.

Held and placed torches share RGB levels 15/14/12, verified by equal propagated fields. The existing emission exponent and lava levels 15/7/1 are preserved; no global RGB whitening changes other sources. Body materials now sample the same shared occluded-light reconstruction as terrain, with world-space held normals and complete restoration of touched texture bindings. The body is not self-emissive; the flame remains emissive. The held body samples the camera's local field as a bounded first-person approximation.

A fixed 960x540 cave fixture reconstructs geometric regions from depth: near floor, near side wall, distant geometry and the opening. Without a torch, their mean RGB8 values are 13.97, 5.09, 2.48 and 188.24 respectively. These are region observations, not a global brightness target. The held source increases nearby floor visibility with an R/G ratio of 1.28; material-specific G/R is 0.729 for stone and 0.834 for grass. Tests require material separation, nearby improvement and a darker distant region. Source removal restores the original image exactly; disabling the presentation cue lowers the near floor, while raw/daylit controls remain identical.

![Calibrated cave with held torch and the approved HUD](images/cave-held-hud-3-142.png)

These captures establish this fixture's presentation and structural contrast. They do not establish accessibility on every monitor, physically correct global illumination or universal artistic approval. The dark distant cave remains intentionally difficult to read. Editable Astra masters and authoring scripts are retained privately at `art/earth-canopy-ui/torch-faithful-rebuild`; Git ignore and an empty tracked-art inventory were verified. Runtime PNGs and the generated mesh include remain the public exports; a path-specific Git attribute preserves the include bytes across checkouts.

## 3.143 - Measured acceptance and remaining synchronous cost

The versioned common harness links unchanged clean engine objects from historical `7b64b2e` and final `f45ebbc`. Each executable's SHA256, identical harness hash, compiler/link commands, terrain/tool PNG hashes, clean BuildInfo and OpenGL environment are preserved in [raw samples and provenance](data/lighting-acceptance-3-143/summary.json). The harness compiler is `tools/compile_lighting_acceptance.py`; no historical source edit is required. Captures ran sequentially with no other agent builds/renders. User applications remained open. These short workload series are not gameplay FPS or a long-session reliability study.

**Material limitation:** rebuilding the complete 209^2 roof footprint remains synchronous and can cause visible hitches: current resident full rebuild median 354.66 ms / maximum 401.86 ms; unallocated median 415.25 ms / maximum 448.94 ms. Correctness was preserved at additional CPU/GPU cost. A bounded asynchronous column job is future work; the current implementation is not described as asynchronous or faster.

| Resident CPU workload (ms) | Historical median | Current median | Current p95 | Current p99/max |
| --- | ---: | ---: | ---: | ---: |
| cold | 126.3460 | 352.9410 | 368.0970 | 368.0970 |
| full | 124.3975 | 354.6560 | 376.0350 | 401.8580 |
| column | 3.0747 | 5.2663 | 6.0617 | 6.3995 |
| move | 7.9326 | 13.0575 | 14.2832 | 14.5309 |
| held | 2.6646 | 2.5245 | 4.6191 | 5.1229 |
| idle | 0.0002 | 0.0002 | 0.0004 | 0.0060 |

Cold has three samples; warm modes have 32, except move/held with 31 actual rebuilds. Raw sample zero is retained but excluded only when it reports zero rebuilds. CPU times include acquisition, propagation and texture publication. Alternating four-cell X shifts read 516 historical versus 836 current new columns. Idle performs no rebuild. Unallocated series and all host timings are retained in the raw data.

| Scoped GPU workload (ms) | Historical median | Current median | Current p95 | Current p99 | Current max |
| --- | ---: | ---: | ---: | ---: | ---: |
| terrain_legacy | 0.0803 | 0.0534 | 0.0777 | 0.0860 | 0.0864 |
| terrain_occluded | 0.1050 | 0.1820 | 0.2310 | 0.2355 | 0.2356 |
| terrain_transition | 0.1050 | 0.2336 | 0.2897 | 0.3195 | 0.3241 |
| effects_held | 0.1178 | 0.1618 | 0.2388 | 0.2560 | 0.2643 |
| effects_one | 0.0634 | 0.1064 | 0.1185 | 0.1194 | 0.1208 |
| effects_many | 0.0661 | 0.1136 | 0.1253 | 0.1270 | 0.5853 |

Each GPU mode has 160 samples after 16 warmups at 960x540, FOV 45, phase 0.5, VSync off on the recorded RTX 2060/driver. Blocking elapsed queries measure GPU work; CPU field updates and HUD are excluded. Terrain-only uses identical 780-face cave geometry and terrain atlas, with no local RGB source and the presentation cue disabled. `terrain_transition` aliases the current field as history at alpha 0.5: it measures duplicate-history shader work, not actual anchor movement. Historical code has no history path.

Effects modes add held, one placed or sixteen placed torch/effect passes over the same fixed sealed field. Registry changes deliberately do not rebuild terrain or lighting in this microbenchmark. Their historical/approved artwork and geometry differ, so these totals account for added quality, not equivalent-output optimization. Do not subtract them from a separate terrain row. Current held/one totals are 2,092 triangles, five draws and one smoke sprite. Sixteen sources total 10,080 triangles, five draws and twenty smoke sprites. Fire instances every active registered source; the 24-source cap applies to smoke. Global fire triangles scale with placed sources.

![Measured median costs with p95 whiskers](images/lighting-costs-3-143.svg)

![Final clean-source runtime capture](images/final-held-hud-3-143.png)

The final capture is tied to the actual clean Release torch GPU executable hash in the evidence; earlier phase previews retain their development scope.

The clean Release durable runner passed all ten named checks, including the 13 CTest groups, original HUD pixels, expanded torch/light/ROI tests, streaming coverage, liquid/feature integration, cave shaft/ceiling, rapid edits, horizon borders and vertical material continuity. Release, Debug, data-only and mesh-demo each passed all 13 CTest groups. [Configuration logs and metadata](data/lighting-acceptance-3-143/matrix.json) retain the exact scope; Release passed the complete GPU battery, and Debug/mesh-demo also passed the original HUD and complete expanded torch GPU checks. A final README-only descendant 33453a6 was reconfigured/rebuilt clean and passed HUD/torch smoke checks; performance remains attributed to preserved ancestor f45ebbc. The case inventory is 111 registered cases plus three standalone C++ checks (114 total), and four Python CTest groups. Editable Blender/GIMP masters remain private and ignored; runtime exports stay tracked and hash-pinned.

## Measurement scope and current limits

Interactive geometry counters include world and held torch draws; HUD and statistics-panel passes are excluded. The 33^3 current light field and at most one previous sky field use bounded four-cell anchors; RGB always follows the current field. The 209^2 roof map covers the complete plant visibility footprint. Exterior heightfield and density/cave LOD have separate sky contracts. Placed models follow active World residency. Light rebuilds remain synchronous, with a real cold/full-invalidation penalty. Stable streamed indirect skylight, budgeted jobs, general block states, character hands and a full inventory remain separate work.

## Clean-source acceptance and measurements

Source [1bd57ab](https://github.com/Vallemoss/voxel-lab/tree/1bd57abbdc8865b2c4b0ff27ab233ac74dbc150e), Release, clean configuration snapshot; NVIDIA RTX 2060, driver 621.47. All 10 durable CPU/GPU runner checks passed. The 13 CTest groups passed separately in Release, Debug, data-only and mesh-demo. Both dedicated HUD/torch graphics tests passed in Debug as well. [Machine-readable evidence](data/torch-lighting-3-138.json) includes scopes, binaries, repeated observations and provenance.

![Lighting workload controls](images/torch-lighting-3-138.svg)

| CPU workload | Full cache invalidation | Edited-column invalidation |
| --- | ---: | ---: |
| Unallocated Natural terrain | 187.24 ms | 9.53 ms |
| Resident terrain regions | 124.66 ms | 3.09 ms |

CPU values are medians of the three per-run medians, with eight forced invalidations per mode and no terrain change. Resident and unallocated cases must not be combined. Cold initialization is reported in the evidence and excluded from these warm-update medians. Cache retention does not remove the synchronous-update limitation.

The same sealed 960×540 cave geometry took 0.0277 ms with legacy lighting and 0.0348 ms with occluded lighting in the scoped GPU test. Each mode has 100 samples after 16 warmup draws; VSync is off. Blocking query retrieval is outside GPU elapsed time. This measures drawFrame, excluding HUD/torch-model passes and CPU field updates; it is not a gameplay FPS claim.

![Approved HUD and held torch in the running renderer](images/torch-hotbar-3-138.png)

| Sealed cave without a source | Same cave with the held source |
| --- | --- |
| ![Sealed darkness](images/torch-cave-dark-3-138.png) | ![Held torch emission](images/torch-cave-held-3-138.png) |

Removing the source restores exactly the previous dark framebuffer. Opening the roof increases skylight; closing it restores darkness. Signed-border source removal and front/behind-wall depth behavior are covered by the GPU regression.


## Concept-faithful hotbar correction

The initial runtime frame simplified the approved artwork too heavily. The current frame and all nine icons/numbers are extracted from the approved lower concept bar in GIMP. Retained opaque pixels preserve their original RGB values; the PNG has real exterior alpha. The source artwork remains 1328×208 without offline downsampling. At that historical checkpoint, runtime layout used an integer-scaled 332x52 logical grid, displaying the bar at 664x104 in a 960x540 window. Checkpoint 3.144 replaces that sizing rule as documented below.

| Asset | Dimensions | Role |
| --- | --- | --- |
| assets/ui/hotbar_frame.png | 1328×208 | Neutral frame with original icons/numbers |
| assets/ui/hotbar_selection.png | 120×176 | Original selected frame and pointer, translated between slots |
| assets/ui/hotbar_names.png | 384×720 | Nine separate 80px name cells using Georgia Bold |
| assets/ui/hotbar_concept_isolated.png | 1328×208 | Isolated original selected-9 artwork and GPU comparison reference |

Only the previous ninth-slot border is neutralized from its neighboring neutral border. The selected sprite restores the original frame wherever it is applied. The name remains visible for 1.5 seconds after a slot change and fades during the final 0.3 seconds. At that checkpoint, label cells were clamped inside the HUD width; checkpoint 3.144 permits them beyond the bar while keeping them inside the usable viewport.

The renderer draws two quads while idle and a third while the name is visible. Source images remain immutable on the GPU: switching selection or fading a label changes uniforms, not CPU raster pixels or texture uploads. Explicit texel addressing makes the sampling grid deterministic. The shader restores inherited texture, blend, program, VAO, depth and cull state.

Asset tests verify PNG checksums, RGBA dimensions, pixel hashes, transparent corners and opaque slot interiors. The OpenGL test compares the selected-9 result with the isolated approved crop, compares all nine selections with their source layers and exercises small/large window layouts and GL-state restoration. Release CTest and HUD/torch GPU checks passed; the HUD check also passed in Debug and mesh-demo.

GIMP XCF masters, the original approval board and extraction scripts remain private under art/earth-canopy-ui. This correction does not change torch behavior, world generation or the existing lighting measurements.

![Original concept extracted as a transparent PNG](images/hotbar-concept-isolated.png)

![Corrected hotbar in the running renderer](images/hotbar-concept-runtime.png)

The correction is published in source [7b64b2e](https://github.com/Vallemoss/voxel-lab/tree/7b64b2e7b43f3a61ca482beff45235412b539658); the final Release HUD comparison passed after reconfiguration with matching clean-source metadata. [Fidelity evidence and asset hashes](data/hotbar-concept-fidelity.json) identify the exact PNG exports.

## 3.144 - Responsive hotbar and one selection pointer

The bar now targets 40% of the usable framebuffer width, after subtracting the statistics panel's reserved right-hand area. It measures 768px at 1920px, 512px at 1280px and 384px at 960px when no area is reserved. Aspect ratio is retained, with the existing 8px bottom margin. Very short viewports can constrain the width further; the bar remains hidden below 352px usable width or 88px height.

The source frame, icons, slot numbers and selected-slot sprite retain their approved PNG pixels. Only the lower secondary arrow in the name cells was removed: 729 formerly visible alpha pixels across the nine cells. The original pointer attached to the selected slot remains. Name plates are centered over the selected slot, clamped only to the usable viewport, and scaled independently of a small bar. A minimum source scale of 0.5625 keeps the existing glyphs at about 12 framebuffer pixels. The 1.5-second display and final 0.3-second fade are unchanged. This is a narrow asset correction, not a new HUD design.

`HotbarLayout.hpp` supplies the shared CPU layout contract. The new render regression checks fractional width, label centering, viewport bounds and the hidden-size threshold. The OpenGL test renders into four actual framebuffer objects (1920x1080, 1280x720, 960x540 and 640x360), covering nine slots, three label opacities and two reserved widths: 216 compositions. It compares sampled source pixels and retained concept artwork, exercises inherited GL state and can export PPM captures. Asset tests pin the revised name-cell RGBA hash and require the former lower-arrow rows to be transparent.

The accepted development preview and local captures are under the ignored `benchmark-results/hud-3-144-final` and `benchmark-results/hud-3-144-scene` directories; private authoring masters remain under `art/`. These changes do not modify terrain generation, physics or lighting. The measured 3.143 lighting limits still apply. See [reference analysis and the provisional next ten stages](Worldgen-Reference-Study#comparison-and-engineering-review-2026-12-26).

![Responsive hotbar in a 1920x1080 offscreen framebuffer](images/hotbar-responsive-3-144.png)

This isolated HUD capture uses a flat test background, not a gameplay scene or a performance measurement. [Asset hashes, alpha-mask scope and capture provenance](data/hotbar-responsive-3-144.json) preserve its evidence.

Final source [0a1b849](https://github.com/Vallemoss/voxel-lab/tree/0a1b849fec051b947b24f2a40fbd052d76b27fbd) was reconfigured and rebuilt in Release with matching clean BuildInfo metadata. HUD and expanded torch/lighting GPU checks passed; the HUD runner checked 12,674,187 pixels across its 216 compositions. The documented PNG is RGB-identical to the final clean 1920x1080 framebuffer capture. All 13 CTest groups passed before the commit with identical implementation bytes (112 registered C++ cases plus three standalone checks). This 3.144 validation does not repeat the historical four-configuration matrix or establish new performance results.
