# Streaming stability and visual coverage

## Investigation and acceptance plan

The supplied 73-second recording was inspected visually. At 26-53 seconds, dense vegetation surrounds the player while more distant terrain changes representation. The cave screenshot shows a rectangular distant representation inside a volumetric view. No audio was used for this diagnosis.

The pre-fix implementation created per-tile walls down to Y=-256, clipped the horizon with physical-window bounds and a fixed 32-column shader list, staged full columns from bottom to top, and limited vegetation to 24 blocks with one candidate in eight cells. These are independently testable causes, not a single unspecified LOD issue.

| Checkpoint | Focus | Acceptance |
| --- | --- | --- |
| 3.109 | Route/material baseline | Independent source ray compared with GPU material |
| 3.110 | Surface tile boundaries | Flat tiles contain no artificial deep walls; shared edges agree |
| 3.111 | Representation ownership | Completed exact columns exclude matching horizon draws |
| 3.112 | Camera-centered exact coverage | Nearest solid neighbor is resident before approaching the old window edge |
| 3.113 | Altitude-prioritized work | Visible-height slices precede distant vertical slices |
| 3.114 | Cave far representation | Coarse volume samples real density and correct ceiling materials |
| 3.115 | Vegetation distribution | Lower normalized density, rare flowers, deterministic support |
| 3.116 | Vegetation reach and LOD | Wider coverage, bounded 3D work and gradual transitions |
| 3.117 | Measured optimization | Equivalent geometry/material results with bounded work |
| 3.118 | Final acceptance | Clean routes, cave views, edits and controlled captures |

The earlier cave test checked depth alone; a fictitious height-field wall can satisfy that test. The new 24-pose fixture independently checks the material of the first solid along the source ray, with lighting/fog disabled. The material-only baseline reported zero wrong materials even where wall depth was incorrect. Adding independent hit distance exposed the missing acceptance condition.

## Acceptance contracts after 3.118

- Native editable geometry: a camera-centered nine-by-nine column target, spanning Y=-256 through Y=+256. Completed columns own their entire XZ footprint. A staging column is published atomically; previous coverage is retained until the new target is ready.
- Surface fallback: native one-block perimeter at every LOD; steps 1, 2 and 4 apply only to the interior. No artificial bedrock skirts. Interior detail remains native through eight chunks, then reduces at sixteen chunks.
- Underground fallback: four-block volumetric density cells with true material layers and downward faces. Enter below eight blocks of cover; leave below four blocks of cover. This distant representation is approximate and does not replace nearby native geometry, collision or editable state.
- Vegetation: deterministic sparse support, mostly short grass; flat silhouettes reach 96 blocks with an 80-96 block screen-door fade. In 3D mode, model/flat coverage transitions complementarily between 24 and 32 blocks.
- Depth: filled terrain writes unbiased geometric depth. A small bias is applied only to selection lines, which retain depth testing.
- Diagnostics: title pending counts refer explicitly to distant terrain. F9 also prints exact-column targets and pending vertical slices.
- Durable GPU acceptance: source material and hit distance, cave roof ownership at a known-Air boundary, a moving camera across four column boundaries, and native natural-surface material checks. Native and distant-coarse tolerances are reported separately. Approximate far-grid differences are recorded rather than hidden.

## Clean final captures

Source [9dc378f](https://github.com/Vallemoss/voxel-lab/tree/9dc378fbf7bec2e8a916b97a133a92525e8e5bad). Three clean Release runs on the RTX 2060 used hidden 320 x 180 framebuffers, Low textures, requested swap interval zero and serialized OpenGL timing queries. Material/depth checks disable visual effects. This is a deterministic rendering/streaming acceptance fixture, not an interactive FPS benchmark. GPU utilization/temperature snapshots are retained in the data. Background applications and CPU frequency were not controlled; the medians describe this session.

| Check | Result |
| --- | --- |
| Run 1: source ray checks | 348 checks, 0 mismatches |
| Run 1: 901 moving-camera updates | 0 missing native 3 x 3 neighborhoods |
| Run 1: approximate far-grid differences | 1; recorded separately from native acceptance |
| Run 2: source ray checks | 348 checks, 0 mismatches |
| Run 2: 901 moving-camera updates | 0 missing native 3 x 3 neighborhoods |
| Run 2: approximate far-grid differences | 1; recorded separately from native acceptance |
| Run 3: source ray checks | 348 checks, 0 mismatches |
| Run 3: 901 moving-camera updates | 0 missing native 3 x 3 neighborhoods |
| Run 3: approximate far-grid differences | 1; recorded separately from native acceptance |

A temporary diagnostic trace isolated the single far-grid difference at eye (24, -64, 0), pitch 30 degrees, pixel (160, 30). Both source and GPU identify Stone at a reference distance of 120.31 blocks; ray hit distance differs by 13.31 blocks in the four-block volumetric approximation. This does not pass the native-distance criterion and is recorded as a remaining distant-LOD limitation, not a fully resolved case. [Trace provenance](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/far-lod-observation-3-118.json).

Native hit-distance tolerance is 0.1 block, allowing the independent source ray step and depth-buffer precision. Coarse distant central rays use an 8.1-block limit. The small CPU grid is approximate outside native coverage; its differences are explicitly counted. Neither tolerance certifies every camera position or every generated world.

The original 24-pose capture had 14 roof-depth errors above one block, with a maximum error of 75.51 blocks. Every final run has zero errors above one block in those same 24 central poses. The old capture used an instrumentation-only dirty tree and is retained as a bug reproduction, not as a clean performance comparison.

![Roof correctness](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/streaming-3-118-errors.svg)

### Equivalent-work optimization

Three alternating before/after runs compare the clean 3.116 and 3.117 executables. All 24 per-pose material IDs, triangle counts and native column counts match. Median total host construction over the route is 584.049 ms before and 546.661 ms after. Construction includes native/far CPU work and driver upload calls; it excludes the subsequent draws and query waits. No gameplay-FPS speedup is inferred.

![Equivalent construction](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/sampling-3-117-route.svg)

| Profile | Sixteen-cell slices, ms | Prepared range, ms |
| --- | ---: | ---: |
| natural | 7.0886 | 0.4093 |
| reaches | 0.4356 | 0.1301 |

CPU-only medians use two warm-up rounds and nine alternating measured rounds per method, sampling 36 columns of 513 cells. Checksums match within each profile. Legacy and current profile cells also pass exhaustive range-versus-slice regressions.

![Prepared vertical fields](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/vertical-range-3-117.svg)

### Captured output

![Cave ceiling](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/streaming-3-118-cave.png)

![Natural terrain and vegetation](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/streaming-3-118-vegetation.png)

[Final metadata and raw samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/streaming-3-118.json) · [Paired construction data](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/sampling-3-117.json) · [CPU sampling rounds](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/vertical-range-3-117.json) · [Original bug reproduction](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/streaming-baseline-3-109.json)

## Repeat the durable battery

From the project root, after building the selected configuration and terrain_gpu_tests, use a new output directory:

```powershell
python tools/run_regressions.py --build-dir build/release --gpu --require-clean --output benchmark-results/streaming-validation-01
```

The script never overwrites an existing capture. Reconfigure and rebuild after a commit only when a capture must identify that clean revision. Normal local coding does not require a fresh benchmark after every documentation edit. CPU suites, streaming/material/depth, rapid editing, borders, water effects and texture tiers remain separate checks.
