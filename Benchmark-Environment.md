# Benchmark Environment

Reference environment recorded on 2026-12-23. Hardware identity and per-run conditions are separate records; this page does not retrofit unrecorded settings into older captures.

| Component | Configuration | Evidence |
| --- | --- | --- |
| CPU | Intel Core i5-9400F | Owner declaration; Windows processor registry agrees. |
| GPU / VRAM | NVIDIA GeForce RTX 2060, 6 GB (6144 MiB) | Owner declaration; nvidia-smi and captured GL renderer. |
| System memory | 16 GB DDR4-3200 (3200 MT/s), single channel | Owner declaration; configured rate/timings/module layout not independently read. |
| Storage | 1 TB Kingston FURY Renegade NVMe M.2 SSD | Owner declaration; link speed/free capacity not recorded. |
| Operating system | Windows NT 10.0, build 26300.10251; DisplayVersion 26H2 | Current registry values; no marketing edition inferred from the legacy ProductName. |
| Graphics driver | NVIDIA 621.47 | Current nvidia-smi and all nine 3.29 reports. |
| Captured context | OpenGL 3.3.0 NVIDIA 621.47 | Each 3.29 summary; GLFW/GLAD with MSYS2 UCRT64. |

The current controlled captures use Release, a 960 × 540 window/framebuffer, two measured seconds of warmup and a ten-second sampled target. Arena requests swap 1; the eight islands64 controls request swap 0. Frustum mode, camera case and GPU timing are recorded independently. Requested swap is not a measurement of driver overrides or physical display cadence.

Configured RAM rate/timings, monitor refresh, power plan, overclock/undervolt settings, dynamic clocks, temperatures and background load were not recorded. Windows CIM inventory was unavailable during verification; no values were guessed. Future controlled comparisons should keep these conditions consistent or record changes. Disk export occurs after sampling, so storage capacity alone does not explain frame intervals. No machine/user names or serial numbers are published.

The older [interactive archive](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Archive-3-15-to-3-25) and [controlled archive](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Archive-3-26-to-3-28) retain their original known/unknown metadata. Matching the current GPU name does not prove every historical run used an identical driver, clock or memory configuration. [Dashboard](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History) · [Measurement protocol](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics).
