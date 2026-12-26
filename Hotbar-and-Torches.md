# Hotbar, torches and local lighting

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
