# Performance Diagnostics

## PERFORMANCE DIAGNOSTICS

In normal interactive mode, the window title updates after approximately 0.5 seconds of accepted intervals and shows FPS, average/maximum milliseconds per interval, and the last sampled frame's blocks/draws/triangles. blocks now counts distinct cells represented by faces in submitted chunk meshes; draws counts actual indexed triangle and array line calls; triangles is the triangle-index count divided by three, and line verts records the submitted line vertices when nonzero. These figures do not establish pixel visibility or GPU execution time. A report uses its actual accumulated duration even if it exceeds the configured interval. The console prints session statistics once at shutdown.

FPS is sampleCount / elapsedSeconds. Mean frame duration is 1000 × elapsedSeconds / sampleCount. The maximum is retained separately; an average of instantaneous FPS values is not used.

The interactive timer samples consecutive glfwSwapBuffers return points. It includes intervening events, input, body collision/movement, edits and synchronous mesh rebuilding when requested, rendering commands, diagnostic work and presentation waits. This measures application cadence, not exclusive CPU/GPU execution time, utilization percentage or physical display timestamps. VSync can constrain that cadence. Physics time clamping does not affect these measured samples. Physics input elapsed time and swap-return intervals are separate scopes; a session maximum alone cannot reconstruct discarded simulation time.

The first presentation after startup or resume establishes a baseline without producing an interval sample. On inactivity, the report window and previous timestamp are reset; accepted session totals remain. The title shows warming up or paused as appropriate. Counts in the title and session summary describe the last sampled frame, not total submissions across the interval.

CPU collision entered the runtime loop in checkpoint 3.23. Checkpoint 3.24 adds bounded fixed physics ticks and support queries to the sampled application cadence. F9 cell queries aggregate initial validation, support/snap and movement across this frame's ticks, excluding selection, editing and meshing. They are neither elapsed CPU time nor all frame lookups. Tick counts can be zero at high render rates; physics accepts at most 0.1 second/12 ticks per active frame while cadence samples remain uncapped.

## Recorded observations

Raw summaries and their measurement limitations are retained in [Benchmark History](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History).

## Planned extensions

Raw frame-interval export and repeatable render-only captures are implemented. The wiki now provides comparison charts. In-game graphical history, percentile reports, memory workloads and broader simulation benchmarks remain planned. Optional benchmark GPU timing is implemented; process/system memory, CPU usage and hardware sensors are not. Storage capacity is not a RAM/VRAM reading.

Press **F3** to show or hide the lower-right panel. **F4** shows it and alternates text size. The scale adapts to framebuffer dimensions. FPS and mean frame time cover the last completed half-second reporting window. XYZ shows the latest sampled global feet position in block units. QUADS counts submitted full-cube faces (six indices each). DRAWS counts world and line draws before the panel blit. These submission counts describe the last frame in that window. The display starts with dashes, pauses on focus loss and resets its sampling window on resume. Fields that exceed the available width also show dashes. F9 prints full coordinates. Automated exploration and render benchmarks omit the overlay.

Comparable captures require a Release build, source commit, scene, camera route, actual framebuffer resolution, VSync/frame-cap setting and measurement interval. GPU timing uses the separate asynchronous scope below; memory figures require explicit process/system and resident/private/resource scopes.

## Workload changes in checkpoint 3.24

The intact arena fixture used by the demo and arena benchmark has 1,055 represented blocks and 4,540 submitted triangles, compared with the original fixture's 27/156. It uses the same four resident regions but more mesh geometry. Back-face culling can reduce rasterization/fragment work without changing submitted triangle or draw counters; FPS under a presentation cap does not isolate the saving.

The three recorded 3.24 final frames differ from the intact arena and from each other. Even Release's 1,055 represented-block count accompanies 4,628 triangles, so the block count alone does not establish unchanged geometry. These are contextual runtime observations rather than controlled before/after physics or culling measurements. Raw summaries and missing metadata are retained in Benchmark History.

## Presentation work in checkpoint 3.25

Visual interpolation adds bounded current-body, historical-envelope and rounded-result queries to the measured application cadence. F9 View queries counts only the display sample; the extra view sample performed by a gameplay click is outside that counter. Physics queries, ray traversal and mesh work remain separate. A per-query budget does not impose a frame-wide total lookup limit.

