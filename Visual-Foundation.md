# Visual foundation

Original pixel art with shared material palettes and readable clusters. Optional lighting supports the artwork.

References consulted for this series include [Hytale art introduction](https://hytale.com/news/2025/12/an-introduction-to-making-models-for-hytale), [SLYNYRD top-down tiles](https://raymond-schlitter.squarespace.com/blog/2019/8/27/pixelblog-20-top-down-tiles) and [SLYNYRD side-view tiles](https://www.slynyrd.com/blog/2020/5/21/pixelblog-28-side-view-tiles). These inform readability, coherent texel density, restrained contrast and cluster design. Assets are original. The project uses its own Low/Medium/High density rules.

## 3.69 - Restore soil coverage and rename slate to stone

corrects frontier soil coverage with generator profile 6. Stone ID 3 replaces the slate name without changing saved block IDs. New terrain keeps at least three dirt cells below the top before stone begins at Y <= min(12, surface - 4). Exposed stone is restricted to sampled steep slopes. Biome temperature no longer turns every flat surface into stone. Profile 5 remains frontier-legacy for existing saves and test fixtures.

All 47 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL integration passed in Debug and Release. [CPU generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-3-69.json) preserve earlier generator fixtures.

## 3.70 - Author native low-resolution materials and define quality tiers

adds twelve original native 16x16 Aseprite drawings. A single palette system, clustered forms and restrained contrast govern grass, dirt, stone, sand, gravel, timber, leaves and ore studies. Environment tiers are 16/32/64 and character/equipment/tool tiers are 32/64/128. Only Low is available. Higher tiers are planned independent artwork. Tests inspect every exported PNG header. Historical 64px textures are retained for reference and are no longer the runtime defaults.

All 49 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL integration passed in Debug and Release. [CPU generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-3-70.json) preserve earlier generator fixtures.

![Native 16px materials](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/native-low-3-70.png)

Rows list grass top, grass side, dirt, stone; sand, gravel, oak bark, oak end; leaves, coal ore, copper ore, mossy stone. Future assets are authored references and do not imply implemented gameplay. Editable Aseprite masters and the ImageGen concept sheet remain private under art/.

## 3.71 - Render stone from its own authored texture

replaces the procedural blue slate treatment with the original warm-gray 16px stone texture. The existing packed material bit selects a second bound sampler, retaining the four-byte GPU vertex and current draw grouping. Stone remains selectable, breakable and placeable with key 3.

All 50 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL integration passed in Debug and Release. [CPU generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-3-71.json) preserve earlier generator fixtures.

## 3.72 - Pack full-cube face normals without increasing vertex size

encodes six outward face directions in three spare packed-vertex bits. CPU and worker paths agree, and GPU buffer readbacks verify the encoded direction. UVs and the stone material flag retain their bits. Vertices still occupy four bytes.

All 51 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL integration passed in Debug and Release. [CPU generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-3-72.json) preserve earlier generator fixtures.

## 3.73 - Model a deterministic day clock and solar lighting state

adds an independent 20-minute day clock, wraparound, pause and validated elapsed-time input. The CPU solar model provides a normalized sun direction and dawn/day/night lighting colors. It is separate from physics ticks. World files do not yet store time of day.

All 52 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL integration passed in Debug and Release. [CPU generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-3-73.json) preserve earlier generator fixtures.

## 3.74 - Shade voxel faces with optional sun and ambient lighting

adds directional and ambient lighting from the packed face normals and solar model. Uniform locations are cached at initialization. Normal gameplay enables the effects foundation; fixed benchmarks keep the unlit control. GPU tests compare noon, night and exact restoration of the unlit image. This first lighting pass does not provide occlusion, propagated light or shadow maps.

All 53 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL integration passed in Debug and Release. [CPU generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-3-74.json) preserve earlier generator fixtures.

## 3.75 - Render an infinite procedural sky with sun moon and stars

adds a procedural sky background using one full-screen triangle. It follows camera rotation without parallax, with solar gradient, dusk tint, sun, moon and night stars. No cubemap textures are required. The pass preserves depth/cull state, and diagnostics include its draw and non-indexed triangle. Unlit control captures retain their flat clear color.

All 54 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL integration passed in Debug and Release. [CPU generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-3-75.json) preserve earlier generator fixtures.

## 3.76 - Blend distant terrain into the time-dependent horizon

adds optional distance fog with cached uniforms and a smooth 32-to-100-unit transition. Fog uses the same horizon palette as the sky and follows the day state. Near-field pixel colors remain sharp. GPU tests compare fogged and unfogged frames. This is a stylized distance blend, not volumetric light transport.

All 55 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL integration passed in Debug and Release. [CPU generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-3-76.json) preserve earlier generator fixtures.

## 3.77 - Expose visual switches and advance the active day night cycle

connects active gameplay time to the 20-minute day cycle. F5 toggles all optional effects, F6 pauses time, F7 toggles lighting, F8 toggles fog and F11 toggles sky. Press transitions prevent repeated toggles while held. Existing camera/edit keys are preserved. Inactive-window pauses do not accumulate time. Disabling effects preserves a playable unlit view; OpenGL Core still uses its required base shaders.

All 56 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL integration passed in Debug and Release. [CPU generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-3-77.json) preserve earlier generator fixtures.

## 3.78 - Capture optional visual effects with isolated host and GPU measurements

adds a fixed hidden 960x540 frontier capture with seven visual modes. Each mode discards 64 warm-up frames and measures 240 frames with a GL_TIME_ELAPSED query. Host submission excludes waiting for the GPU query result; the synchronous frame interval includes query waits and presentation. This diagnostic serializes CPU/GPU work and does not represent normal gameplay FPS. Artwork and geometry are shared between modes. Final captures include effects off, noon, dawn, night and individual lighting, sky and fog passes. Shadow mapping, propagated light, SSAO, bloom and volumetric fog remain future work.

All 57 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL integration passed in Debug and Release. [CPU generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-3-78.json) preserve earlier generator fixtures.

### Fixed visual capture

Three clean Release runs used the same hidden 960 by 540 camera and native Low textures. Each mode warmed up for 64 frames before 240 measured samples. GPU elapsed time is measured by OpenGL. Host submission excludes query waiting. Synchronous frame time includes waiting and swap; it is not gameplay FPS.

| Mode | GPU median ms | Host submit median ms | Synchronous frame median ms |
|---|---:|---:|---:|
| off | 0.0290 | 0.0517 | 0.4617 |
| noon | 0.0574 | 0.0548 | 0.4821 |
| dawn | 0.0573 | 0.0546 | 0.4779 |
| night | 0.0573 | 0.0548 | 0.4748 |
| lighting_only | 0.0360 | 0.0513 | 0.4491 |
| sky_only | 0.0434 | 0.0544 | 0.4578 |
| fog_only | 0.0290 | 0.0514 | 0.4422 |

[Raw visual data](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/visual-modes-3-78.json)

![GPU elapsed time per visual mode](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/visual-3-78-gpu.svg)

![Frontier Low - off](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/visual-3-78-off.png)

![Frontier Low - noon](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/visual-3-78-noon.png)

![Frontier Low - dawn](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/visual-3-78-dawn.png)

![Frontier Low - night](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/visual-3-78-night.png)

![Image-only celestial view - sky_day](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/visual-3-78-sky_day.png)

![Image-only celestial view - sky_night](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/visual-3-78-sky_night.png)

### Final validation and equivalent CPU generation

The final capture revision is eb18acf6f0086cf120ad63430db488c6f3361e98. The seven timing modes retain one fixed terrain camera. The extra upward sky views are image-only and excluded from timing comparisons. Testing the exposure mask before neighboring-height queries preserves every generated cell. Four alternating runs per executable, each with nine measured rounds after warm-up, produced 4.9782 ms before and 3.0989 ms after for the same 64 chunks. [Paired CPU data](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/terrain-pruning-3-78.json) record both revisions and matching checksums. This is a CPU generation measurement, separate from rendering.

## Texture reference correction

[Texture reconstruction](Texture-Reconstruction) supersedes the manually redrawn 3.70 artwork with direct GIMP recovery from the approved ImageGen sheet. Low remains the 16px default. Medium 32px and High 64px environment textures are now available. Character assets remain planned. Earlier images and measurements on this page retain their original source-revision scope.

## Current texture packaging

The reference recovery supersedes the initial Aseprite tile drawings. The follow-up [texture atlas](Texture-Atlas) preserves the central reference artwork, corrects opposing borders and reduces terrain submission to one draw per visible chunk. Earlier per-material draw descriptions in this page record the historical implementation.
