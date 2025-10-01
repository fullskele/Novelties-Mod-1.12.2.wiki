|Tag|What does it change?|Default Value|Notes|
|---|---|---|---|
|spawnrateMin|The minimum number of ticks between spawns.|20||
|spawnrateMax|The maximum number of ticks between spawns.|100|Eruptions randomize between `spawnrateMin` and `spawnrateMax`.|
|blocksSpawned|Number of blocks spawned per eruption.|1||
|velocity|The speed at which spawned blocks are launched.|1.0F||
|yOffset|Vertical offset from the block position where blocks are spawned.|0.0F|Useful if the eruption origin should be above the spawner block.|
|angle|Launch angle in degrees for spawned blocks.|90.0F|0 = straight up, 180 = full semicircle spread|
|weightedListBlocks|List of blocks (with weights) that can be spawned.||Each entry has: `blockId`, optional `meta`, and `weight`.|
|blockId|The block type that can be spawned.||Must be a valid block id|
|meta|Block metadata (damage value / variant).|||
|weight|Chance weight for spawning this block relative to others.||Higher weight = higher chance|

---
Example command for a custom Eruption Spawner:

```/setblock ~ ~ ~ eruptionspawner:eruptor_block 0 replace {spawnrateMin:30, spawnrateMax:80, blocksSpawned:20, velocity:1.0f, yOffset:1.0f, angle:45.0f, weightedListBlocks:[{blockId:"minecraft:stone",weight:3},{blockId:"minecraft:cobblestone",meta:0,weight:1},{blockId:"minecraft:sand",meta:0,weight:2}]}```