F10 OFF still records adjacent physics ticks and validates the current view, so it does not restore the complete 3.24 code path. ON normally adds a one-tick delayed positional blend; unsafe history uses a current-pose fallback. This changes presentation and CPU work without adding mesh draws or changing physical integration. Smoothness, application cadence, latency and GPU throughput require separate observations.

The 3.25 captures were reported with maximized windows and VSync ON. Interpolation was enabled with momentary OFF checks; their placement/duration within each capture was not recorded. These session summaries are therefore not an isolated ON-versus-OFF comparison. Their final 1,024/4,352 block/triangle counts also differ from the intact 1,055/4,540 arena reference. Full details remain in Benchmark History.

## Controlled render-only protocol (checkpoint 3.26)

Use the Release overview/away commands in Getting Started, one invocation per capture. Without --benchmark-scene, both use the intact player_arena_v1 scene and a fixed render-space eye (32,36,40). overview points toward the origin; away points outward. Gameplay physics, player movement, editing and target selection are excluded; the crosshair remains. With frustum disabled both submit 1,055 represented blocks, 13 draws, 4,540 triangles and four line vertices; enabled overview retains those counts, while enabled away submits only the crosshair.

The runner waits for focus and a valid framebuffer before starting, reserves sample storage before measurement, then discards two measured seconds of warmup. The whole interval crossing the warmup target is discarded. The first swap establishes the clock baseline; subsequent return-to-return differences are stored uncapped. Completion requires at least ten sampled seconds and can overshoot by one whole interval. The default cap is 100,000 samples with a hard accepted plan limit of 1,000,000. Exhausting capacity before duration, changed counters, invalid timing, lifecycle interruptions or an OpenGL error invalidates completion. Two-second warmup is an initial repeatable protocol, not proof of thermal stabilization.

Disk export happens after measurement. A unique local benchmark-results/<case>-<report-time>-<attempt>/ directory contains frames.csv and summary.txt. The folder timestamp describes report creation, not a measured interval or capture-start time. Version-2 and version-3 cadence CSV columns are sample (zero-based), frame_seconds, blocks, draws, triangles, line_vertices, meshes_considered, meshes_submitted and meshes_culled. Version-3 optionally adds a separate GPU CSV. Version-1 files preserve their original six columns; missing decision fields are unavailable, not inferred zeros. The summary includes status/reason, exact duration, samples, FPS/mean/maximum, case, scene, window/framebuffer dimensions, camera/projection, mesh bounds, GL identification and requested swap interval. Numeric output uses a dot decimal separator and sufficient double precision. The CSV is published before the final summary; interrupted I/O may leave temporary files and is reported as failure. Completed files do not overwrite earlier captures.

The measured scope is static_render_swap_cadence: CPU event/render work and presentation waits between swap returns, not GPU execution duration or physical display timestamps. Default swap 1 and --no-vsync swap 0 are requests; driver overrides are not measured. Do not compare these controlled render-only numbers directly against prior interactive sessions that include physics, edits, routes and different durations.

BuildInfo.hpp is generated from its tracked template at CMake configuration time. source_revision_at_configure and source_tree_at_configure describe that context; a dirty tree is expected while implementing a checkpoint. Reconfigure and rebuild after committing when collecting a clean-source context. These fields and later accepted-source links are not a fingerprint proving a historical executable's exact source. Missing Git gives unavailable values.

The first four retained captures are all Release, at 960 × 540 window/framebuffer. The initial chat labels Debug/Release were clarified as overview/away; they are not a Debug-versus-Release experiment. See Benchmark History for exact results and sample locations of maxima. Single captures do not establish a statistically reliable throughput ranking or identify a spike's cause.

## Sharing future results

Keep summary.txt, frames.csv, and any optional host_samples.csv or gpu_samples.csv files locally. For an ordinary completed checkpoint, provide the capture-directory paths and any visual/regression observations; the files carry the case, build type, dimensions and swap request. Manual transcription of each summary is no longer required when these local paths are accessible. Keep full CSVs for later spike/percentile analysis. For a different computer or inaccessible path, attach the relevant files or paste the summary plus relevant observations. Aborted captures must remain labeled and separate from completed runs. Raw machine-local reports are not automatically published to Git; selected results and limitations are documented in Benchmark History.

## Frustum decisions and version-2 reports

