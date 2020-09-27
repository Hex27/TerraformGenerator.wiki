**heightmap.mountain-frequency ( 0.002f )**

The frequency at which mountains spawn. A higher value leads to more, but smaller, mountains. A lower value leads to larger, but rarer, mountains.
***


**heightmap.oceanic-frequency ( 0.001f )**

The frequency at which oceans spawn. A higher value leads to more, but smaller, oceans. A lower value leads to larger, but rarer, oceans.
***


**heightmap.sea-level ( 62 )**

any air at this value and below will be filled with water. This value is also used to calculate the "middlepoint" of the world's height (sea-level+13, to be precise), so all land will have a different elevation as well if you change this value. Watch out to not raise it too high or low, as Minecraft's bedrock limits are quite restrictive. Not recommended to change.
***


**heightmap.deep-sea-level ( 35 )**

Any ocean with an ocean floor at 35 or below will be considered a deep sea biome. This is important for spawning Monuments. 
***

**biome.temperature-frequency ( 0.001f )**

The frequency for biome temperature. Normally edited together with moisture frequency. A higher frequency means more, but smaller, hot biomes.
***

**biome.moisture-frequency ( 0.001f )**

The frequency for biome moisture. Normally edited together with temperature frequency. A higher frequency means more, but smaller, wet biomes.
***

**biome.dithering ( 0.1d )**

Between biome borders, there is a slight dithering effect where biomes "blend" into one another. A higher value for this increases the size of this blend zone, while a smaller value reduces the size.
***

**biome.min-mountain-height ( 85 )**

Any land generated at this height and above will be treated as a mountain. Subject to a random dither of 0 to 5. So this height plus 5 will be where it is 100% mountains, while at this height alone it would be a mix of mountain and flat biomes.
***

**biome.desert-mountains.place-yellow-concrete ( true )**

If this is true, desert mountains biome will use yellow concrete for a small percentage of shallow underground rock
***

**biome.desert-mountains.place-yellow-concrete-powder ( true )**

If this is true, desert mountains biome will use yellow concrete powder for their surface sand for texturing purposes.
***

**biome.river.clay.chance-out-of-thousand ( 20 )**

The chance for clay to spawn in rivers, out of 1000.
***

**biome.swamp.clay.chance-out-of-thousand ( 20 )**

The chance for clay to spawn in swamps, out of 1000.
***

**biome.lukewarm-ocean.coral.minheight ( 42 )**

The minimum Y for corals to spawn. Refers to the seabed's Y. Setting this to Y>sealevel effectively disables corals.
***

**biome.lukewarm-ocean.coral.maxheight ( 52 )**

The maximum Y for corals to spawn. Refers to the seabed's Y. Remember to make this higher than the above setting
***

**misc.smooth-design ( false )**

Unused config option removed in recent versions of TerraformGenerator
***

**misc.custom-small-trees-from-saplings.enabled ( false )**

If this is enabled, growing trees from vanilla saplings will grow into TerraformGenerator small trees. 
***

**misc.custom-small-trees-from-saplings.big-jungle-tree ( true )**

Requires the above to be true. If this is true, spawning a big jungle tree will spawn a TerraformGenerator large jungle tree.
***

**dev-stuff.experimental-structure-placement ( false )**

Experimental structure placement technique that may or may not be faster. You need a lighting-update plugin to use this feature, if not structures will generate without updated light values.
***

**dev-stuff.debug-mode ( false )**

Verbose printing in console. Generally, nobody should have this on but me.
***

**dev-stuff.attempt-fixing-premature-generations ( true )**

By right, this won't do anything anymore, as newer versions of TerraformGenerator fix the underlying problem. Good to keep on in case of some kind of weird edge case.
***

**caves.allow-flooded-caves ( true )**

Unused. Flooded caves are always off now as they weren't well integrated into oceans.
***

**caves.allow-flooded-ravines ( true )**

Unused. Same as above.
***

**structures.technical.megachunk.bitshifts ( 6 )**

Size of each megachunk. By default, a bitshift of 6 means that one mega chunk is 64x64 chunks. A bitshift of, for example, 2 makes megachunks 4x4.


***

**structures.stronghold.enabled ( true )**

Default Description
***

**structures.monument.enabled ( true )**

Default Description
***

**structures.monument.spawn-ratio ( 1.0 )**

Default Description
***

**structures.farmhouse.enabled ( true )**

Default Description
***

**structures.animalfarm.enabled ( true )**

Default Description
***

**structures.swamphut.enabled ( true )**

Default Description
***

**structures.swamphut.chance-out-of-10000 ( 10 )**

Default Description
***

**structures.underground-dungeon.enabled ( true )**

Default Description
***

**structures.drowned-dungeon.enabled ( true )**

Default Description
***

**structures.shipwreck.enabled ( true )**

Default Description
***

**structures.mineshaft.enabled ( true )**

Default Description
***

**structures.mineshaft.chance ( 75 )**

Default Description
***

**structures.largecave.enabled ( true )**

Default Description
***

**structures.largecave.chance ( 75 )**

Default Description
***

**animals.bee.hive-frequency ( 0.02 )**

Default Description
***

**animals.pig.min-herd-size ( 3 )**

Default Description
***

**animals.pig.max-herd-size ( 4 )**

Default Description
***

**animals.pig.chance ( 2 )**

Default Description
***

**animals.cow.min-herd-size ( 4 )**

Default Description
***

**animals.cow.max-herd-size ( 12 )**

Default Description
***

**animals.cow.chance ( 2 )**

Default Description
***

**animals.sheep.min-herd-size ( 2 )**

Default Description
***

**animals.sheep.max-herd-size ( 8 )**

Default Description
***

**animals.sheep.chance ( 2 )**

