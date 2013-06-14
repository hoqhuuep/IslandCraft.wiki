Essentially need to implement

    Biome getBiome(int x, int z);

[Terrain Control](http://dev.bukkit.org/server-mods/terrain-control/) does the rest (thanks to [this](https://github.com/Wickth/TerrainControl/issues/115)).

## Parameters

    island-size: <blocks>
    island-margin: <blocks>

## Algorithm

The island generator is largely based on [this excellent article](http://www-cs-students.stanford.edu/~amitp/game-programming/polygon-map-generation/).

## Sample

![Sample World](http://img703.imageshack.us/img703/8301/testywu.png)

## Code
https://github.com/hoqhuuep/IslandCraft/tree/master/src/com/github/hoqhuuep/craftislands/generator