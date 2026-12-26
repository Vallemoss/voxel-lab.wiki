# Rendering

## CPU SURFACE EXTRACTION

buildChunkSurface receives a global chunk address, scans its cells and emits descriptors only for blocks owned by that chunk. ExposedFace stores the global block address, FaceDirection and BlockType. There are no GPU vertices, UVs or handles in this module.

Grass, Dirt and Stone are the supported full opaque cubes. Each owner checks only its six face-adjacent World neighbors. A known opaque neighbor hides the face even when its material differs. Known Air exposes it; diagonal contact does not cover a face. Transparent or partial shapes need separate coverage rules.

Missing neighbors expose provisional exterior faces and increment missingNeighborFaces. This is an explicit construction policy, not a claim that absent terrain is known Air. Ready means extraction succeeded under that policy and can include provisional faces. A missing target region instead returns RegionMissing with no invented geometry.

Chunk origin products and neighbor additions use long long before checking the int block-coordinate range. A whole target chunk that cannot fit returns CoordinateOutOfRange. A valid block face pointing outside the current int-addressable domain is emitted and counted in coordinateBoundaryFaces without an invalid query.

The returned std::vector still owns a snapshot; the extractor does not mutate a previously returned result. The WorldChanges/renderer layer now invalidates affected cached meshes and reruns extraction after notified changes. Greedy merging, occlusion culling and background meshing remain unimplemented; conservative chunk-frustum culling is now active. The extractor scans a complete target chunk using World queries; no performance optimum is claimed.

### Original CPU fixture

| Chunk | Opaque blocks | Faces |
| --- | ---: | ---: |
| (-1,0,-1) | 4 | 12 |
| (0,0,-1) | 6 | 17 |
| (-1,0,0) | 6 | 17 |
| (0,0,0) | 11 | 32 |
| Total | 27 | 78 |

The 5 × 5 × 1 base contributes 70 unit faces. The two pillar blocks add 12 faces before their two contacts remove four: 70 + 12 - 4 = 78. The base is now at global Y=8, so its lower neighbors are known Air in the existing regions. All 78 faces remain exposed, but missingNeighborFaces and coordinateBoundaryFaces are both zero for the default fixture. The earlier Y=0 fixture had 25 provisional bottom faces; that remains historical context, not the current count.

The renderer consumes these descriptors through voxel_mesh; the following totals describe the original 27-block CPU fixture. Each exposed unit face becomes four vertices and six indices; the 78-face fixture therefore produces 312 vertices, 468 indices and 156 triangles. Material grouping across the four nonempty chunk meshes produces 12 indexed world draws. The crosshair and optional outline add one or two line draws. Face count, triangle count and total draw-call count remain separate quantities.

## TEXTURED CHUNK MESHES

ChunkMeshData is built from each chunk surface independently of OpenGL. MeshVertex stores local position, UV, face normal, material and a compatibility stone flag on the CPU. The GPU receives four-byte packed vertices. UVs use bits 0–1, stone uses bit 2, normals use bits 3–5 and material uses bits 6–7. Position bytes store corners shifted by +0.5. The shader reconstructs these values and samples one of four texture-array layers. The active materials are grass side, grass top, dirt and stone. Three contiguous CPU index ranges remain for reference, with dirt and stone sharing a range. The renderer submits one indexed terrain draw per visible chunk. [Texture atlas and tile continuity](Texture-Atlas) documents assets, sampling and measurements.

Indices use the 16-bit MeshIndex type. A 16-cell line has at most 17 interfaces, giving at most 3 × 256 × 17 faces or 52,224 vertices per chunk. Counts and offsets remain wide.

Each quad uses four complete vertices and the local index pattern 0,1,2,2,3,0, shifted by its first vertex. faceCorners preserves the original cube UV orientation and outward counterclockwise winding. UVs span 0..1 for each unit face, so the selected 16, 32 or 64px tile covers one block face. Neighboring quads are not merged.

The CPU positions are chunk-local. A per-chunk model translation places them in the existing scene frame, preserving its centering. For ChunkSize = 16, global x = -1 has local x = 15 in chunk -1 and is translated by -16 before the fixture framing adjustment. Local mesh positions do not by themselves solve floating-point precision for a distant camera; floating-origin support remains future work.