Default Description
***

**animals.chicken.min-herd-size ( 1 )**

Default Description
***

**animals.chicken.max-herd-size ( 3 )**

Default Description
***

**animals.chicken.chance ( 2 )**

Default Description
***

**animals.horse.min-herd-size ( 2 )**

Default Description
***

**animals.horse.max-herd-size ( 6 )**

Default Description
***

**animals.horse.chance ( 1 )**

Default Description
***

**animals.donkey.min-herd-size ( 2 )**

Default Description
***

**animals.donkey.max-herd-size ( 6 )**

Default Description
***

**animals.donkey.chance ( 1 )**

Default Description
***

**animals.rabbit.min-herd-size ( 2 )**

Default Description
***

**animals.rabbit.max-herd-size ( 3 )**

Default Description
***

**animals.rabbit.chance ( 1 )**

Default Description
***

**animals.polarbear.min-herd-size ( 2 )**

Default Description
***

**animals.polarbear.max-herd-size ( 3 )**

Default Description
***

**animals.polarbear.chance ( 1 )**

Default Description
***

**animals.panda.min-herd-size ( 2 )**

Default Description
***

**animals.panda.max-herd-size ( 3 )**

Default Description
***

**animals.panda.chance ( 1 )**

Default Description
***

**ore.coal.chance-per-chunk ( 70 )**

Default Description
***

**ore.coal.max-vein-size ( 30 )**

Default Description
***

**ore.coal.max-vein-count ( 50 )**

Default Description
***

**ore.coal.common-spawn-height ( 128 )**

Default Description
***

**ore.coal.max-spawn-height ( 131 )**

Default Description
***

**ore.coal.min-spawn-height ( 5 )**

Default Description
***

**ore.iron.chance-per-chunk ( 50 )**

Default Description
***

**ore.iron.max-vein-size ( 10 )**

Default Description
***

**ore.iron.max-vein-count ( 30 )**

Default Description
***

**ore.iron.common-spawn-height ( 64 )**

Default Description
***

**ore.iron.max-spawn-height ( 67 )**

Default Description
***

**ore.iron.min-spawn-height ( 5 )**

Default Description
***

**ore.gold.chance-per-chunk ( 40 )**

Default Description
***

**ore.gold.max-vein-size ( 10 )**

Default Description
***

**ore.gold.max-vein-count ( 15 )**

Default Description
***

**ore.gold.common-spawn-height ( 29 )**

Default Description
***

**ore.gold.max-spawn-height ( 33 )**

Default Description
***

**ore.gold.min-spawn-height ( 5 )**

Default Description
***

**ore.diamond.chance-per-chunk ( 40 )**

Default Description
***

**ore.diamond.max-vein-size ( 7 )**

Default Description
***

**ore.diamond.max-vein-count ( 5 )**

Default Description
***

**ore.diamond.common-spawn-height ( 12 )**

Default Description
***

**ore.diamond.max-spawn-height ( 15 )**

Default Description
***

**ore.diamond.min-spawn-height ( 5 )**

Default Description
***

**ore.lapis.chance-per-chunk ( 40 )**

Default Description
***

**ore.lapis.max-vein-size ( 7 )**

Default Description
***

**ore.lapis.max-vein-count ( 15 )**

Default Description
***

**ore.lapis.common-spawn-height ( 23 )**

Default Description
***

**ore.lapis.max-spawn-height ( 33 )**

Default Description
***

**ore.lapis.min-spawn-height ( 14 )**

Default Description
***

**ore.redstone.chance-per-chunk ( 40 )**

Default Description
***

**ore.redstone.max-vein-size ( 10 )**

Default Description
***

**ore.redstone.max-vein-count ( 15 )**

Default Description
***

**ore.redstone.common-spawn-height ( 12 )**

Default Description
***

**ore.redstone.max-spawn-height ( 15 )**

Default Description
***

**ore.redstone.min-spawn-height ( 5 )**

Default Description
***

**ore.gravel.chance-per-chunk ( 70 )**

Default Description
***

**ore.gravel.max-vein-size ( 33 )**

Default Description
***

**ore.gravel.max-vein-count ( 8 )**

Default Description
***

**ore.gravel.common-spawn-height ( 255 )**

Default Description
***

**ore.gravel.max-spawn-height ( 255 )**

Default Description
***

**ore.gravel.min-spawn-height ( 5 )**

Default Description
***

**ore.andesite.chance-per-chunk ( 70 )**

Default Description
***

**ore.andesite.max-vein-size ( 33 )**

Default Description
***

**ore.andesite.max-vein-count ( 8 )**

Default Description
***

**ore.andesite.common-spawn-height ( 80 )**

Default Description
***

**ore.andesite.max-spawn-height ( 80 )**

Default Description
***

**ore.andesite.min-spawn-height ( 5 )**

Default Description
***

**ore.diorite.chance-per-chunk ( 70 )**

Default Description
***

**ore.diorite.max-vein-size ( 33 )**

Default Description
***

**ore.diorite.max-vein-count ( 8 )**

Default Description
***

**ore.diorite.common-spawn-height ( 80 )**

Default Description
***

**ore.diorite.max-spawn-height ( 80 )**

Default Description
***

**ore.diorite.min-spawn-height ( 5 )**

Default Description
***

**ore.granite.chance-per-chunk ( 70 )**

Default Description
***

**ore.granite.max-vein-size ( 33 )**

Default Description
***

**ore.granite.max-vein-count ( 8 )**

Default Description
***

**ore.granite.common-spawn-height ( 80 )**

Default Description
***

**ore.granite.max-spawn-height ( 80 )**

Default Description
***

**ore.granite.min-spawn-height ( 5 )**

Default Description
***
