# Performance Diagnostics

## PERFORMANCE DIAGNOSTICS

The window title updates after approximately 0.5 seconds of accepted intervals and shows FPS, average/maximum milliseconds per interval, and the last sampled frame's blocks/draws/triangles. blocks now counts distinct cells represented by faces in submitted chunk meshes; draws counts actual indexed triangle and array line calls; triangles is the triangle-index count divided by three, and line verts records the submitted line vertices when nonzero. These figures do not establish pixel visibility or GPU execution time. A report uses its actual accumulated duration even if it exceeds the configured interval. The console prints session statistics once at shutdown.

FPS is sampleCount / elapsedSeconds. Mean frame duration is 1000 × elapsedSeconds / sampleCount. The maximum is retained separately; an average of instantaneous FPS values is not used.

The timer samples consecutive glfwSwapBuffers return points. It includes intervening events, input, body collision/movement, edits and synchronous mesh rebuilding when requested, rendering commands, diagnostic work and presentation waits. This measures application cadence, not exclusive CPU/GPU execution time, utilization percentage or physical display timestamps. VSync can constrain that cadence. Camera delta clamping does not affect samples.

The first presentation after startup or resume establishes a baseline without producing an interval sample. On inactivity, the report window and previous timestamp are reset; accepted session totals remain. The title shows warming up or paused as appropriate. Counts in the title and session summary describe the last sampled frame, not total submissions across the interval.

Checkpoint 3.22 introduced CPU collision APIs without calling them from the game loop. Checkpoint 3.23 uses them during runtime movement and placement protection, so their work contributes to the sampled cadence. These summaries still do not isolate query time. F9 controller lookups count World queries within the latest movement call, excluding selection, editing and meshing; they are neither elapsed time nor a frame-wide query total.

## Recorded observations

Raw summaries and their measurement limitations are retained in [Benchmark History](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History).

## Planned extensions

Frame-time sample export, history, percentiles and repeatable benchmarks remain planned. Process/system memory, CPU usage, GPU timing and hardware sensors are not implemented. Storage capacity is not a RAM/VRAM reading.

The first graphical panel is planned as a compact overlay anchored in the bottom-right corner, with a dark background, light aligned text and a small edge margin. The current display is still the window title. The independent statistics module can feed that overlay later.

Comparable captures require a Release build, source commit, scene, camera route, actual framebuffer resolution, VSync/frame-cap setting and measurement interval. GPU timing requires separate asynchronous queries; memory figures require explicit process/system and resident/private/resource scopes.
