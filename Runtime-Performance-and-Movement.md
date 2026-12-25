# Runtime performance and movement

Component timings use a deterministic natural-terrain camera survey, independent of player physics and the overlay. Hidden-framebuffer cadence and asynchronous GPU queries are distinct from interactive display FPS. Physics and native cave coverage retain their own acceptance tests.

## 3.119 — Add natural-world runtime attribution with asynchronous GPU timing

A deterministic natural-terrain camera survey now exercises the current exact visual window, physical streaming, distant terrain, vegetation and water presentation. Per-frame CSV separates construction, rendering and swap costs. Asynchronous GPU queries avoid serialized readback inside measured frames. The fixture does not simulate player physics or an interactive desktop overlay.

All 11 registered suites passed, covering 92 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [e6af091](https://github.com/Vallemoss/voxel-lab/tree/e6af091d13cfea76288c333688c8d6135eb717ff).
