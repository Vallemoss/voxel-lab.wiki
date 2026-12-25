# Cave regressions, diagnostics and surface biomes

This series separates the bounded interactive voxel window from distant visual terrain. View distance is a horizontal radius in 16-block chunks. Distant surfaces are simplified views of the deterministic generator. They do not simulate entities or replace nearby editable voxel meshes.

## 3.89 — Fix underground visibility of distant terrain proxies

Reproduces the reported ceiling leak with a sealed roof viewed from below. The old renderer leaves the center depth at the sky value, and the regression fails before the fix. Distant heightfield proxies now remain opaque from both sides, with face-aware lighting. Detailed voxel meshes retain normal back-face culling. A second assertion verifies that a real edited shaft still exposes the sky. This corrects the distant proxy visibility contract without claiming detailed remote cave geometry.

All 69 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [930621e](https://github.com/Vallemoss/voxel-lab/tree/930621e0b7d0a57ff93e51ebf7d93d5fdca84f3f).
