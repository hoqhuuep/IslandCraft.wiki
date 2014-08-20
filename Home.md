# IslandCraft

Changes the biome distribution of the world to create an ocean with islands.

![Savanna](http://dev.bukkit.org/thumbman/images/71/269/200x112/2014-03-22_10.57.54.png.-m1.png) _
![Plains](http://dev.bukkit.org/thumbman/images/71/267/200x112/2014-03-22_11.27.12.png.-m1.png) _
![Mesa](http://dev.bukkit.org/thumbman/images/71/265/200x112/2014-03-22_11.15.40.png.-m1.png)

![Extreme Hills](http://dev.bukkit.org/thumbman/images/71/260/200x112/2014-03-22_11.33.43.png.-m1.png) _
![Desert](http://dev.bukkit.org/thumbman/images/71/259/200x112/2014-03-22_11.18.50.png.-m1.png) _
![Cold Taiga](http://dev.bukkit.org/thumbman/images/71/258/200x112/2014-03-22_11.30.18.png.-m1.png)

## Releases

* [1.0.0-beta](https://github.com/hoqhuuep/IslandCraft/wiki/Beta-Build-1.0.0)
* [0.0.2-alpha](https://github.com/hoqhuuep/IslandCraft/wiki/Alpha-Build-0.0.2-SNAPSHOT)
* [0.0.1-alpha](https://github.com/hoqhuuep/IslandCraft/wiki/Alpha-Build-0.0.1-SNAPSHOT)

## Installation

Read the [installation page](https://github.com/hoqhuuep/IslandCraft/wiki/Installation).

## Configuration

Read the [configuration page](https://github.com/hoqhuuep/IslandCraft/wiki/Configuration).

## Commands

IslandCraft currently has no commands. However, some older releases did. See the links in the [Releases](https://github.com/hoqhuuep/IslandCraft/wiki#releases) section above.

## Plugin Developers Guide to the IslandCraft API

If you're a plugin developer, you can make your own generators. Check out the guide [here](https://github.com/hoqhuuep/IslandCraft/wiki/Plugin-Developers-Guide-to-the-IslandCraft-API).

## What happened to the other features?

While in alpha, IslandCraft included some chat and other miscellaneous features. These have all been removed as there are other plugins you can use for this purpose. Going forward, IslandCraft will have a much narrower feature set focusing on just the islands.

The RealEstate features (including Vault, WorldGuard and Dynmap integration) will be making a return in a new separate plugin. Separating these from the terrain generation provides a number of benefits. It helps me to keep them on separate release cycles, so I can release updates for the terrain generation very quickly as new versions come out. It has forced me to create an API so the plugins can cooperate, this will also allow others to make plugins which integrate with IslandCraft.