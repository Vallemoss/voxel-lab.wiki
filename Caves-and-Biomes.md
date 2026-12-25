# Cave regressions, diagnostics and surface biomes

This series separates the bounded interactive voxel window from distant visual terrain. View distance is a horizontal radius in 16-block chunks. Distant surfaces are simplified views of the deterministic generator. They do not simulate entities or replace nearby editable voxel meshes.

## 3.89 — Fix underground visibility of distant terrain proxies

Reproduces the reported ceiling leak with a sealed roof viewed from below. The old renderer leaves the center depth at the sky value, and the regression fails before the fix. Distant heightfield proxies now remain opaque from both sides, with face-aware lighting. Detailed voxel meshes retain normal back-face culling. A second assertion verifies that a real edited shaft still exposes the sky. This corrects the distant proxy visibility contract without claiming detailed remote cave geometry.

All 69 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [930621e](https://github.com/Vallemoss/voxel-lab/tree/930621e0b7d0a57ff93e51ebf7d93d5fdca84f3f).

## 3.90 — Rebase rapid edits into staged terrain transitions

Repeated edits no longer cancel an entire terrain transition. A validated edit is replayed into the private candidate and invalidates only affected prepared meshes, while generation and unaffected uploads retain progress. Allocation or replay refusal still falls back to safe cancellation. The GPU regression reproduces starvation under the old cancellation policy for 200 frames, then requires completion under the same edit stream and compares every committed GPU buffer with fresh CPU extraction.

All 69 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [ffe3568](https://github.com/Vallemoss/voxel-lab/tree/ffe3568ce2a701d63e750c1959b93d9aadcc760e).

## 3.91 — Retain bounded excavation edits throughout signed world depth

Signed-height worlds now retain up to 32 inactive regions, while legacy profiles retain their existing eight-region contract. The extra dense cell capacity is bounded to one MiB and avoids the previous early cache refusal during a single deep shaft. Activation, transition trimming and save/load share the instance limit. A regression excavates to Y=-254, checks body availability throughout and round-trips the full edit set before resetting. This remains a finite cache, not unbounded persistence.

All 70 registered tests passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [3bd5a84](https://github.com/Vallemoss/voxel-lab/tree/3bd5a841787fe6b7744b5e61517a668dff711818).

## 3.92 — Add chunk borders and an extended spatial debug view

Adds F3+G chunk/region wireframes, F3+H compact chunk/local/region/facing information and F3+C explicit clipboard copying. F9 prints the same spatial description. Debug geometry is cached until the loaded center changes, remains disabled by default and restores depth state after drawing. GPU tests verify visible lines and unchanged output after disabling them. Signed coordinate and invalid-input tests protect the diagnostics.

All 71 regression entries passed in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [39a1c2a](https://github.com/Vallemoss/voxel-lab/tree/39a1c2a5ab679d026346e96a92ade00cae1670fc).

## 3.93 — Organize durable regressions into semantic labeled suites

Replaces the historical checkpoint-named executables with subsystem suites and descriptive source paths. Existing correctness, benchmark and debug-tool cases remain covered, while redundant executable wrappers and stale artifacts are removed. The manifest makes coverage traceable, and CTest labels support focused checks. This reduces test-discovery clutter without deleting protections needed for reliable optimization.

All 11 registered suites passed, covering 69 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [c9d201c](https://github.com/Vallemoss/voxel-lab/tree/c9d201c41865a67b1b050ccc68556b5839f7f5b9).

## 3.94 — Define seeded Plains and Highlands biome fields

Introduces continuous deterministic biome influence, bounded climate fields, low-relief Plains, ridged Highlands, rare rock-outcrop shapes and dry-swale/entrance candidates. Forced biome modes provide repeatable debug fixtures. Existing saved generator profiles remain unchanged because these fields are not connected to gameplay until a separately versioned generator is added.

All 11 registered suites passed, covering 70 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [adafdad](https://github.com/Vallemoss/voxel-lab/tree/adafdadcd5620f786b78f4c1536f394d91f6811f).

## 3.95 — Generate versioned Plains and Highlands with protected topsoil

Adds a new default Wilds generator and forced Plains/Highlands fixtures. Continuous biome weights blend low-relief grassland into ridged highlands; localized outcrops and steep slopes expose stone while dirt covers normal ground. Six-cell surface protection prevents ubiquitous cave holes without removing underground 3D caves. Profiles 1–7 and their saved sampling contracts remain unchanged.

All 11 registered suites passed, covering 71 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [3024482](https://github.com/Vallemoss/voxel-lab/tree/3024482a16ef6b4eefff5acb0a4cbc6b51610afd).

## 3.96 — Expose biome surface surveys and headless geographic fixtures

Adds deterministic surface-feature classification, a CSV terrain_probe tool and F9 biome diagnostics. Feature tags reflect existing generator geometry and remain independent of player edits. Tests cover all six implemented tags, negative chunk/region boundaries and extreme valid coordinates, without changing generation rules.

All 11 registered suites passed, covering 72 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [af4abed](https://github.com/Vallemoss/voxel-lab/tree/af4abed908806dbe89ea9726b72b507f47860885).

## 3.97 — Use measured spare time to schedule coarse horizon tiles

Raises the coarse-tile cap from four to sixteen after near coverage is ready, retaining the existing soft two-millisecond CPU limit. Foreground terrain transitions keep the four-tile cap. No geometry, radius or LOD rule changes. The wide-world tool now names the generator and scheduling policy and normalizes fog state before comparing images.

All 11 registered suites passed, covering 73 C++ cases and two Python tool suites in Debug, Release, data-only and mesh-demo. Existing OpenGL integration passed in Debug and Release. Source [f5914e2](https://github.com/Vallemoss/voxel-lab/tree/f5914e259ed07ab0d1e01189913e83224f21c1a6).

## Controlled coarse-loading comparison

Release; three repetitions per policy, alternating order; same profile 7, seed 1337, Low textures, 960x540, VSync off. Final frame hashes and CPU/GPU mesh payloads are identical at all radii. The soft CPU budget excludes GL upload and cannot split one tile.

| Radius | Policy | Median loading updates | Nominal readiness at 60 updates/s | Median CPU+upload total (ms) | Median p99 update (ms) |
| --- | --- | ---: | ---: | ---: | ---: |
| 12 | fixed4 | 157 | 2.62 s | 84.01 | 1.91 |
| 12 | adaptive | 94 | 1.57 s | 88.00 | 2.04 |
| 20 | fixed4 | 421 | 7.02 s | 118.68 | 1.25 |
| 20 | adaptive | 160 | 2.67 s | 121.05 | 1.73 |
| 32 | fixed4 | 1057 | 17.62 s | 239.85 | 1.06 |
| 32 | adaptive | 319 | 5.32 s | 240.75 | 1.30 |

Nominal readiness is updates / 60, not measured elapsed gameplay time. Total generation work is comparable; the scheduler uses idle budget to complete coarse coverage in fewer frames. GPU medians remain separately recorded in the raw data and are not presented as an FPS improvement.

[Raw summaries and compressed per-update/frame CSV](data/horizon-scheduling-f5914e2/summary.json).
