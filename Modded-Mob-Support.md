Mob Settings doesn't rely on a fixed list of supported mobs. Every entity, item, dimension, biome, tag and attribute is looked up from the game's registries, so content from other mods works out of the box.

```
extraDrops = [
    "examplemod:custom_mob|minecraft:diamond"
]

addSpawns = [
    "examplemod:custom_mob|minecraft:forest|15|1|2",
    "examplemod:custom_mob|examplemod:custom_dimension|minecraft:plains|5"
]
```

Replace `examplemod:custom_mob` with the registry ID of a mob from another mod, or use `examplemod:*` to target every mob that mod adds. In the in-game screen, modded mobs, items, dimensions and biomes appear in the search lists automatically.