initializeRenderer receives World&, marks present chunks and synchronizes their initial geometry, skipping empty results. It creates one VAO, VBO and EBO for each nonempty chunk mesh. The VBO contains PackedVertex records with a four-byte stride. The EBO retains indices grouped by material. The EBO is attached while the correct VAO is active.

IndexRange stores firstIndex and indexCount in index units. The renderer sums the three contiguous ranges and issues glDrawElements from offset zero with GL_UNSIGNED_SHORT. View/projection and the texture array are bound per frame, with model, VAO and one draw per visible chunk.

GpuChunkMesh holds passive records of resource handles. RendererState alone owns and releases those resources, and its copying remains disabled. A record is registered in the staging list before GL allocation so partial failures can be cleaned. Preparation checks byte/count conversions, object creation, OpenGL errors and allocation failure. shutdownRenderer releases all mesh buffers/VAOs, textures and the shader program while the context is still current, clears the records and resets handles. Reinitialization requires a fresh or already-shut-down state.

drawFrame still does not receive World and performs no block queries, extraction or buffer uploads. main synchronizes notified mutations before drawing, and drawFrame reuses the resulting cached buffers. Direct writes bypassing the World mutation interface do not trigger reconstruction.

### Historical material-pass fixture, before atlas batching

| Measure | Previous full-cube submissions | Current chunk meshes |
| --- | ---: | ---: |
| Represented blocks in the fixture | 27 | 27 |
| Indexed world draw calls per frame | 79 | 12 |
| Submitted indices per frame | 972 | 468 |
| Submitted triangles per frame | 324 | 156 |
| Shared cube / nonempty chunk meshes | One shared cube | Four chunk meshes |
| World-mesh buffer content | 624 bytes | 8,112 bytes |

Each of the four nonempty fixture chunks contains three material groups, giving 12 indexed world calls before selection visuals. Totals by material are 144 side indices, 150 top indices and 174 dirt indices. For the original CPU fixture, the startup diagnostic is:

```text
Chunk meshes: 4; vertices: 312; indices: 468; faces: 78; provisional faces: 0; represented blocks: 27
```

opaqueBlocks counts all processed opaque cells. representedBlocks counts distinct cells with at least one face in the submitted mesh; the frame's blocks counter now sums this second quantity. Fully covered cells are absent from that counter. It remains a submission count rather than pixel visibility: frustum rejection skips whole boxes, while retained meshes can still be occluded or partially clipped.

For the original CPU fixture, 20-byte MeshVertex records and four-byte indices contain 312 × 20 + 468 × 4 = 8,112 bytes. The previous 624-byte cube was reused for every block, so fewer submissions do not imply smaller geometry buffers in this scene. These figures exclude textures, driver allocations, metadata and temporary CPU storage; they are not total RAM/VRAM measurements. The historical byte counts above predate packed vertices and atlas batching. Optional directional lighting and atlas-backed texture arrays are now implemented. Occlusion culling, greedy merging and live asynchronous meshing remain future work. Back-face culling is enabled for the full opaque cube pass.

## SELECTIVE MESH RECONSTRUCTION

WorldChanges stores a std::set<ChunkKey>, where each key is a global chunk address. setBlock marks a changed owner and any face neighbor touched by local coordinate 0 or ChunkSize-1. A local corner marks four chunks, not a diagonal cube of eight. Changing opaque material still invalidates geometry/material data. Identical writes succeed without notification; missing writes, absent removals, duplicate region creation and capacity rejection add no work.

ensureRegion/removeRegion mark the region volume and its six exterior face slabs. The default 2-cubed region produces 32 unique keys before overlap with other notifications. Some keys address absent regions or empty chunks and therefore produce no GPU upload. Missing-to-known-Air transitions can preserve the visible shape while changing provisional-face metadata.

Marking happens before storage mutation. Set allocation failure may leave conservative extra pending work, but a completed mutation must not silently bypass notification. clearWorld marks current regions before clearing; the arena and benchmark fixture initializers use it on reset and failure. The terrain factory instead constructs a new owned World through tracked allocation/writes. Callers must mutate a World through its functions: direct edits of public maps/cells or regions.clear() bypass this teaching interface.

