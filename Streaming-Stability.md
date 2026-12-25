# Streaming stability and visual coverage

## Investigation and acceptance plan

The supplied 73-second recording was inspected visually. At 26-53 seconds, dense vegetation surrounds the player while more distant terrain changes representation. The cave screenshot shows a rectangular distant representation inside a volumetric view. No audio was used for this diagnosis.

The code creates per-tile walls down to Y=-256, clips the horizon with physical-window bounds and a fixed 32-column shader list, stages full columns from bottom to top, and limits vegetation to 24 blocks with one candidate in eight cells. These are independently testable causes, not a single unspecified LOD issue.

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

The earlier cave test checked depth alone; a fictitious height-field wall can satisfy that test. The new 24-pose fixture independently checks the material of the first solid along the source ray, with lighting/fog disabled. Its initial mismatch report is a baseline observation, not a successful correctness result.

## Acceptance contracts after 3.118

- Native editable geometry: a camera-centered nine-by-nine column target, spanning Y=-256 through Y=+256. Completed columns own their entire XZ footprint. A staging column is published atomically; previous coverage is retained until the new target is ready.
- Surface fallback: native one-block perimeter at every LOD; steps 1, 2 and 4 apply only to the interior. No artificial bedrock skirts. Interior detail remains native through eight chunks, then reduces at sixteen chunks.
- Underground fallback: four-block volumetric density cells with true material layers and downward faces. Enter below eight blocks of cover; leave below four blocks of cover. This distant representation is approximate and does not replace nearby native geometry, collision or editable state.
- Vegetation: deterministic sparse support, mostly short grass; flat silhouettes reach 96 blocks with an 80-96 block screen-door fade. In 3D mode, model/flat coverage transitions complementarily between 24 and 32 blocks.
- Depth: filled terrain writes unbiased geometric depth. A small bias is applied only to selection lines, which retain depth testing.
- Diagnostics: title pending counts refer explicitly to distant terrain. F9 also prints exact-column targets and pending vertical slices.
- Durable GPU acceptance: source material and hit distance, cave roof ownership at a known-Air boundary, a moving camera across four column boundaries, and native natural-surface material checks. Native and distant-coarse tolerances are reported separately. Approximate far-grid differences are recorded rather than hidden.
