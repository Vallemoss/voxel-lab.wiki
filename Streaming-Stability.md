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
