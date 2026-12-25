# World storage and generation

Milestones following the versioned terrain profiles. Saves contain settings and sorted edits relative to their original generator. The active window and edited-region cache retain their bounds. Files use a prototype format and are local private data.

## Checkpoint 3.58 ? Define bounded versioned world edit snapshots

defines a graphics-independent world-save model. Records are strictly sorted global coordinates with explicit block IDs. Duplicate coordinates, unknown materials, invalid generator settings and oversized snapshots are rejected.

All 37 registered tests passed in Debug, Release, data-only and mesh-demo. OpenGL probes passed in Debug and Release. [Raw generation samples](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/world-3-58.json) record this source revision.
