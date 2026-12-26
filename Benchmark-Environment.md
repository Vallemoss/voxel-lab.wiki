# Benchmark Environment

Reference environment recorded on 2026-12-23. Hardware identity and per-run conditions are separate records; this page does not retrofit unrecorded settings into older captures.

| Component | Configuration | Evidence |
| --- | --- | --- |
| CPU | Intel Core i5-9400F | Owner declaration; Windows processor registry agrees. |
| GPU / VRAM | NVIDIA GeForce RTX 2060, 6 GB (6144 MiB) | Owner declaration; nvidia-smi and captured GL renderer. |
| System memory | 16 GB DDR4-3200 (3200 MT/s), single channel | Owner declaration; configured rate/timings/module layout not independently read. |
| Storage | 1 TB Kingston FURY Renegade NVMe M.2 SSD | Owner declaration; link speed/free capacity not recorded. |
| Operating system | Windows NT 10.0, build 26300.10251; DisplayVersion 26H2 | Current registry values; no marketing edition inferred from the legacy ProductName. |
| Graphics driver | NVIDIA 621.47 | Current nvidia-smi and all nine 3.29 reports and the nineteen 3.30 reports. |
| Captured context | OpenGL 3.3.0 NVIDIA 621.47 | Each 3.29/3.30 summary; GLFW/GLAD with MSYS2 UCRT64. |

The 3.30 captures use Release, a 960 × 540 window/framebuffer, a two-second measured warmup target and a ten-second sampled target. All nineteen request swap zero. Eighteen belong to the repeated host-only/control series; one enables both host and GPU timing for compatibility. Frustum mode, camera case and instrumentation settings are recorded independently. Requested swap does not establish driver overrides or physical display cadence.

Configured RAM rate/timings, monitor refresh, power plan, overclock/undervolt settings, dynamic clocks, temperatures and background load were not recorded. Windows CIM inventory was unavailable during verification; no values were guessed. Future controlled comparisons should keep these conditions consistent or record changes. Disk export occurs after sampling, so storage capacity alone does not explain frame intervals. No machine/user names or serial numbers are published.

The older [interactive archive](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Archive-3-15-to-3-25) and [controlled archive](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Archive-3-26-to-3-28) retain their original known/unknown metadata. Matching the current GPU name does not prove every historical run used an identical driver, clock or memory configuration. [Dashboard](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History) · [Measurement protocol](https://github.com/Vallemoss/voxel-lab/wiki/Performance-Diagnostics).

## Lighting integration capture 3.138

The clean Release capture reports 621.47, NVIDIA GeForce RTX 2060, 6144 MiB. OS: Windows-11-10.0.26300-SP0. The shader comparison uses a hidden 960×540 OpenGL window, VSync off and blocking GPU elapsed queries. The CPU invalidation tool uses a small hidden context and measures host update work including upload submission. [Evidence and exact scopes](Hotbar-and-Torches#clean-source-acceptance-and-measurements) preserve the distinction.
