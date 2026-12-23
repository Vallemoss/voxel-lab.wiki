# Benchmark History

Controlled results, comparison charts and preserved historical observations. [Hardware](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Environment) · [Measurement scopes](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics) · [Latest capture details](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-3-29).

**Current reference PC:** i5-9400F · RTX 2060 6 GB · 16 GB DDR4-3200 single channel · 1 TB Kingston FURY Renegade NVMe M.2. Current driver: NVIDIA 621.47. Hardware sources and unrecorded settings are listed on the environment page.

## Checkpoint comparison

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/islands64-version-comparison-dark.png">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/islands64-version-comparison-light.png">
<img alt="Mean cadence for matched islands64 profiles in checkpoints 3.28 and 3.29. GPU timing off; lower milliseconds is shorter cadence." src="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/islands64-version-comparison-light.png">
</picture>

These eight points are Release, islands64, 960 × 540, requested swap 0, GPU timing off, same camera/projection and driver. Each bar is one completed ten-second capture after a two-second warmup target. Frustum/camera profiles remain separate. No error bars: repeated independent trials are not available. Frame rows are not substituted for repeated runs.

## GPU timing and its control

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/gpu-timing-controls-dark.png">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/gpu-timing-controls-light.png">
<img alt="Checkpoint 3.29 mean cadence with and without GPU timing, and ready-only GPU command interval. Separate panels use separate scales." src="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/gpu-timing-controls-light.png">
</picture>

Nine completed reports passed raw-data reconciliation; all four GPU-enabled runs had 100% coverage, zero skipped and zero unavailable rows. GPU means are about 0.025 ms with full submission and 0.0041 ms in away/on. **Cadence and GPU elapsed are different scopes; do not subtract them to infer CPU time.** One trial per combination does not establish a general timing overhead, speedup or bottleneck.

## Submission check

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/islands64-draw-submissions-dark.png">
<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/islands64-draw-submissions-light.png">
<img alt="Islands64 indexed and crosshair draw counts by camera and frustum mode; counter values, not elapsed time." src="https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/benchmarks/islands64-draw-submissions-light.png">
</picture>

Away/on avoids 192 indexed world draws, leaving the crosshair; all 64 meshes remain resident. Overview submits the same geometry in either mode. Counts confirm submission behavior rather than pixel visibility or measured memory savings.

## Records and archives

| Record | Contents |
| --- | --- |
| [Checkpoint 3.29](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-3-29) | Nine captures; exact cadence/GPU statistics, coverage, source context and geometry checks. |
| [Controlled archive: 3.26–3.28](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Archive-3-26-to-3-28) | Original tables, summaries, source links and limitations, preserved verbatim. |
| [Interactive archive: 3.15–3.25](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Archive-3-15-to-3-25) | Original diagnostic observations with their missing metadata and changing scenes. |
| [Capture index CSV](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/benchmarks/capture-index.csv) | All 57 canonical observations; unavailable fields stay blank; original summary text retained. |
| [Chart data JSON](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/benchmarks/chart-data.json) | Exact plotted values, record IDs, units and comparison settings. |

Interactive history, capped arena checks, 8-island profiles and 64-island profiles are not pooled into a single FPS trend. Historical source/configuration metadata remains unchanged. Later accepted-source links do not prove historical executable identity. Full raw streams remain local under ignored benchmark-results/; sharing paths is sufficient for ordinary checkpoint review. No controlled Minecraft comparison has been performed.