frustum_culling=on/off identifies the actual renderer mode. The summary fields last_meshes_considered, last_meshes_submitted and last_meshes_culled were introduced in format_version=2 and remain in versions 3 and 4; the first six CSV columns remain unchanged. The static protocol rejects changes in any of the three decision fields during capture, just as it rejects changes in geometry counters. In the title, meshes submitted/considered and culled describe the latest sampled frame. World storage and cached-resource counts are separate.

The eight 3.27 reports cover every Release overview/away × on/off × requested swap1/0 combination at 960 × 540. Away/on consistently rejects four resident meshes, reducing world submissions to zero while retaining the one-draw crosshair. Overview saves no submissions, so plane-test overhead can matter. The same-executable disabled mode is the principal comparison control; back-face culling remains enabled in both modes. One run per combination does not establish a statistically reliable throughput gain, GPU execution cost or bottleneck diagnosis. Full results and spike indices remain in Benchmark History.

The captured source context is 798cb9c with dirty implementation changes, as expected before the 3.27 commit. After measurements, the main call's already-default BenchmarkPlan argument was made explicit to address an editor diagnostic; this preserves settings but means the final committed text includes a small post-capture clarification. Accepted-source commit links do not independently identify the historical executable. Old captures are never relabeled in place.

## Workload scaling in checkpoint 3.28

--benchmark-scene selects arena, islands8 or islands64 independently of overview/away. Both synthetic fixtures reserve the same eight regions/64 chunks, share their outer extent, camera and projection, and differ in the number of occupied mesh slots. Each island has identical local geometry. Increasing islands from 8 to 64 also increases vertices, draw calls and pixel work; it does not isolate a single subsystem's cost. World construction and initial uploads remain outside the measured interval.

Before warmup, the runner checks actual cached mesh count, represented cells, indices and projection against the selected specification. It exports benchmark_scene and versioned scene_id, expected_world_regions/expected_world_occupied_blocks from the fixture contract, and cached_represented_blocks/cached_vertices/cached_indices from actual resource records. Expected values are not runtime memory readings or direct World queries performed by Renderer. The nine cadence columns introduced in version 2 remain unchanged in versions 3 and 4; GPU data uses a separate file.

The ten accepted captures are all Release at 960 × 540. Two default-arena regression runs requested swap 1, while eight islands runs requested swap 0. Every islands/camera/frustum combination has one run, and all per-frame counters match the fixture contract. In islands64 away, enabled frustum submits only one crosshair draw versus 193 draws disabled. This demonstrates avoided submissions in that workload; it does not establish exclusive CPU/GPU cost or a general throughput percentage. Overview submits the same geometry in either mode. Repeat matched trials and obtain finer timing scopes before assigning causes or selecting a new optimization.

All reports retain c21bb4d/dirty configuration-time context, expected while implementing 3.28. Accepted-source links associate committed checked files without relabeling old reports or proving a historical binary fingerprint. Detailed observations and peak sample indices remain in Benchmark History.

## Asynchronous GPU elapsed scope (checkpoint 3.29)

| Signal | Scope | Interpretation |
| --- | --- | --- |
| frame_seconds | Consecutive accepted swap-return timestamps; CPU event/render/diagnostic work and presentation waits. | Application cadence, not isolated CPU or GPU time. |
| gpu_elapsed_ns | GL_TIME_ELAPSED around drawFrame: clear, submitted world geometry and lines. The enclosing swap call is outside the query. | A GPU command-timeline interval, potentially including scheduling, dependencies and submission gaps; not exclusive continuously busy time or utilization. |
| gpu_coverage | ready GPU rows / accepted cadence rows. | Measurement availability, not percent GPU usage. |

--gpu-timing is benchmark-only and off by default. Eight queries are allocated before warmup; availability is polled before reading a 64-bit result. Busy slots are not overwritten. Each accepted frame keeps its original query tag, even when its result arrives several frames later. No per-frame blocking result read or glFinish is added. Query overhead can affect the cadence: compare matched flag-off runs rather than interpreting instrumentation as free.

GPU timing was introduced in format_version=3; current exports use version 4. frames.csv still has nine cadence columns; gpu_samples.csv exists only with timing on and contains sample,gpu_status,gpu_elapsed_ns. ready has integer nanoseconds (including valid zero); skipped means no free slot; unavailable means an issued retained query did not produce a safe result before finalization. The last two states have blank durations. Pending never appears in a final report. GPU mean/maximum use only ready rows and are unavailable with no ready rows; missing is never filled with zero. Summary statistics are not averages over an invented full-coverage population.

