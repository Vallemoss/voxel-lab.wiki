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