markChunk uses wider arithmetic and queues only complete chunks within the existing Surface block-coordinate domain. The change set is graphics-independent and has one consumer at this stage. Multiple edits before synchronization share one key and rebuild from final data; editing and undoing before the flush may still cause a rebuild.

synchronizeMeshes returns immediately for an empty set. Otherwise it reserves staging/final record capacity, builds CPU results for pending keys and uploads only nonempty replacements. Missing/empty results remove old geometry without creating empty buffers. Existing active GL objects remain intact while the batch is prepared.

On preparation failure, temporary objects are released, active meshes remain, and pending keys are retained. The World edit itself is not rolled back. main reports the failure, leaves the loop, cleans resources while the context is valid and returns 1. On success, the renderer retires affected old records, transfers staged ownership and clears the set. Unaffected mesh handles are reused.

| MeshUpdateStats field | Scope |
| --- | --- |
| queuedChunks | Pending keys considered, including absent chunks. |
| rebuiltChunks | Occupied chunks processed on the CPU, including fully hidden results. Air-only chunks cost one key and no mesh slot. |
| uploadedMeshes | Nonempty replacement meshes confirmed by this synchronization. |
| removedMeshes | Retired old GPU records, including replaced versions; not the net decrease in mesh count. |

The non-queued fields report committed work and remain zero after a failed preparation. These values are separate from frame draw counters and cadence statistics. In the demo, they are logged only when queuedChunks is nonzero.

Immediate edits use a single synchronous batch. Player-driven shifts spread preparation over multiple frames. Both paths briefly retain old and new GPU objects. The active mesh vector is scanned for affected keys when committing a batch.

## CAMERA-RAY BLOCK SELECTION

castBlockRay queries World without changing block data, creating regions or rebuilding meshes. It traverses the centered unit-cell grid in ray order using incremental boundary distances. The runtime origin comes from the sampled global double-precision visual eye shared with the camera and gameplay editor; the finite nonzero direction is normalized, so distance and reach use world units. Grass and Dirt are the supported full-cube targets.

BlockSelectionReach is 6.0. The endpoint is inclusive, and distance is to the entry surface. Cells are centered at integer coordinates: ordinary ownership uses floor(coordinate+0.5), with the forward-side initial cell chosen at an exact moving-axis boundary. A zero direction component does not advance on that axis. Exactly equal computed crossing distances advance together; cells touched only at an edge/point are skipped, and a tied entry normal uses X, then Y, then Z priority. Near ties are not merged with an arbitrary epsilon.

RaycastResult reports status, global block, type, entry normal, distance, visitedCells and startedInBlock. Hit/NoHit, RegionMissing, CoordinateOutOfRange, InvalidRay and TraversalLimit are distinct. Selection stops at the first unknown region; missing is not treated as known Air. The default budget is 128 queried cells, with a hard parameter limit of 4096. Invalid input is rejected, direction normalization is scaled to avoid numerical overflow, and coordinate additions are checked before narrowing to int.

A solid initial cell returns Hit at distance 0, normal (0,0,0) and startedInBlock=true, including boundary cases covered by the ownership convention. The CPU result is retained, but drawSelectionLines suppresses the outline for this state. The runtime body now prevents ordinary entry into solids. The visual rule remains defensive behavior for initial-solid CPU hits, which are still valid query results. A zero normal does not define a valid placement face; BlockEditing rejects initial-solid hits.

SceneSpace shares inverse translations between World positions and the centered fixture frame. The data origin moved to (-2,8,-2) to provide known Air below the platform without adding regions or changing its rendered placement. A point below the known region boundary, around render Y=-8.5, can still produce RegionMissing; a target beyond six units can still produce NoHit. This finite fixture is not streaming or an infinite empty world.

The query runs after notified edits and mesh synchronization, before drawing. The title appends the current result at its existing report cadence. F9 prints it on a press transition, alongside framebuffer dimensions, physical/visual feet, the movement result, alpha and view mode. Merely looking at blocks does not enqueue changes. BlockEditing separately casts a fresh ray when an edit is requested. The visual query runs after that mutation and synchronization, so it highlights the state that will actually be drawn.

### Crosshair, outline and depth

