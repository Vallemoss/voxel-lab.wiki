# World storage and generation

Milestones following the versioned terrain profiles. Saves contain settings and sorted edits relative to their original generator. The active window and edited-region cache retain their bounds. Files use a prototype format and are local private data.

## Checkpoint 3.58 ? Define bounded versioned world edit snapshots

defines a graphics-independent world-save model. Records are strictly sorted global coordinates with explicit block IDs. Duplicate coordinates, unknown materials, invalid generator settings and oversized snapshots are rejected.

All 37 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-58.json) record this source revision.

## Checkpoint 3.59 ? Encode portable world settings and sparse edits

adds a fixed little-endian binary format with VLWS magic, format version 1 and generator profile IDs. Signed coordinates use their explicit 32-bit representation. Serialization is deterministic and independent of structure padding.

All 38 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-59.json) record this source revision.

## Checkpoint 3.60 ? Validate save input before committing decoded state

adds transactional decoding with exact size and count checks before allocation. Tests cover every truncation, unknown versions and block IDs, trailing bytes, extreme signed coordinates and invalid counts. Rejected input preserves the prior output.

All 39 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-60.json) record this source revision.

## Checkpoint 3.61 ? Publish complete local save files without overwriting worlds

adds bounded disk reads and exclusive publication of complete save files. Existing destinations remain untouched. Temporary files live in a newly owned directory beside the destination. The prototype requires hard-link support and an existing parent directory. It does not guarantee durability across power loss.

All 40 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-61.json) record this source revision.

## Checkpoint 3.62 ? Capture edits against deterministic generated chunks

captures only changes relative to the recorded generator and seed, including active and cached regions. Reverting a block removes it from the snapshot. Chunk generation supplies the reference in batches. Capture does not mutate the live world.

All 41 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-62.json) record this source revision.

## Checkpoint 3.63 ? Restore bounded worlds and cached edits transactionally

restores the origin window and edited distant regions into a separately owned world. The stored settings regenerate unchanged data. Exceeding the existing eight-region edited cache rejects loading. Player position is not serialized; startup selects a safe spawn in the restored world.

All 42 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-63.json) record this source revision.

## Checkpoint 3.64 ? Load edited worlds and save new snapshots from the game

integrates explicit --load and --save options into normal gameplay. Loaded settings drive generation, edits are applied before safe spawn, and normal shutdown saves to a new path. Fixed render benchmarks and mesh demos reject persistence options. Failed saves return an error while preserving existing files. No autosave or player-pose persistence is provided.

All 43 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-64.json) record this source revision.

## Checkpoint 3.65 ? Add save inspection and repeatable codec measurements

adds the save_benchmark target. With a file argument it reports validated profile, seed, edit count and byte size. Without arguments it measures encoding and decoding of 0, 1024 and 65536 edits after warm-up. Measurements exclude disk I/O and terrain regeneration.

All 44 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-65.json) record this source revision.

[Save codec measurements](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/save-codec-3-65.json) exclude disk access, world regeneration and rendering.

## Checkpoint 3.66 ? Sample deterministic climate fields for original biome rules

adds independent seeded moisture and temperature fields on a smooth 64-cell lattice. Meadow, Drylands and Highlands classifications use global signed coordinates and bounded integer arithmetic. Existing world profiles remain unchanged. Tests cover repeatability, seed variation, all biome classes and extreme coordinates.

All 45 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-66.json) record this source revision.

## Checkpoint 3.67 ? Generate climate-driven frontier terrain with layered caves

adds opt-in generator profile 5 through --world frontier. Climate changes elevation within the existing height bounds and chooses grassy meadows, bare dry soil or exposed slate highlands. It shares cave carving and safe-spawn support with hollows. Point and batched queries agree across signed chunk boundaries. Settings and edits round-trip through the save format. The default remains hollows. Biome boundaries are discrete, and water, vegetation, NPCs and combat remain future work.

All 46 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-67.json) record this source revision.

[Final clean Release exploration captures](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/exploration-3-67.json) contain three classic hills and three hollows runs at hidden 960 by 540 without VSync. These preserve earlier routes. Frontier has a separate nine-round CPU generation fixture and has not been measured on the exploration route. No Minecraft comparison has been performed.

## Checkpoint 3.68 ? Validate frontier rendering and archive clean world benchmarks

adds a hidden OpenGL capture for the frontier profile. Final source-identified exploration captures, save-codec measurements and generation fixtures establish separate baselines. The frontier image exercises the real GPU mesh path. Existing classic and hollows routes retain their workload identities. No result establishes a Minecraft performance comparison.

All 46 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-68.json) record this source revision.

![Frontier rendered through OpenGL at seed 1337](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/frontier-3-68.png)

[Final clean Release exploration captures](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/exploration-3-68.json) contain three classic hills and three hollows runs at hidden 960 by 540 without VSync. These preserve earlier routes. Frontier has a separate nine-round CPU generation fixture and has not been measured on the exploration route. No Minecraft comparison has been performed.
