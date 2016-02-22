> **IMPORTANT**: After changing "ocean" or "island-distribution" you must reset your IslandCraft world. So make sure you get these right before spending much time playing on the world. To reset the IslandCraft world, you need to delete the file "server/plugins/IslandCraft/IslandCraft.db" and the folder "server/world_islandcraft". And then recreate the world using Multiverse or Multiworld.
> 
> You can safely add/remove/modify the "island-generators" without needing to reset your world. Islands which have already been generated or partially generated will continue to use whatever settings you had when they were created. Islands in newly explored chunks will adopt the new settings.

## Overview

The latest version of config.yml can be found [here](https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-Core/src/main/resources/config.yml).

<dl>
<dt>config-version</dt>
<dd>Specifies which version of the config format is being used. Do not change this value.</dd>

<dt>verbose-logging</dt>
<dd>If `false` only errors and warnings will be logged.</dd>

<dt>worlds</dt>
<dd>You can add extra sections to this if you want to enable IslandCraft on multiple worlds.</dd>

<dt>world_islandcraft</dt>
<dd>Name of the world to enable IslandCraft on. You can change this to `world` if you want IslandCraft to replace the default world.</dd>
</dl>

## Configuring the Database

Same available options as database settings in [bukkit.yml](http://wiki.bukkit.org/Bukkit.yml#database).

```yaml
database:
  driver: org.sqlite.JDBC
  url: jdbc:sqlite:{DIR}{NAME}.db
  username: bukkit
  password: walrus
  isolation: SERIALIZABLE
```

## Configuring the Ocean

<dl>
<dt>ocean</dt>
<dd>Specifies how the ocean should be generated.</dd>
</dl>

|Ocean Biome Distribution|Description|
|---|---|
| `com.github.hoqhuuep.islandcraft.core.ConstantBiomeDistribution <biome>` | Just a single biome everywhere |

* [Image of ConstantBiomeDistribution](http://dev.bukkit.org/media/images/76/349/Empty.png)

<dl>
<dt>&lt;biome&gt;</dt>
<dd>The biome to use. Doesn't actually have to be an ocean biome, you could use `DESERT` for example. If you're using an earlier version of Minecraft than 1.7 you will want to change this to `OCEAN` as `DEEP_OCEAN` does not exist.</dd>
</dl>

Available biome names can be seen [here](https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-Api/src/main/java/com/github/hoqhuuep/islandcraft/api/ICBiome.java)

If you're a plugin developer, you can [make your own ocean biome distributions](https://github.com/hoqhuuep/IslandCraft/wiki/Plugin-Developers-Guide-to-the-IslandCraft-API#implementing-a-custom-ocean-biome-distribution).

## Configuring the Island Distribution

<dl>
<dt>island-distribution</dt>
<dd>Specifies how islands are distributed in the world.</dd>
</dl>

|Island Distribution|Description|
|---|---|
| `com.github.hoqhuuep.islandcraft.core.HexagonalIslandDistribution <island-size> <ocean-size>` | Islands arranged in a pattern such that each has 6 neighbors |
| `com.github.hoqhuuep.islandcraft.core.SquareIslandDistribution <island-size> <ocean-size>` | Islands arranged in square rows and columns |
| `com.github.hoqhuuep.islandcraft.core.EmptyIslandDistribution` | No islands at all, you could use this to create a world with only one biome specified by `ocean` above |

* [Image of HexagonalIslandDistribution](http://dev.bukkit.org/media/images/76/347/Hexagonal.png)
* [Image of SquareIslandDistribution](http://dev.bukkit.org/media/images/76/348/Square.png)
* [Image of EmptyIslandDistribution](http://dev.bukkit.org/media/images/76/349/Empty.png)

<dl>
<dt>&lt;island-size&gt;</dt>
<dd>The width and length of each island's region in blocks. **Must be a positive multiple of 32**. Note that each island contains some ocean within its region so the actual islands will be slightly smaller, this is just an upper bound.</dd>

<dt>&lt;ocean-size&gt;</dt>
<dd>The width of the section of ocean between islands. **Must be a positive multiple of 32**. Note that each island contains some ocean within its region so the actual ocean will be slightly larger, this is just a lower bound.</dd>
</dl>

If you're a plugin developer, you can [make your own island distributions](https://github.com/hoqhuuep/IslandCraft/wiki/Plugin-Developers-Guide-to-the-IslandCraft-API#implementing-a-custom-island-distribution).

## Configuring the Island Generators

<dl>
<dt>island-generators</dt>
<dd>List of generators to use for generating the new islands. When a new island is created one of the generators in this section is randomly chosen based on the island's location and the world's random seed.</dd>
</dl>

|Island Generator|Description|
|---|---|
| `com.github.hoqhuuep.islandcraft.core.EmptyIslandGenerator` | Just ocean where an island should be |
| `com.github.hoqhuuep.islandcraft.core.ConstantIslandGenerator <biome>` | Big rectangle of single biome |
| `com.github.hoqhuuep.islandcraft.core.IslandGeneratorAlpha <normal> <mountains> <hills> <hills-mountains> <forest> <forest-mountains> <outer-coast> <inner-coast> <river>` | As seen in screenshots, rivers not yet implemented |

* [Image of EmptyIslandGenerator](http://dev.bukkit.org/media/images/76/349/Empty.png)
* [Image of ConstantIslandGenerator](http://dev.bukkit.org/media/images/76/350/Constant.png)
* [Image of IslandGeneratorAlpha](http://dev.bukkit.org/media/images/76/347/Hexagonal.png)

For now the parameters specify which biomes should be used to generate the island. Available biome names can be seen [here](https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-Api/src/main/java/com/github/hoqhuuep/islandcraft/api/ICBiome.java). If you don't know what to put for any value just use `~`, this will tell the generator to use a default value, for example if you use `~` for `hills` it will just use the `normal` value instead. The default [config.yml](https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-Core/src/main/resources/config.yml) specifies only islands with related biomes, but you can mix them up any way you like. If you are using an earlier version of Minecraft than 1.7 you may want to remove biomes which did not exist then.

If you're a plugin developer, you can [make your own island generators](https://github.com/hoqhuuep/IslandCraft/wiki/Plugin-Developers-Guide-to-the-IslandCraft-API#implementing-a-custom-island-generator).