A separate flat-color program and static VAO/VBO contain 24 position vertices for twelve unit-cube edges, followed by four vertices for two crosshair segments. glDrawArrays uses GL_LINES; its first/count values are vertex units, not EBO byte offsets. The 28 positions occupy 336 bytes of vertex-buffer content, excluding driver allocations and other resource storage.

The outline uses the exact unit cube translated to the selected global block through SceneSpace. Filled world triangles use polygon-offset depth, which is disabled before the line pass. This preserves shared borders without enlarging edges into the floor or adjacent cubes. The outline retains a depth test without depth writes; genuinely occluded edges remain hidden. The crosshair is white, drawn in clip space without depth testing and scaled using actual framebuffer pixels. Depth write/test/LESS state is restored afterward; all new resources are covered by partial-initialization and shutdown cleanup.

| Intact player-arena visual state | Total calls | Triangle indices / triangles | Line vertices |
| --- | ---: | ---: | ---: |
| Crosshair only: no hit, unknown data or initial solid cell. | 13 | 13620 / 4540 | 4 |
| Exterior Hit with outline and crosshair. | 14 | 13620 / 4540 | 28 |

draws includes both indexed triangle calls and line calls. tris counts only triangle indices divided by three. line verts counts only vertices submitted as lines. Therefore 13 draws does not universally imply NoHit: the inside-block rule can retain Hit while drawing only the crosshair. Demo edits can change the world submission counts; add one crosshair draw and an outline draw only when its exterior-hit condition is satisfied.

Player movement and visual sampling do not change cached world geometry. CameraState holds a float render-space eye converted from PlayerView's global double eye. Picking and gameplay editing use the same double origin without a float round trip; yaw/pitch use current mouse input. A floating origin for very distant rendering remains unimplemented.

## Arena fixture and outward faces

The arena fixture, used by the development demo and arena benchmark, uses the same chunk-mesh path and textures as the smaller CPU fixture. Before edits it contains 1,055 represented blocks, 2,270 quads, 9,080 vertices and 13,620 indices: 4,540 triangles in 12 indexed material draws. All four meshes have zero provisional faces. The corresponding startup line is:

```text
Chunk meshes: 4; vertices: 9080; indices: 13620; faces: 2270; provisional faces: 0; represented blocks: 1055
```

With 20-byte vertices and four-byte indices, vertex/index content totals 236,080 bytes, excluding textures, metadata, driver allocations and transient CPU storage. The original 27-block fixture's 8,112-byte geometry remains a separate test/reference workload, not the current arena size.

initializeRenderer enables GL_CULL_FACE, selects GL_BACK and specifies GL_CCW. Existing triangles wind counterclockwise when viewed from outside. The former inside view displayed the backs of these same surfaces, not a second interior mesh. CPU face extraction already omits opaque neighbor contacts; back-face culling separately avoids rasterizing rear-facing triangles. Vertex processing and submitted index/draw counters are not automatically reduced. Crosshair/outline GL_LINES remain unaffected. A future two-sided material needs an explicit rendering policy.

The rendered camera now uses a safe interpolation of the last adjacent confirmed physics poses, with current-pose fallback when history is absent, mismatched or obstructed. The fraction is accumulator/tick and the nominal presentation timeline is delayed by one 120 Hz tick (about 8.33 ms), in addition to other system latency. Mouse orientation is not interpolated. F10 disables the positional blend while retaining current-view validation and tick-history capture.
## One visual origin per frame

main constructs one PlayerView after physics and keeps it for camera conversion, refreshed selection and drawing. Gameplay editing derives a matching fresh view/ray before writing. There are no intervening World mutations in the current single-threaded ordering. After a successful edit and mesh synchronization, the final selection queries updated blocks from the frozen visual eye; the camera is not resampled midway through that frame.

Because a linear blend can cut a corner between the physical controller's XYZ segments, the body-box envelope and the rounded visual body are checked before display. An unsafe history path falls back to the known-free current pose. This conservative check may cause a small snap near some corners instead of allowing the camera into geometry. New placement also protects the visual volume, preventing a cube from enclosing the delayed camera even when it misses the current physical body.

Interpolation adds no world meshes or draw calls. The intact arena remains 1,055 represented blocks and 4,540 triangles; selection can still add an outline line draw. Changes in frame cadence, visual smoothness and GPU throughput are separate observations.