After cadence ends, polling has a 0.25-second target limit outside measurement; closing can shorten it. There is no forced result read when the limit expires. Counter usefulness is checked before capture; conservative host issue-to-read latency must fit the reported counter's range. Late unsafe results become unavailable. Reported counter bits do not guarantee nanosecond precision. Driver/query errors invalidate capture; otherwise a completed cadence can coexist with partial or zero GPU coverage. A missing subset may be biased.

Raw CSVs are closed/published before the final summary. GPU row count must match accepted cadence rows before an output directory is created. Old version-1/2 reports retain their original format and context. The four accepted timing-on runs currently have full coverage; this is an observed result, not a future completion requirement. Cadence minus GPU duration must not be labeled CPU execution time, and neither measure alone identifies the limiting subsystem.

The [benchmark dashboard](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-History) shows matched profiles, while [Benchmark Environment](https://github.com/Vallemoss/voxel-lab/wiki/Benchmark-Environment) records the reference PC. Current machine declarations do not fill missing hardware/settings fields in older reports. Thermal state, actual presentation behavior and background load were not logged.

## Host draw-call wall scope (checkpoint 3.30)

--host-timing is optional and benchmark-only. It records steady_clock time immediately around drawFrame: matrix/frustum work, synchronous API calls, and any waits or preemption inside that interval. Event handling, the enclosing swap call, GPU query boundaries and accepted-sample storage are excluded. This measures elapsed host wall time, not exclusive CPU execution, CPU utilization or GPU completion. It overlaps other timing scopes and must not be added to GPU elapsed or recovered by subtracting GPU from cadence.

Version 4 keeps the nine cadence columns and the optional GPU schema. host_samples.csv contains sample,host_draw_seconds only when enabled. Host indices match accepted cadence samples; warmup, the first baseline and rejected final frames produce no extra rows. Zero is valid. Missing data is represented by the disabled mode, not a fabricated zero; invalid enabled data aborts with invalid_host_timing. Empty captures have unavailable host statistics. Final validation precedes output-directory creation, and all CSVs are published before the summary.

The summary owns host_timing, host_timing_scope, host_samples, host_mean_ms and host_max_ms. Clock identity and nominal period are separate metadata; nominal units do not guarantee read precision. Flag off performs no host-clock queries, although the larger optional sample layout is shared by both modes. When both timers are on, the GPU interval includes the two host timestamp calls. Use same-executable controls with the same timer settings rather than treating instrumentation as free.

## Repetitions and current development direction

The 3.30 series uses three separate processes per profile, each with its own two-second measured warmup and ten-second sampled target. Round two reverses the fixed order. This is a small descriptive protocol, not a randomized experiment or proof of thermal stabilization. Summaries use per-run means and their observed minimum/median/maximum; no confidence interval is inferred from treating frame rows as independent trials. Complete raw reports and the collection order are retained.

Current captures validate the measurement path and avoided submissions in the synthetic fixture. They do not measure terrain generation, streaming, gameplay simulation or a large generated world. Checkpoint 3.32 integrates finite generated terrain into normal gameplay, while static captures retain their separate fixtures. Additional renderer optimizations are deferred until representative generated workloads expose a concrete need. Existing captures remain useful regression controls; no further optimization milestone is a prerequisite for starting terrain generation.

## Terrain-sampler scope (checkpoint 3.31)

No new owner performance capture is added for the CPU-only sampler. Existing static arena/island reports remain renderer regression controls with their original source/build context. They do not measure generation cost. New generation or generated-world performance claims require a reproducible workload and an explicit timed scope after integration.

## Generated terrain and compatibility control (checkpoint 3.32)

The checkpoint 3.32 fixture stores 15,826 blocks and represents 3,743 blocks in cached meshes; these differ from per-frame submitted counters. Terrain construction, initial mesh upload, physics, edits and safe-spawn queries are outside the existing static render benchmark. No generated-terrain performance claim is inferred from a static islands capture.

One Release/islands64/overview regression at 960 × 540, requested swap 0 and frustum off, reconciles all 33,353 raw intervals and preserves the fixture counters. Host/GPU timing are off. Its report retains the configure-time 2938852/dirty context. See [Procedural Terrain](https://github.com/Vallemoss/voxel-lab/wiki/Procedural-Terrain#benchmark-compatibility-control) for the result and provenance. This single control is separate from the repeated checkpoint-3.30 comparisons.

## Chunk-generation scope (checkpoint 3.33)

No new owner capture is required for this structural generation milestone. The same terrain data and fixture geometry are preserved; repeated column evaluation across vertical chunks is allowed and no faster-generation claim is made. Static benchmark scopes and historical charts remain unchanged.

Future octave/3D-density prototypes need separate measurements of generation requests and mesh rebuilding, with seed, settings, version and generated extent recorded. More sample positions or octaves imply more evaluations in a straightforward implementation, not a fixed frame-rate penalty. Runtime loading must bound work and preserve edits before any comparison is meaningful.

## Region lifecycle scope (checkpoint 3.34)

Static render captures exclude region activation, caching and regeneration. The 512-key limit bounds pending mesh notifications for region transitions. It does not guarantee a frame-time budget. Exploration v3 added host scopes. Separating generation from cache restoration and discard checks remains useful for further work.

## Streaming scope (checkpoint 3.35)

In checkpoint 3.35 the interactive frame interval included the entire synchronous shift and mesh update. Static benchmarks still use fixed fixtures. A transition temporarily copies the current region maps, prepares incoming chunks and may regenerate candidates to check for edits. The active and cached counts do not represent peak memory. Future measurements should separate stable movement, single-axis and diagonal shifts, cache hits, clean eviction and returns to the origin.

## Terrain shift timing (checkpoint 3.36)

A local Release diagnostic compared the synchronous 3.35 path with the incremental 3.36 path on the reference PC. The test used a hidden 320 × 180 OpenGL context, the default seed, no edits and five successive target centers in X/Z order (1,0), (2,1), (3,2), (4,3), (5,4). Each version ran six rounds with a fresh world each round. The first round was discarded, leaving 25 shifts per version.

| Host measurement | 3.35 | 3.36 |
| --- | ---: | ---: |
| Median of the longest call in each shift | 24.055 ms | 2.255 ms |
| Longest observed call | 25.564 ms | 3.796 ms |
| Median summed work per shift | 24.055 ms | 24.863 ms |
| Loading calls per shift | 1 | 45–53 |

The timer used `steady_clock`. A 3.35 call included the synchronous window change and mesh synchronization. A 3.36 call advanced one loading step. The diagnostic drained prior GPU work before each shift and issued successive calls without presentation waits or gameplay simulation. It measured host wall time including driver calls, excluding actual drawing, presentation, and any outstanding GPU work after return.

The largest single update became smaller while total median work increased slightly. At 60 active updates per second, 45–53 calls would take approximately 0.75–0.88 seconds to publish. This estimate assumes uninterrupted progress. The results do not measure FPS, GPU execution time or end-to-end walking performance.

## Exploration capture (checkpoint 3.37)

The dedicated `exploration_benchmark` runs `flat_x144_return_v1`. It uses seed 1337, minimum and maximum surface height zero, full opaque Grass at Y=0, eight active regions and up to eight cached regions. No edits occur. Physics runs two 120 Hz ticks per update. The player walks at three units per simulated second, 144 units east and back. The camera follows the interpolated eye, faces along the walk and looks down 15 degrees. The same renderer, loading budgets and collision rules as gameplay are used. Aim selection and gameplay input are excluded.

The initial 120 stationary updates warm the renderer. The next 5,760 updates form the capture. These are fixed update counts, not measured wall-time warmup or duration targets. A paced run normally takes about 98 seconds on a 60 Hz display. Driver behavior determines whether a requested swap interval actually paces presentation. The report records the request and measured cadence.

| Field or file | Scope |
| --- | --- |
| `frames.csv / interval_s` | Time between consecutive swap returns, including events, physics, loading, memory sampling, view work, rendering and swap waits. |
| `physics_s` | Host duration of the fixed-step physics call. |
| `loading_s` | Host duration of one terrain-loading call. `mesh_work=1` identifies calls that entered the mesh phase. |
| `draw_s` | Host duration of `drawFrame`; driver submission can return before GPU execution finishes. |
| `transitions.csv` | Request and commit sample indices and wall latency from the first loading call to publication. |
| `working_set_bytes` | Process resident working set, including shared and private pages. |
| `private_commit_bytes` | Process private committed memory. It does not measure dedicated GPU VRAM. |
| `summary.txt` | Format, completion status, configure-time source context, requested options, framebuffer, renderer and derived metrics. |

Memory is sampled every 60 updates using [GetProcessMemoryInfo](https://learn.microsoft.com/en-us/windows/win32/api/psapi/nf-psapi-getprocessmemoryinfo) and [PROCESS_MEMORY_COUNTERS_EX](https://learn.microsoft.com/en-us/windows/win32/api/psapi/ns-psapi-process_memory_counters_ex). Empty CSV memory fields mean no reading for that update. The summary reports the largest sampled value and the count of valid readings. Those sampled maxima can miss transient peaks and include recorder storage and driver allocations. On systems without this API the count is zero.

FPS is sample count divided by summed intervals. Percentiles use nearest rank, with index ceil(q × N) in ascending order. `low_1_percent_fps` is the reciprocal of the mean duration of the slowest ceil(N/100) intervals. Max frame time is retained separately. Every statistic uses the same accepted interval set.

Visible captures abort on focus loss, closure or changed framebuffer size. Hidden captures skip the focus requirement and are labeled in the report. The fixed simulation clock means uncapped captures measure route throughput. Their wall-time transition latencies differ from paced gameplay. Compare captures with the same build, visibility, pacing, route and machine settings.


### Initial local observations

Both accepted runs used Release revision e8cb4f9 with a clean configure-time tree, a hidden 960 × 540 window, the reference RTX 2060 PC and the same flat route. Each contains 5,760 intervals, eight shifts and 96 valid memory readings. [Summary and transition records](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/exploration-3-37.json) preserve the full precision values. Raw frame files remain locally in benchmark-results.

| Metric | Swap 0 requested | Swap 1 requested |
| --- | ---: | ---: |
| FPS | 2,288.04 | 59.96 |
| Mean interval | 0.437 ms | 16.677 ms |
| P99 interval | 1.017 ms | 16.985 ms |
| Maximum interval | 3.542 ms | 70.476 ms |
| 1% low | 729.36 FPS | 47.62 FPS |
| Median request-to-publication latency | 30.32 ms | 791.76 ms |
| Maximum request-to-publication latency | 32.60 ms | 816.96 ms |
| Largest sampled working set | 76.41 MiB | 69.12 MiB |
| Largest sampled private commit | 82.52 MiB | 73.45 MiB |

The paced run's longest interval coincided with a 70.290 ms host loading call. Its cause is unresolved. Scheduling, driver behavior and the loading operation need repeated observations before attribution. The uncapped run's longest loading call was 1.279 ms.

These are one run per setting, collected as initial functional and reporting checks. Hidden presentation, different real durations and periodic memory sampling limit comparison. The flat route exercises streaming and collision without terrain-height obstacles. A representative gameplay benchmark still needs varied terrain, jumps, edits and multiple repeated runs. No conclusion about multithreading or a speed comparison with Minecraft follows from these captures.


## Exploration scenarios (checkpoint 3.38)

Checkpoint 3.38 introduced `exploration_v2`. The flat route remains `flat_x144_return_v1` with 5,760 captured updates. The new `hills_jump_edits_x144_return_v1` uses the default seed 1337 and surface range 8..20.

The hills controller requests an automatic jump when grounded, walks toward X=144, reverses, and walks back to zero. It stops after returning, landing and completing any pending transition. It permits up to 12,000 captured updates, then reports failure if unfinished. It uses the existing physics and collision code. This is a repeatable diagnostic controller, without claiming to reproduce a human's path choices.

Two deterministic edits are applied and synchronized before warmup. Both are verified from stored content on return. The sampled physics and terrain work therefore include an edited world, while setup costs stay outside the measured intervals. No edit occurs during an in-flight transition in this workload; the separate OpenGL integration test covers cancellation on such edits.

| Additional v2 field | Meaning |
| --- | --- |
| `y`, `grounded`, `jumped` | Physical feet Y, final support state and whether a jump occurred during the update. |
| `work_stage` | Stage at loading-call entry: −1 means no prior candidate, 0 snapshot, 1 activation, 2 old-cache checks, 3 outgoing-cache checks, 4 mesh work. |
| `minimum_surface_y`, `maximum_surface_y`, `seed` | Generator settings for this capture. |
| `expected_edits` | Number of setup edits checked before reporting completion. |
| `simulated_capture_seconds` | Accepted update count times 1/60 second. This can vary with hills collisions and jumps. |

The stage field describes entry state. A call can finish a stage or begin another, and a new candidate's first snapshot is labeled −1. The measured loading duration includes all work performed in that call. The series JSON preserves the complete worst-frame row for attribution.

Compare variation within the same route and presentation mode. Terrain height, jump timing and edited cache contents change the workload. Hidden, uncapped results describe throughput under that setup. Repeating a hidden capture does not establish visible gameplay performance.


### Repeated local observations

The accepted series use Release revision 35de222 with a clean configure-time tree, a hidden 960 × 540 context and the reference RTX 2060 PC. Each series contains three independent process launches with the same 120-update warmup. Every completed run is included. The two series use different routes and presentation settings, so the following rows describe variation within each series.

| Scenario / requested swap | Run | Frames | FPS | P99 ms | Maximum ms | 1% low FPS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Hills / 0 | 1 | 6,134 | 2,074.28 | 2.422 | 4.987 | 326.76 |
| Hills / 0 | 2 | 6,134 | 2,003.74 | 2.580 | 17.999 | 230.19 |
| Hills / 0 | 3 | 6,134 | 2,034.11 | 2.473 | 6.175 | 300.22 |
| Flat / 1 | 1 | 5,760 | 59.88 | 20.391 | 128.187 | 39.37 |
| Flat / 1 | 2 | 5,760 | 59.93 | 18.974 | 62.248 | 39.07 |
| Flat / 1 | 3 | 5,760 | 59.85 | 19.892 | 77.477 | 37.66 |

All hills runs completed 151 jumps, eight transitions and both edit checks. All flat runs completed eight transitions. The flat series' longest interval coincided with 127.991 ms in the mesh preparation phase. The other two flat maxima occurred with no candidate at entry and less than 0.001 ms in the loading call. A hills maximum also occurred while loading was idle. These observations do not assign all spikes to terrain generation or demonstrate that worker threads would remove them.

The paced flat series was collected after the unpaced hills series. The machine was not isolated from other desktop activity. Hidden presentation and driver or scheduler effects remain possible contributors. Future work should separate CPU mesh construction, GL upload, publication and presentation waits, then repeat the same protocol.

Full-precision [hills series](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/exploration-3-38-hills.json) and [paced flat series](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/exploration-3-38-flat-paced.json) retain each summary, transition list and worst-frame row. Raw frame CSVs remain local and Git-ignored.

## Loading attribution (checkpoint 3.39)

Report format `exploration_v3` adds optional host instrumentation to the exploration path. Ordinary game calls use the default null record. The benchmark enables the record for every loading update. Its additional clock queries have a cost, so comparisons with v1/v2 must account for the changed instrumentation.

| New field | Measured interval |
| --- | --- |
| `terrain_step_s` | One preparation step, including snapshot, activation/restoration, cache validation or completion bookkeeping. |
| `generation_s` | Calls to the region generator, including regeneration used to check whether cached data is unchanged. Nested inside terrain_step_s. |
| `mesh_build_s` | CPU buildChunkMesh calls, including missing-chunk probes and temporary allocation. |
| `upload_s` | Host calls in uploadMesh, including GL buffer allocation and data submission. |
| `publication_s` | Commit of replacement meshes, World map swaps and destruction of the old staged snapshot. |
| `swap_s` | The glfwSwapBuffers call before the frame's final timestamp. |
| `rebuilt_chunks`, `uploaded_meshes` | Per-update work counts. Empty present chunks count as rebuilt; missing chunks do not. |
| `upload_bytes` | Submitted vertex and index payload bytes in successful uploads. |

terrain_step_s, mesh_build_s, upload_s and publication_s are disjoint and fall within loading_s. **Do not add generation_s to their sum**, because it is already inside terrain_step_s. The difference between loading_s and the disjoint sum includes request validation, capacity allocation, setup and other uninstrumented work.

swap_s is part of interval_s. Driver waits may also occur during uploads or drawing, so swap_s alone does not describe all presentation-related waiting. The timers do not insert glFinish or force completion of GPU commands. A long host span can include scheduler interruptions as well as the measured function's work.

Unattributed frame time can be calculated as interval_s minus physics_s, loading_s, draw_s and swap_s. It includes event processing, view/camera work, memory sampling, GL error checks and recorder overhead. Similarly, loading_s minus its four disjoint components includes setup and checks outside the measured functions. Preserve these residuals when investigating peaks.

### Six runs at fe81d5d

Release, clean tree at configure time, hidden 960x540 framebuffer on the RTX 2060. Each row is a separate launch with eight transitions. Hills requests interval 0 (6,134 updates). Flat requests interval 1 (5,760 updates). Compare within a route only. All times are in **ms**. P99 and max describe individual frame intervals. The remaining columns are totals over the run, with generation included in terrain.

| Route and run | P99 | Max | Terrain | Of which generation | CPU mesh | Upload | Publish | Swap |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| hills 1 | 2.308 | 5.389 | 10.292 | 2.203 | 178.775 | 8.205 | 3.264 | 2419.427 |
| hills 2 | 2.867 | 34.955 | 13.187 | 2.209 | 231.535 | 21.044 | 3.462 | 2585.538 |
| hills 3 | 2.204 | 3.521 | 10.829 | 2.203 | 173.930 | 9.700 | 3.394 | 2333.579 |
| flat-paced 1 | 19.327 | 62.154 | 17.464 | 2.342 | 113.177 | 28.248 | 3.865 | 590.362 |
| flat-paced 2 | 19.374 | 103.304 | 12.644 | 1.201 | 90.769 | 18.664 | 2.775 | 439.706 |
| flat-paced 3 | 19.705 | 54.149 | 12.074 | 1.399 | 93.530 | 25.353 | 5.313 | 530.542 |

Mesh construction is the largest measured part of loading on hills (174 to 232 ms per route, versus about 2.2 ms for generation). In hills run 2 the 34.95 ms frame includes 17.67 ms of meshing, 7.81 ms of upload and 8.31 ms in swap. In flat run 1, frame 577 leaves more than 62 ms outside the four frame scopes. The 19.48 ms loading peak in that run is a different sample (355) and mostly outside the detailed loading scopes. These timings identify work worth investigating without assigning a cause to every stall. The host was not isolated.

Full series with peak rows and transition samples: [hills](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/exploration-3-39-hills.json) and [flat, interval 1](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/data/exploration-3-39-flat-paced.json).

## CPU mesh experiments

[Methods, results and per-revision samples](https://github.com/Vallemoss/voxel-lab/wiki/Mesh-Performance) cover the mesh fixtures and the independent surface reference test.

## Streaming budgets in exploration_v4

From checkpoint 3.47, `visited_keys` counts every attempted key. A missing chunk or an air-only chunk uses one of 16 key slots. An occupied chunk also uses one of two mesh slots, even if every face is hidden. `air_chunks` records early returns and `rebuilt_chunks` now excludes them. Add both counters for the closest equivalent to v3 present-chunk counts. The inclusive update count for a shift is commit sample minus request sample plus one. The verifier reports all eight spans and total work per route. [Benchmark results](Mesh-Performance).

## Display sizes and cost

![Large lower-right panel on the 960x540 test scene](https://raw.githubusercontent.com/wiki/Vallemoss/voxel-lab/images/stats-panel.png)

The OpenGL test uses fixed example timing and position values to verify the layout. Quads and draws come from the scene. The [mode comparison and route measurements](Mesh-Performance) use separate timed trials. In a small framebuffer both settings can resolve to the same integer scale.

## Cross-revision analysis

[Paired comparisons and peak intervals](Exploration-Comparisons) separate loading, drawing and swap calls. GPU work can overlap host intervals.

## Wide-world capture

Run `.\build\release\wide_world_benchmark.exe benchmark-results\my-new-wide-capture` from the project root. The destination must not exist. The tool captures radii 12/20/32 using a fixed hidden aerial camera, Low16 and serialized GPU queries. It writes source/build provenance, every loading step, 240 frame samples per radius, geometry/process memory summaries, four horizon cache shifts per radius and raw RGBA previews. These scopes differ from interactive cadence and the older static renderer protocol. [Results and limitations](Wide-Worlds#final-clean-captures) define the fixture.

## Provenance-aware regression captures

The headless CPU suites and explicit OpenGL fixtures can be recorded with tools/run_regressions.py. --require-clean verifies that the current source revision and state match generated build metadata. The output stores validation.json, command logs and probe artifacts in a new local directory. Validation elapsed time is separate from frame or GPU performance. [The current data](Caves-and-Biomes) include paired horizon schedules and independent biome baselines.

## Runtime optimization, 3.119–3.128

[Runtime performance and movement](Runtime-Performance-and-Movement) separates main-thread construction, asynchronous horizon work, settled draw cost and sprint-speed streaming. Transparent charts, raw frames and configuration provenance preserve timing spikes and pending-work counts. Walking is 6 blocks/s and held-Shift sprint is 10 blocks/s.
