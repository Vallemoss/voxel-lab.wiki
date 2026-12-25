# World generation reference study

Reviewed on 2026-12-25. This is an architectural study, not a claim that Voxel Lab already reproduces either engine.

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

A noise contour is only a drainage candidate, not a hydrological river network. Watersheds, connected downstream routing, erosion simulation, aquifer pressure and dynamic fluid flow need explicit models and tests before being described as implemented. A node editor and multithreading remain later tools; modular pure samplers and bounded job inputs are prerequisites.

The public [Hytale Density Java API](https://docs.hytale.com/api/com/hypixel/hytale/builtin/hytalegenerator/density/Density) was also inspected. It exposes an abstract density evaluator with context and configurable density inputs. This verifies a composition interface, not the implementation of its noise or cache classes.
