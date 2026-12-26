# Hotbar, torches and local lighting

Original Earth & Canopy art: aged metal, jade accents, oak, flax and warm fire. The approved creative palette has nine slots; a full inventory and character rig remain separate work.

## 3.129 — Add nine-slot selection and transient item names

Number keys 1–9 and fractional mouse-wheel steps select the creative palette while the cursor is captured. Activation absorbs held keys. Names use a 1.5-second timer with a final 0.3-second fade; focus pauses the timer. CPU regression tests cover wrap, fractional wheel input, invalid input and timer expiry. Torch selection is reserved until the placed-item implementation.

## 3.130 — Author native pixel hotbar and torch assets

GIMP-authored transparent runtime PNGs preserve the approved bronze/jade frame and oak/flax/copper torch palette. The hotbar uses a 344×56 logical grid. The tool atlas is native 32×32; the flame sheet contains eight distinct native 32×32 frames at 12 fps. XCF masters remain private in Git-ignored art/earth-canopy-ui. The UI grid is independent of environment texture quality. Asset tests validate PNG dimensions, RGBA encoding and animation metadata.
