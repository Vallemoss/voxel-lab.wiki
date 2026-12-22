# Performance Diagnostics

## PERFORMANCE DIAGNOSTICS

The window title updates after approximately 0.5 seconds of accepted intervals and shows FPS, average/maximum milliseconds per interval, and the last sampled frame's blocks/draws/triangles. blocks now counts distinct cells represented by faces in submitted chunk meshes; draws counts actual indexed triangle and array line calls; triangles is the triangle-index count divided by three, and line verts records the submitted line vertices when nonzero. These figures do not establish pixel visibility or GPU execution time. A report uses its actual accumulated duration even if it exceeds the configured interval. The console prints session statistics once at shutdown.

FPS is sampleCount / elapsedSeconds. Mean frame duration is 1000 × elapsedSeconds / sampleCount. The maximum is retained separately; an average of instantaneous FPS values is not used.

The timer samples consecutive glfwSwapBuffers return points. It includes intervening events, input, body collision/movement, edits and synchronous mesh rebuilding when requested, rendering commands, diagnostic work and presentation waits. This measures application cadence, not exclusive CPU/GPU execution time, utilization percentage or physical display timestamps. VSync can constrain that cadence. Physics time clamping does not affect these measured samples. Physics input elapsed time and swap-return intervals are separate scopes; a session maximum alone cannot reconstruct discarded simulation time.

The first presentation after startup or resume establishes a baseline without producing an interval sample. On inactivity, the report window and previous timestamp are reset; accepted session totals remain. The title shows warming up or paused as appropriate. Counts in the title and session summary describe the last sampled frame, not total submissions across the interval.

CPU collision entered the runtime loop in checkpoint 3.23. Checkpoint 3.24 adds bounded fixed physics ticks and support queries to the sampled application cadence. F9 cell queries aggregate initial validation, support/snap and movement across this frame's ticks, excluding selection, editing and meshing. They are neither elapsed CPU time nor all frame lookups. Tick counts can be zero at high render rates; physics accepts at most 0.1 second/12 ticks per active frame while cadence samples remain uncapped.

## Recorded observations

Raw summaries and their measurement limitations are retained in [Benchmark History](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History).

## Planned extensions

Frame-time sample export, history, percentiles and repeatable benchmarks remain planned. Process/system memory, CPU usage, GPU timing and hardware sensors are not implemented. Storage capacity is not a RAM/VRAM reading.

The first graphical panel is planned as a compact overlay anchored in the bottom-right corner, with a dark background, light aligned text and a small edge margin. The current display is still the window title. The independent statistics module can feed that overlay later.

Comparable captures require a Release build, source commit, scene, camera route, actual framebuffer resolution, VSync/frame-cap setting and measurement interval. GPU timing requires separate asynchronous queries; memory figures require explicit process/system and resident/private/resource scopes.

## Workload changes in checkpoint 3.24

The intact gameplay arena has 1,055 represented blocks and 4,540 submitted triangles, compared with the original fixture's 27/156. It uses the same four resident regions but more mesh geometry. Back-face culling can reduce rasterization/fragment work without changing submitted triangle or draw counters; FPS under a presentation cap does not isolate the saving.

The three recorded 3.24 final frames differ from the intact arena and from each other. Even Release's 1,055 represented-block count accompanies 4,628 triangles, so the block count alone does not establish unchanged geometry. These are contextual runtime observations rather than controlled before/after physics or culling measurements. Raw summaries and missing metadata are retained in Benchmark History.

## Presentation work in checkpoint 3.25

Visual interpolation adds bounded current-body, historical-envelope and rounded-result queries to the measured application cadence. F9 View queries counts only the display sample; the extra view sample performed by a gameplay click is outside that counter. Physics queries, ray traversal and mesh work remain separate. A per-query budget does not impose a frame-wide total lookup limit.

F10 OFF still records adjacent physics ticks and validates the current view, so it does not restore the complete 3.24 code path. ON normally adds a one-tick delayed positional blend; unsafe history uses a current-pose fallback. This changes presentation and CPU work without adding mesh draws or changing physical integration. Smoothness, application cadence, latency and GPU throughput require separate observations.

The 3.25 captures were reported with maximized windows and VSync ON. Interpolation was enabled with momentary OFF checks; their placement/duration within each capture was not recorded. These session summaries are therefore not an isolated ON-versus-OFF comparison. Their final 1,024/4,352 block/triangle counts also differ from the intact 1,055/4,540 arena reference. Full details remain in Benchmark History.
