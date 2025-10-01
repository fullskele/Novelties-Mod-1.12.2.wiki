|Tag|What does it change?|Default Value|Notes|
|---|---|---|---|
|spawnrateMin|The minimum number of ticks between spawns.|20|Lower values = more frequent eruptions.|
|spawnrateMax|The maximum number of ticks between spawns.|100|The game will randomize between `spawnrateMin` and `spawnrateMax`.|
|blocksSpawned|Number of blocks spawned per eruption.|10|More blocks = bigger eruptions, but may cause lag.|
|velocity|The speed at which spawned blocks are launched.|0.5|Higher values make blocks fly further.|
|yOffset|Vertical offset from the block position where blocks are spawned.|0.0|Useful if the eruption origin should be above the spawner block.|
|angle|Launch angle in degrees for spawned blocks.|30.0|Controls trajectory; 90 = straight up.|
|weightedListBlocks|List of blocks (with weights) that can be spawned.|stone:1|Each entry has: `blockId`, optional `meta`, and `weight`.|
|blockId|The block type that can be spawned.|"minecraft:stone"|Must be a valid block ID.|
|meta|Block metadata (damage value / variant).|0|Optional; ignored if block has no metadata.|
|weight|Chance weight for spawning this block relative to others.|1|Higher weight = higher chance.|