## Tight chunk-mesh bounds (checkpoint 3.26)

Each CPU mesh accumulates finite inclusive local min/max coordinates from the actual emitted vertices. Bounds3 distinguishes absent geometry from a valid point at the origin. Flat meshes are valid, including a chunk with only its top surface exposed; physical collision AABBs still require positive volume. Rebuilding a mesh recomputes its bounds and successful staged GPU uploads copy them into the matching cache entry. Drawing does not rescan every vertex for bounds.

F9 reports chunk keys and local/render-space boxes. In the intact arena, local Y starts at 7.5 and ends at 11.5, except chunk (0,0,-1), whose local maximum is 9.5. SceneSpace's Y translation subtracts 8: corresponding render limits are -0.5..3.5 or -0.5..1.5. Limits from different spaces must not be compared without this translation. The current chunk transform has translation only.

The cached bounds now drive conservative chunk-frustum decisions. In the arena workload, overview and away share render-space eye (32,36,40), pointing toward and away from the origin. With culling disabled both submit all four meshes; with culling enabled overview still submits four and away submits none. All four remain resident. The crosshair remains an independent one-draw/four-vertex line pass. OpenGL clipping and back-face culling remain separate; occlusion culling is unimplemented.

## Conservative frustum classification (checkpoint 3.27)

ClipMatrix stores projection * view by columns; the six normalized inward planes use row 3 plus/minus rows 0, 1 and 2. This matches the current OpenGL RH -w..w clip-depth convention. Tight local mesh boxes are translated into render space before testing. Chunk rotation/scaling and a floating origin remain outside this contract.

For each plane, the endpoint favored by each normal component gives the greatest possible plane value over the AABB. A value outside beyond the margin proves the whole box lies on that plane's external side. Otherwise the mesh is retained. Boxes crossing a plane, large enclosing boxes, contact and flat surfaces must not be rejected by center-only or any-corner-inside tests. Passing this conservative six-plane test does not guarantee actual pixels or exact volume intersection.

Invalid matrices/planes/bounds/margins or uncertain arithmetic retain geometry. All planes are validated before rejection. Padding combines the 0.0001 render-unit base margin with a float-scale guard. This practical tolerance protects current boundaries without promising arbitrary far-world precision. The frustumCullingEnabled setting defaults true; --no-frustum disables these tests for a comparison using the same executable.

Each nonempty cache record increments meshesConsidered; proven external records increment meshesCulled and skip before model setup and material draws; other records increment meshesSubmitted. Therefore considered=submitted+culled. Blocks, triangles and draw counts are incremented only for submitted geometry, while crosshair/outline lines retain their own draws. Rejected meshes remain allocated and edits still synchronize before drawing, so turning back requires no camera-triggered reconstruction.

## Islands workloads and cached geometry

Each synthetic island produces 54 faces, 216 vertices, 324 indices and 108 triangles in three nonempty material ranges. The 27 occupied cells yield 26 represented cells; tight local bounds are 6.5..9.5 on each axis. There are no provisional or coordinate-domain boundary faces. The existing renderer/frustum/material code is reused without a new mesh format or texture allocation policy.

| Workload | Occupied World cells | Nonempty meshes | Represented cells | Vertices / indices | Triangles | Draws with all meshes and crosshair |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| arena | 1055 | 4 | 1055 | 9080 / 13620 | 4540 | 13 |
| islands8 | 216 | 8 | 208 | 1728 / 2592 | 864 | 25 |
| islands64 | 1728 | 64 | 1664 | 13824 / 20736 | 6912 | 193 |

Both islands fixtures share the same outer extent, render-space eye (112,104,112), target (32,24,32), vertical FOV 45, near 0.1 and far 250. Overview includes all boxes; away reverses the direction and, with frustum enabled, submits zero world meshes plus the one-draw/four-vertex crosshair. Disabled away submits all world geometry despite the unchanged background/crosshair image. All 8 or 64 meshes remain resident.

Arena preserves its previous eye/target and far 100; a capture without an explicit workload therefore remains compatible with prior commands. Main selects the World and benchmark projection before renderer initialization. Cache/projection mismatches are rejected before measurement instead of being exported under an incorrect scene identity.

