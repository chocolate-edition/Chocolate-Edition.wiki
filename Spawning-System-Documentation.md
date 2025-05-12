# How the spawning system works

the 1.9 update introduced a full overhaul of the spawning system, so we can be in full control of all mob spawns across the entire pack. here is a general overview of how this system works:

the spawning system is comprised of 2 key mods: [Spawn Balance Utility](https://www.curseforge.com/minecraft/mc-mods/spawn-balance-utility) and [InControl](https://www.mcjty.eu/docs/mods/control-mods/control-mods-18)
InControl is primarily used to restrict spawns based on certain parameters such as time of day, y level, total amount already in the world, etc this is done through the file at `config/incontrol/spawn.json`. this file is only used for applying rules and restrictions around spawns through a combination of *deny* and *allow* rulesets.
Spawn Balance Utility is used to define Biome spawns and their spawn weights. by editting the csv file at `config/spawnbalanceutility/BiomeMobWeight.csv` we can specify the biomes in which mobs will attempt to spawn. the columns are as follows:

```Line#, Biome Category, Biome, Classification, Mod:Monster, Spawnweight, MinGroup#, MaxGroup#```

in chocolate edition, we only use BiomeMobWeight for monsters and water mobs.

for animals and mobs that SBU doesnt work on, we have another file as part of the InControl suite: 
`config/incontrol/spawner.json`.
this file runs spawner functions in game. it is more configurable but also causes more lag, and the spawns are not blocked by spawn blocking tools like warding pearl and staff of suppression so we limit the use to only whats necessary (animals, so that they spawn more frequently then they would with SBU, and other mobs that dont work with SBU for whatever reason, like some cataclysm mobs that are intended to only spawn in structures).