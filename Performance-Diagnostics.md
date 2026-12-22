# Performance Diagnostics

## PERFORMANCE DIAGNOSTICS

The window title updates after approximately 0.5 seconds of accepted intervals and shows FPS, average/maximum milliseconds per interval, and the last sampled frame's blocks/draws/triangles. blocks now counts distinct cells represented by faces in submitted chunk meshes; draws counts actual indexed triangle and array line calls; triangles is the triangle-index count divided by three, and line verts records the submitted line vertices when nonzero. These figures do not establish pixel visibility or GPU execution time. A report uses its actual accumulated duration even if it exceeds the configured interval. The console prints session statistics once at shutdown.

FPS is sampleCount / elapsedSeconds. Mean frame duration is 1000 × elapsedSeconds / sampleCount. The maximum is retained separately; an average of instantaneous FPS values is not used.

The timer samples consecutive glfwSwapBuffers return points. It includes intervening events, input, edits and synchronous mesh rebuilding when requested, rendering commands, diagnostic work and presentation waits. This measures application cadence, not exclusive CPU/GPU execution time, utilization percentage or physical display timestamps. VSync can constrain that cadence. Camera delta clamping does not affect samples.

The first presentation after startup or resume establishes a baseline without producing an interval sample. On inactivity, the report window and previous timestamp are reset; accepted session totals remain. The title shows warming up or paused as appropriate. Counts in the title and session summary describe the last sampled frame, not total submissions across the interval.

The CPU collision APIs added in checkpoint 3.22 are not called from the game loop yet. Runtime FPS summaries from that checkpoint do not measure their query cost. Edited geometry, outline presence, route, presentation waits and run duration still affect these summaries; measuring query cost will require a separate workload and timing scope.

## Recorded observations

I keep the raw summaries and their measurement limitations in [Benchmark History](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History).

## Planned extensions

Frame-time sample export, history, percentiles and repeatable benchmarks remain planned. Process/system memory, CPU usage, GPU timing and hardware sensors are not implemented. Storage capacity is not a RAM/VRAM reading.

The first graphical panel is planned as a compact overlay anchored in the bottom-right corner, with a dark background, light aligned text and a small edge margin. The current display is still the window title. The independent statistics module can feed that overlay later.

For future comparisons, I will record a Release build, commit, scene, camera route, resolution, VSync/frame-cap setting and measurement interval. GPU timing will require separate asynchronous queries; memory figures will identify their process/system and resident/private/resource scopes.