## Optional render timing

Benchmark timing brackets drawFrame without changing its geometry, shader, culling or texture behavior. The GPU interval includes clear/world/lines but excludes the enclosing swap call. Query lifetime and asynchronous retrieval belong to GpuTimer/RenderBenchmark, with CPU storage in GpuTiming. This feature does not report GPU utilization, introduce an overlay or change gameplay rendering. See Performance Diagnostics for scope and missing-result rules.

## Host draw-call measurement

Optional host timing surrounds the existing drawFrame call and changes no submitted geometry, material, texture or culling rule. Its elapsed scope includes possible driver waits, and GPU/host intervals overlap when both are requested. The three-round synthetic comparison is documented separately from terrain-generation cost. Representative generated scenes, rather than the current small fixtures alone, will guide future batching or occlusion work.

## Generated terrain meshes (checkpoint 3.32)

The checkpoint 3.32 reference used the finite TerrainScene World. It remains a CPU regression fixture. No new shader, texture format, draw path or culling algorithm is introduced. World edits retain their owner/face-neighbor notifications and staged GPU synchronization.

| Initial default terrain | Total |
| --- | --- |
| Stored occupied cells | 15,826 |
| Blocks represented by at least one face | 3,743 |
| Nonempty meshes / allocated chunks | 8 / 64 |
| Cached quads / triangles | 4,480 / 8,960 |
| Vertices / indices | 17,920 / 26,880 |
| Provisional bottom faces | 1,024 |

The lower neighbor at Y=-1 is missing, so bottom faces follow the existing provisional policy. Lateral padding is known Air. With 20-byte vertices and four-byte indices, cached vertex/index content totals 465,920 bytes, excluding textures, metadata, driver allocations and temporary CPU storage. This is a content-size calculation, not measured process RAM or VRAM.

These are whole-cache initial totals. Per-frame blocks, draws and triangles depend on frustum decisions, camera and edits; they are not the occupied-cell count. The existing arena/island fixtures keep their previous geometry and benchmark contract. Generated-terrain performance still requires its own explicit workload/scope.

## Streaming mesh synchronization (checkpoint 3.35)

The default starting area has 32 nonempty meshes, 11,686 represented blocks, 13,708 faces, 54,832 vertices and 82,248 indices. Of these faces, 8,164 border missing data. These totals describe cached geometry before frustum rejection.

On a shift, synchronization removes obsolete meshes, builds incoming geometry and refreshes shared borders in the same batch. Returning to edited terrain restores the stored blocks before mesh construction. Checkpoint 3.36 separates preparation from publication.

## Incremental GPU updates (checkpoint 3.36)

`prepareMeshes` reserves capacity before creating replacements and advances a cursor through the candidate's mesh keys. Only committed handles participate in drawing. When preparation completes, `commitMeshes` releases obsolete objects and transfers the replacement handles without allocating. `MeshBatch::clear` deletes uncommitted buffers on cancellation. The live renderer retains its previous meshes if preparation fails.

## Host upload timing (checkpoint 3.39)

`mesh_build_s` surrounds CPU extraction and mesh construction, including vector allocation. `upload_s` surrounds `uploadMesh`, including object creation, glBufferData, vertex attribute setup and its GL error checks. Upload byte counts include vertex and index payloads only.

These are steady-clock host durations. Driver submission may block, and the GPU may continue working after a call returns. They do not measure GPU execution time. Existing GPU elapsed-query captures remain a separate scope.

## Statistics overlay

F3 enables a lazily allocated, opaque RGBA8 bitmap on a read framebuffer. The panel uses a small original bitmap alphabet. Its top row is stored first. A flipped nearest-neighbor blit places the panel above the lower-right margin of the default single-sample framebuffer without writing depth. Windows too small to protect the crosshair omit the pass. CPU tests cover placement, empty and oversize values. The integration test reads the panel back and compares its RGB pixels and surrounding scene against independent buffers.

## Occluded sky and torch lighting

[Hotbar and torches](Hotbar-and-Torches) describes the bounded sky/RGB field, direct roof map, torch passes and quality limits. The field preserves the four-byte terrain vertex format. This local emission/skylight stage is not a completed diffuse-bounce GI solution.
