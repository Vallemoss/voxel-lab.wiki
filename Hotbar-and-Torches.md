# Hotbar, torches and local lighting

Original Earth & Canopy art: aged metal, jade accents, oak, flax and warm fire. The approved creative palette has nine slots; a full inventory and character rig remain separate work.

## 3.129 — Add nine-slot selection and transient item names

Number keys 1–9 and fractional mouse-wheel steps select the creative palette while the cursor is captured. Activation absorbs held keys. Names use a 1.5-second timer with a final 0.3-second fade; focus pauses the timer. CPU regression tests cover wrap, fractional wheel input, invalid input and timer expiry. Torch selection is reserved until the placed-item implementation.
