# Geography, biomes and fantasy habitats

## Design contract

Geographical features, biomes and habitats are separate layers. Landform describes shape and geology. Biome describes broad climatic/ecological conditions. Habitat describes the local resources and cover used by a species. Temperature, moisture, elevation, slope, substrate, drainage and seasonal conditions govern suitable combinations. A fantasy modifier then adds original magic, appearance and behavior. This catalog is planned content, not a claim of implemented terrain features or entities.

The supplied illustrated reference is a vocabulary guide. The label "straight" should be "strait". A canal is artificial. An oasis is a groundwater-supported habitat. Forest, tundra and desert are ecological/land-cover categories rather than the same kind of landform as an island or canyon.

| Geographic family | Candidate features | Generation controls | Habitat and fantasy direction |
|---|---|---|---|
| Mountains | Ranges, peaks, ridges, saddles, passes, foothills, escarpments | Uplift, ridge noise, elevation, slope and exposed rock | Mountain goats and cliff-nesting birds, with mineral horns or wind-associated plumage |
| Highlands | Plateaus, mesas, buttes, uplands, rolling hills | Broad elevation fields, erosion masks and resistant layers | Grazers and burrowing animals with region-specific hide and horns |
| Lowlands | Plains, prairies, valleys, basins, depressions | Low relief, drainage convergence, soil depth | Herds, predators and pollinators with restrained magical traits |
| River systems | Headwaters, streams, tributaries, rivers, meanders, rapids, waterfalls | Connected drainage, downhill flow and discharge | Fish, otters and amphibians with current-adapted fantasy forms |
| River margins | Floodplains, alluvial terraces, deltas, estuaries | Flood reach, sediment deposition and salinity | Wading birds and filter feeders with seasonal or luminous traits |
| Inland water | Lakes, ponds, oxbow lakes, springs, oases | Basin closure, water table and outlets | Freshwater fish, frogs and reed-dwelling creatures |
| Wetlands | Marshes, swamps, bogs, fens, mangroves | Saturation, substrate, acidity, salinity and vegetation | Amphibians, insects and reptiles, with fungal or mist-associated traits |
| Open coasts | Beaches, dunes, capes, headlands, cliffs, coves, bays, gulfs | Shore exposure, sediment, wave energy and rock | Shorebirds, crabs and seals with salt/crystal-associated accents |
| Coastal connections | Peninsulas, isthmuses, straits, lagoons, barrier islands | Continental masks, channels and protected water | Migratory and brackish-water species, with tidal adaptations |
| Islands | Islands, archipelagos, volcanic islands, atolls | Continentalness, isolated uplift and reef prerequisites | Endemic animals with coherent isolation and food-web rules |
| Marine terrain | Continental shelves, slopes, deep basins, seamounts, trenches | Bathymetry, depth, temperature and pressure | Marine life with depth-adapted silhouettes and bioluminescence |
| Glacial terrain | Glaciers, icebergs, fjords, cirques, moraines, U-shaped valleys | Cold climate, accumulation, glacial erosion and sea contact | Cold-adapted mammals and birds with frost-related features |
| Arid terrain | Deserts, dunes, ergs, rocky deserts, dry washes, salt pans | Low rainfall, wind, sand supply and evaporation | Burrowers, reptiles and nocturnal mammals with heat adaptations |
| Eroded rock | Canyons, gorges, badlands, hoodoos, arches, natural bridges | Incision, lithology and differential erosion | Cliff dwellers and scavengers with stone-colored traits |
| Karst and underground | Caves, caverns, sinkholes, underground rivers, stalactites | Soluble rock, drainage and 3D density | Bats, blind fish and invertebrates with light/sound adaptations |
| Volcanic terrain | Volcanoes, calderas, craters, lava fields, basalt columns | Volcanism, age and cooling patterns | Heat-tolerant fantasy species, kept distinct from ordinary wildlife |
| Geothermal terrain | Geysers, hot springs, fumaroles | Heat, groundwater and pressure | Localized thermophile-inspired fantasy habitats |
| Ecological cover | Forest, rainforest, jungle, taiga, savanna, steppe, tundra | Climate, soil, water, altitude and disturbance | Species pools follow food, shelter and nesting requirements |
| Fantasy overlays | Crystal growth, ancient ruins, floating rock, enchanted groves | Explicit regional rarity and lore rules | Original variants retain ecological roles and readable anatomy |

## Future entity integration

Species definitions need habitat tags, temperature/moisture/elevation ranges, water and substrate requirements, shelter, diet, prey/predator relationships, group size, active time and spawn rarity. Spawn validation must check actual terrain and available space. Fantasy appearance does not remove those constraints. Biome boundaries should support ecotones and migration corridors instead of hard species walls.

Water simulation, geographical drainage, these landforms, animals, NPCs and magical overlays are planned separately. The current climate classifier remains a prototype. A planned sequence is macro relief and drainage, biome/ecotone rules, vegetation and resources, then habitat-aware entities and NPCs.

Sources used for the geographic/ecological distinction include [USGS hydrologic interactions](https://pubs.usgs.gov/circ/circ1139/htdocs/natural_processes_of_ground.htm), [NPS ecosystems](https://www.nps.gov/subjects/swscience/ecosystems.htm) and [NPS habitat factors](https://www.nps.gov/care/learn/nature/naturalfeaturesandecosystems.htm). Their descriptions are references for the environmental model. Fantasy creature concepts in this table are original project proposals.

## First biome pair

Plains and Highlands are the first pair. Plains provide readable low-relief travel, dry swales and future grassland/river-margin features. Highlands provide ridges, rocky outcrops, steep-slope exposure and future springs, waterfalls and cliff habitats. Seeded fields blend their influence continuously; these fields are introduced before connecting a new generator version. Proposed fauna remain habitat-driven grazers, burrowers and pollinators in Plains, with cliff-adapted herbivores, birds and cave fauna in Highlands. Fantasy variants preserve those ecological roles. Entities are still planned.

## Surface-feature inspection

The implemented first pair exposes generated grassland, hillside, dry-swale, rock-outcrop, rocky-slope and cave-entrance tags. These describe the existing profile 8–10 geometry; they do not add entities or water and do not change saved terrain rules. F9 prints the generated biome, feature, height, slope and moisture at the player column. The headless command terrain_probe wilds 1337 -64 32 exports a single CSV record for reproducible surveys. Player-edited collision remains a separate stored-world query.

Future Plains features: floodplains, meanders, oxbow lakes, terraces, seasonal wetlands, grass and shrubs. Future Highlands features: cliffs, scree, springs, waterfalls, hanging valleys, rocky plateaus and sparse woodland. Hydrology precedes water-dependent habitat placement. Fantasy fauna should preserve habitat roles rather than replace the geographic basis.
