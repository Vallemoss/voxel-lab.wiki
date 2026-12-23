# Benchmark Charts: 3.28–3.29

Historical single-trial charts with their original values and comparison limitations. [Current dashboard](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History).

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
