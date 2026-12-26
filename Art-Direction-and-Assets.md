# Art Direction and Assets

## Visual commitments

| Area | Direction |
|---|---|
| Blocks, furniture and similar assets | Pixel art at Low16, Medium32 or High64 texels per full block face. |
| Characters, equipment and tools | Planned Low32, Medium64 and High128 texture tiers. |
| World objects | Volumetric models, including flowers, stairs, rails and item previews. |
| Characters and skins | Detailed silhouettes and raised layers with thickness. |
| Animation | Expressive poses, weight shifts, anticipation, follow-through and smooth transitions. |
| Lighting | Optional directional lighting, sky and fog, with further shadow and atmosphere work planned. |

Actions & Stuff and Fresh Animations inform movement. 3D Skin Layers informs skin volume. Project models, textures, rigs and animations are original.

## Current environment pipeline

The approved ImageGen concept provides the material shapes and palette. GIMP crops each swatch and samples Low16, Medium32 and High64 independently. Narrow border corrections make the tiles repeat while preserving the central 76.5625% exactly. [Reference recovery](Texture-Reconstruction) records the source stage and [tile continuity](Texture-Atlas) records the current exports and measurements.

Runtime uses one padded atlas PNG per quality under `assets/textures/{low,medium,high}/atlas.png`. The manifest includes twelve tiles, with four active layers for grass side, grass top, dirt and stone. The other eight are prepared references for future gameplay. Low is the default. `--textures medium` and `--textures high` select higher environment tiers.

Private XCF masters and pre-correction exports remain under `art/earth-canopy-seamless/`. The approved concept and original crops remain under `art/earth-canopy-reference/`. The ignored art directory needs a separate private backup. Public checkout requires only the runtime exports.

Review uses native size, nearest-neighbor enlargement, repeated tiles and an in-game material view. PNG export is lossless. F5 disables optional lighting, sky and fog for raw-art inspection. Lighting intentionally changes the rendered colors.

Earlier Aseprite-authored 64px and 16px tiles remain historical private studies. They were superseded by the approved reference-derived pipeline.

## Decoder and ownership

The stb header, license and pinned source record stay under `external/stb/`. Exactly one translation unit enables STB_IMAGE_IMPLEMENTATION with STBI_ONLY_PNG. The shared decoder and atlas extraction are CPU-only. Renderer owns the OpenGL texture array. Third-party notices remain intact.

## Expanded approved material atlas

The atlas now contains 69 active layers at each native tier. Original grass, dirt and former stone artwork remain unchanged; the former stone appears as Cobblestone. Smooth Stone uses the first approved new concept. The second smooth-stone variant stays private and unused. Oak planks, fully liquid lava, vertical water/lava flow and transparent foam/ripple frames extend the original reference direction. Six animations contain eight frames each. Plant assets include one-block grass, two stacked tiles for two-block tall grass and three flowers. Their rendering follows in the surface-feature stage.

Near vertices still occupy four bytes: each axis uses five bits, UV uses two, normal uses three and material uses eight. Material IDs now address the larger array without increasing the vertex stride. The private masters, alternate stone and reproducible frame scripts remain under ignored art/earth-canopy-surface. PNG exports reopen pixel-identically in GIMP.

## Surface vegetation

F2 cycles volumetric, off and flat vegetation. Short grass, two-block tall grass and three flowers use the approved alpha-cutout artwork. Volumetric prototypes extrude native Low pixel runs into crossed block reliefs; flat mode uses crossed cards. The same geometry supports all texture tiers. Five instanced draws bound submission cost; instances refresh on four-block movement, vertical relocation, mesh commits and edits. Placement requires stored Grass and two available Air cells. Plants are decorative and are not inventory or collision objects yet. The local 24-block radius is independent of terrain view distance.

## Animated liquid presentation

Water and lava have separate eight-frame surface and vertical-flow sequences, selected by face orientation. Terrain fluid cells produce a separate mesh: adjacent equal fluids and solid contacts remove hidden faces, including across chunk boundaries. Lava writes depth and remains emissive. Water blends after opaque geometry with depth writes disabled; visible fluid chunks sort from far to near. Sorting is per chunk, so intersecting transparent surfaces are an acknowledged limitation. No fluid propagation, swimming, buoyancy, damage or lighting emission simulation is implied. Dry spawn selection rejects water/lava columns.

## Waterfall contact effects

Stored descending Water that meets an open lateral water body creates bounded impact markers. Up to 64 foam billboards and horizontal ripple quads reuse the approved transparent eight-frame layers. Blending preserves alpha; depth testing remains enabled and depth writes are disabled during the effect pass. Updates follow edits, mesh commits and camera relocation. This detects existing voxel arrangements; it does not create a waterfall, solve flow or simulate spray particles.

## Surface material and fluid validation

[Surface materials and fluids](Surface-Materials-and-Fluids) collects the approved atlas decisions, supported vegetation modes, liquid/effect limitations, transparent GPU chart, raw clean captures and three-seed surface coverage audit.

## Approved fantasy HUD and torch

The native hotbar uses aged bronze, leaf/knot accents and small jade insets outside readable dark cells. The amber frame persists; the English item name appears briefly after selection. Runtime PNGs are in assets/ui; native GIMP XCF masters remain private in art/earth-canopy-ui. Torch tool art starts at Low32 independently of block quality. Eight native 32×32 cutout flame frames loop at 12 fps.

## Hotbar fidelity correction

The initial geometric reconstruction is superseded by [direct extraction of the approved concept](Hotbar-and-Torches#concept-faithful-hotbar-correction). The original frame, sculpted bronze borders, jade insets, olive leaves, painted item icons and serif slot numbers remain in the runtime PNG. Separate selection and name sprites preserve dynamic behavior. Native source dimensions are 1328×208, independent of block texture quality; the source is not forced into a low-resolution block-texture grid.
