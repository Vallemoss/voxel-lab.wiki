# World generation reference study

Reviewed on 2026-12-25; comparison and engineering review added on 2026-12-26. This is an architectural study, not a claim that Voxel Lab already reproduces either engine.

## Minecraft

The [official Java 1.18 notes](https://feedback.minecraft.net/hc/en-us/articles/4415128577293-Minecraft-Java-Edition-1-18) describe terrain shape varying independently from biomes, noise caves and aquifers. Those are distinct concerns: a biome label alone should not prescribe every mountain or cave.

The MIT-licensed [Cubiomes biome implementation](https://github.com/Cubitect/cubiomes/blob/master/biomenoise.c) was inspected around sampleBiomeNoise, climateToBiome and the spline evaluation routines. Its 1.18-style sampler combines temperature, humidity, continentalness, erosion, depth and ridge/weirdness parameters. A parameter-space search selects a biome; continuous spline-controlled fields contribute terrain context. Bulk sampling and reuse of nearby search results are explicit performance considerations. Cubiomes is an independent implementation, not Mojang's complete engine. No source, lookup table or numeric terrain preset was copied into this project. [Repository and license](https://github.com/Cubitect/cubiomes).

## Hytale

The [official V2 explanation](https://hytale.com/news/2026/1/the-future-of-world-generation) separates configurable biome terrain, contextual material providers and prop placement. Its design examples connect observable features to gameplay context, such as plants associated with nearby caves.

The current official [World Structure reference](https://docs.hytale.com/hytale-generator/world-structure/) defines density-based biome assignment, transition distances and shared framework inputs. The [Density reference](https://docs.hytale.com/hytale-generator/density/) documents 2D/3D noise, octaves, remapping, blending, domain warping and caching. The [Pattern](https://docs.hytale.com/hytale-generator/pattern/) and [Prop Distribution](https://docs.hytale.com/hytale-generator/prop-distribution/) references describe environmental tests and placement composition. These are public asset/API contracts. The complete proprietary engine implementation was not obtained or audited.

## Voxel Lab decisions

| Stage | Responsibility | Validation |
| --- | --- | --- |
| Landform fields | Continentalness, erosion influence, ridges, drainage candidates | Signed-coordinate continuity, seed variation, bounded values |
| Climate and biome weights | Temperature, moisture and ecological influence | Stable boundaries and independent forced fixtures |
| Volumetric density | Solid/air shape, caves and eventual overhangs | Point/column/chunk equivalence and seam queries |
| Materials | Soil depth, rock exposure, coast substrate and fluid classification | Coverage ratios, smooth masks, no subterranean grass |
| Features | Contextual vegetation and later geographic structures | Ground support, clearance, deterministic ownership |
| Simulation and rendering | Editable nearby world, exact visual columns and distant approximations | Material/depth probes, rebuild correctness and controlled timings |

New fixed-point gradient fields introduce a deterministic foundation without changing saved generator profiles. New profiles 11-13 use a continuous elevation/slope/patch mask rather than the earlier broad cliff threshold. Dense ground cover uses shared placement rules regardless of flat or volumetric rendering mode. Liquids use a separate transparent/animated path. Gradient 3D noise remains a validated density building block; the current caves retain the established interpolated density sampler.

A noise contour is only a drainage candidate, not a hydrological river network. Watersheds, connected downstream routing, erosion simulation, aquifer pressure and dynamic fluid flow need explicit models and tests before being described as implemented. A node editor remains future work. Horizon construction already uses a persistent CPU worker with bounded jobs and revision-safe publication; local lighting acquisition and updates remain synchronous. Extending worker use requires explicit immutable inputs, cancellation and publication contracts.

The public [Hytale Density Java API](https://docs.hytale.com/api/com/hypixel/hytale/builtin/hytalegenerator/density/Density) was also inspected. It exposes an abstract density evaluator with context and configurable density inputs. This verifies a composition interface, not the implementation of its noise or cache classes.

## Comparison and engineering review, 2026-12-26

### Evidence and limits

The supplied still images compare Voxel Lab with user-reported Minecraft Java 26.3 at 16 and 32 chunks. The user reports default FOV and GUI scale, no shader packs, Sodium and Entity Culling. Those active settings and mod versions were not independently verified from a running Minecraft session. Camera pitch and scene content differ, so this is visual review rather than a pixel-matched engine benchmark. No shader packs does not mean absence of the engine's internal GPU shaders; the recording's actual graphics backend is unknown.

The original Voxel Lab bar occupied approximately 1328/1917 (69%) of its screenshot width; the Minecraft bar approximately 730/1916 (38%). These are manual image estimates, not a universal Minecraft layout rule. They support the requested 40% Voxel Lab target now implemented in 3.144. The Minecraft 32-chunk still exposes more distant coastline/sea than the 16-chunk still. Voxel Lab's stills show repeated terraces, broad stone bands, relatively homogeneous small ground cover and strong horizon fog. These observations motivate controlled fixtures; they do not establish frame time, streaming behavior or transition quality.

The two requested recordings, `2026-12-26 06-53-53.mp4` and `2026-12-26 07-01-52.mp4`, were unavailable at the supplied local paths and in the checked local inventory. They have not been analyzed. Motion, stutter, loading transitions and gameplay comparisons remain pending accessible recordings or a new controlled capture.

### Public implementation evidence

[Mojang's announcement about removing Java obfuscation](https://www.minecraft.net/en-us/article/removing-obfuscation-in-java-edition) makes class/member names more inspectable; it does not grant an open-source license or replace the EULA. A complete Minecraft 26.3 implementation audit was not performed. A local official 26.3 client JAR was identified and is discussed separately below. The [26.3 release notes](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-3) describe current graphics work; historical OpenGL-only assumptions are not a valid description of every 26.3 configuration.

### Local Java 26.3 artifact inspection

Read-only inspection identified a 41,483,720-byte local client JAR with SHA256 `4508d006323f24fa02876310c192d739af56516eb259000ac50f0909a68c9a2d`. Its embedded metadata reports stable 26.3, build time 2026-09-15T11:20:48Z, Java 25, world version 5023 and protocol 777. Thirty named classes were inspected (classfile 69.0; no missing targets). The inspection read class metadata, descriptors, generic signatures and member/call references at bytecode instruction boundaries. It did not decompile implementation bodies, run the game, profile it or verify the recording's backend. No game binary, assets or implementation bodies are included here.

| Inspected 26.3 area | Observed architecture | Scope limit |
| --- | --- | --- |
| Section scheduling and terrain upload | `SectionRenderDispatcher` uses `SectionTaskDynamicQueue`, a compiler/buffer pool and executor, atomic cancellation/completion, staging buffers, per-layer terrain buffers and `uploadTerrainBuffersToGpu`. Both `compileAsync` and `compileSync` paths exist. | This is not the old dual-priority/upload-Runnable layout; exact queue weights, starvation bounds and runtime cost were not established. |
| World generation and sampling | `ChunkStatus` has `TERRAIN` rather than separate `NOISE`/`SURFACE`/`CARVERS` fields. Terrain-task call references include density fill, surface and carver work. `NoiseRouter` has eight channels; `NoiseChunk` uses volume sampling, density buffer pools and cached samplers. Climate selection exposes six bound channels and batched sampling. | These interfaces and call references support staged responsibilities and reuse, without reconstructing formulas or asserting every branch executes. |
| Visibility and atmosphere | Render options expose distance; camera state carries frustum/fog information. `FogData` separates environmental ranges from render-distance ranges. Visibility traversal and terrain compile/upload are separate structures. | User settings, active backend and exact fog formulas remain unverified. |

The direct default-instance mods directory contained no top-level JAR files; another launcher/instance may hold them. Installed Sodium/Entity Culling versions therefore remain user-reported. The public Sodium revision below is a separate inspected source, not an identified dependency of this client capture. [Inspection scope and artifact hashes](data/minecraft-26-3-inspection.json) record the bounded evidence without private paths or implementation bodies.

### Historical interfaces and other public references

Historical [Java 1.21.1 SectionRenderDispatcher mappings](https://mappings.dev/1.21.1/net/minecraft/client/renderer/chunk/SectionRenderDispatcher.html) expose compile/upload queues, priority work and executor-related signatures. [NoiseBasedChunkGenerator mappings](https://mappings.dev/1.21.1/net/minecraft/world/level/levelgen/NoiseBasedChunkGenerator.html) expose biome, noise, surface and carver stages. These are mapped interfaces, not inspected method bodies or proof of Java 26.3 behavior. The historical [1.21.1 Overworld data](https://github.com/misode/mcmeta/blob/1.21.1-data/data/minecraft/worldgen/noise_settings/overworld.json) records density routing, continentalness, erosion, caves and surface rules; this is data, not the complete engine source.

Actual public Sodium source was inspected at commit `aa9d23a023b9d501198eae4eca17d676ad8d8e94`: [ChunkBuilder](https://github.com/CaffeineMC/sodium/blob/aa9d23a023b9d501198eae4eca17d676ad8d8e94/common/src/main/java/net/caffeinemc/mods/sodium/client/render/chunk/compile/executor/ChunkBuilder.java) manages workers, build contexts and estimated-duration scheduling; [ChunkJobQueue](https://github.com/CaffeineMC/sodium/blob/aa9d23a023b9d501198eae4eca17d676ad8d8e94/common/src/main/java/net/caffeinemc/mods/sodium/client/render/chunk/compile/executor/ChunkJobQueue.java) supports important work and cancellation; [RenderSectionManager](https://github.com/CaffeineMC/sodium/blob/aa9d23a023b9d501198eae4eca17d676ad8d8e94/common/src/main/java/net/caffeinemc/mods/sodium/client/render/chunk/RenderSectionManager.java) separates result handling, upload estimates and visibility work. This establishes useful scheduling patterns in that source revision. It does not identify the user's installed Sodium version or prove performance on this workload. No Java implementation or numeric preset was copied.

The official [Bedrock world-generation architecture](https://learn.microsoft.com/en-us/minecraft/creator/documents/world-generation) is additional edition-specific context, not a description of Java 26.3. [Red Blob Games' terrain composition](https://www.redblobgames.com/maps/terrain-from-noise/) illustrates combining continuous fields. [USGS watershed guidance](https://www.usgs.gov/water-science-school/science/watersheds-and-drainage-basins) describes connected drainage areas and outlets, which is a stronger river requirement than independent noise contours.

### What Voxel Lab already has

`LandscapeFields` already combines continentalness, erosion influence, ridge and climate inputs. Its `riverDistance` is derived from the distance to a noise contour; it does not route water downstream, connect watersheds or model erosion. Existing saved generator profiles must remain reproducible when richer landforms are introduced.

`HorizonWorker` already runs one persistent CPU worker, with at most two submitted/result jobs, immutable terrain snapshots and revision-aware publication. Far meshes use 1/2/4-block sampling at a visual radius of 12-32 chunks. The nearby editable footprint is 64x64 blocks. This radius is not equivalent to the same radius of fully detailed, editable Minecraft voxels, entity simulation or fluid simulation. Existing exact vertical visual columns and cave proxies have separate ownership contracts.

`LocalLighting::highest/update` still acquires roofs and rebuilds on the main thread. The 209x209 roof footprint covers plant visibility, but [3.143 isolated measurements](Hotbar-and-Torches#3143---measured-acceptance-and-remaining-synchronous-cost) report full-rebuild medians around 355ms resident and 415ms unallocated. These are controlled CPU updates, not gameplay frame averages. The immediate engineering priority is to attribute actual frame tails and bound this work without publishing incomplete light coverage. Worker count alone cannot fix synchronous acquisition, uploads or stale results.

### Direction and acceptance gates

The intended look remains geological terrain for a medieval fantasy world: distinct provinces, connected ridges and valleys, foothills, meaningful rock/soil exposure, coherent drainage and sparse contextual vegetation. Fantasy habitats should build on terrain, moisture and geology, rather than conceal repeated terraces with arbitrary props. This does not require a tectonic simulator or a physically complete erosion solver.

Performance and quality advance together through independently verifiable stages. Preserve ready geometry while replacements build; distinguish requested, prepared and presented radius; test exact/coarse seams and cave depth before adjusting fog; measure landform distributions before layering materials and habitats. Fog can blend a valid horizon but must not hide missing coverage. New generator behavior needs a new version and deterministic boundary/save fixtures. Connected rivers and standing water must be distinguished from future dynamic flow.

[Roadmap checkpoints 3.145-3.154](Roadmap#proposed-next-ten-checkpoints) specify the provisional sequence and acceptance criteria. They are planned work, not features delivered by 3.144. No multiplier, comparative FPS claim or universal quality equivalence is inferred from the screenshots or public architectures.
