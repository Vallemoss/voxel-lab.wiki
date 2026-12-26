# Runtime performance and movement

Component timings use a deterministic natural-terrain camera survey, independent of player physics and the overlay. Hidden-framebuffer cadence and asynchronous GPU queries are distinct from interactive display FPS. Physics and native cave coverage retain their own acceptance tests.

## 3.119 — Add natural-world runtime attribution with asynchronous GPU timing

A deterministic natural-terrain camera survey now exercises the current exact visual window, physical streaming, distant terrain, vegetation and water presentation. Per-frame CSV separates construction, rendering and swap costs. Asynchronous GPU queries avoid serialized readback inside measured frames. The fixture does not simulate player physics or an interactive desktop overlay.

All 11 registered suites passed, covering 92 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [e6af091](https://github.com/Vallemoss/voxel-lab/tree/e6af091d13cfea76288c333688c8d6135eb717ff).

## 3.120 — Increase walking speed and add held Shift sprint

Walking now covers six blocks per second and sprint covers ten. Either Shift enables sprint while movement is captured. A shared normalized horizontal input helper prevents diagonal acceleration and keeps speed independent of pitch or render frequency. Physics validates the sprint limit and retains swept collision.

All 11 registered suites passed, covering 93 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [d9c27ac](https://github.com/Vallemoss/voxel-lab/tree/d9c27ac7b073d2632a864403ced98b92ab40b3ff).

## 3.121 — Cache stable ground-cover placements across anchor changes

The measured vegetation refresh repeated procedural height/support queries for the entire view footprint. A bounded four-block-cell placement cache now retains overlapping results, regenerates entering cells and invalidates local edits. Cached and uncached placements are compared across signed boundaries and water-support edits.

All 11 registered suites passed, covering 94 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [8fa8fc0](https://github.com/Vallemoss/voxel-lab/tree/8fa8fc09fa6ddd173cabeaa2584e871608f50ffe).

## 3.122 — Avoid neighbor generation for empty opaque targets

Native visual meshing now classifies the target before loading six neighbor chunks. Air and fluid-only targets return an empty ready opaque mesh immediately. A regression verifies one source read for empty targets and correct faces after an authoritative block edit.

All 11 registered suites passed, covering 95 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [c9e1035](https://github.com/Vallemoss/voxel-lab/tree/c9e10353b7cf734bf02b8da76bbd74f19c090111).

## 3.123 — Skip fluid neighborhood work for dry chunks

Dry chunks no longer load six fluid neighbors or scan the target separately for both liquid species. Target-first classification preserves water/lava interface ownership and the existing opaque neighbor contract. Tests cover generated dry terrain and an edited isolated water cell.

All 11 registered suites passed, covering 96 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [9f12a63](https://github.com/Vallemoss/voxel-lab/tree/9f12a63a64c42e7209257116c5201c3c41ec9657).

## 3.124 — Prepare native vertical columns with shared terrain fields

The native mesh cache can now generate all signed vertical slices from prepared column fields, reusing the range sampler already checked against all thirteen generators. Stored active and retained edits override generated cells before publication. The batching mode is enabled only for native rendering, retaining the bounded chunk cache and independent plant behavior.

All 11 registered suites passed, covering 97 C++ cases and 2 Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [b6146f1](https://github.com/Vallemoss/voxel-lab/tree/b6146f10acc5e7540bf2405506252f88a2c8f6e7).

## 3.125 — Sample plant support cells without generating complete voxel chunks

Entering vegetation cells now read authoritative stored support directly or classify just the required generated cells using the known column height. This removes full-chunk generation from plant refresh. The redundant plant voxel cache is removed; the bounded placement cache remains. Independent full-chunk queries verify pointwise support across terrain profiles and edits.

All 11 registered suites passed, covering 98 C++ cases and 2 Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [53e29a0](https://github.com/Vallemoss/voxel-lab/tree/53e29a071aa1a4454d51532e7ef12136b6cb3b35).

## 3.126 — Add a bounded persistent CPU worker for horizon geometry

A persistent worker accepts at most two horizon jobs or uncollected results. Each job owns a filtered immutable snapshot of relevant stored regions and a generation revision. Surface and cave geometry stay CPU-only; OpenGL remains on the main thread. Queue bounds, snapshot isolation and synchronous equivalence are tested before gameplay integration.

All 11 registered suites passed, covering 99 C++ cases and 2 Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [9ac8adf](https://github.com/Vallemoss/voxel-lab/tree/9ac8adf5ecd21684e155169d7a13123104192b9e).

## 3.127 — Build distant geometry asynchronously with revision-safe publication

Gameplay now submits bounded horizon jobs to the persistent worker and uploads only current-revision results on the OpenGL thread. Camera, settings and edit revisions reject stale work. Native work can process eight cached slices under a soft one-millisecond budget. The runtime survey follows the same policy; live cave/native coverage remains a separate GPU acceptance check.

All 11 registered suites passed, covering 100 C++ cases and 2 Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [40ceaea](https://github.com/Vallemoss/voxel-lab/tree/40ceaeabaa5be32a9052fdae0a8f918aa55c2c32).
