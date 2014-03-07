Well, that took longer than expected... Sorry!

**Expect bugs, crashes, corruption, etcetera. Backwards compatibility from future versions with this version is NOT GUARANTEED. In fact, I am quite sure it will not be backwards compatible, so the worlds you create with this version are only TEMPORARY. Use this version only for testing and providing feedback. You have been warned.**

Please provide your feedback on the BukkitDev Forum here: http://dev.bukkit.org/bukkit-plugins/islandcraft/forum/54530-alpha-build-0-0-2-snapshot/

# Notable Changes

* Completely refactored into 10 separate plugins. This allows you to easily mix and match the features you want. Don't want a feature? Don't use that plugin!
* Updated with (almost) all the new 1.7 biomes! (Only missing biomes are River and Frozen River, these might come in a future version.)
* Dependency on Terrain Control removed. This wasn't really necessary, I was barely using it and worked out how to replace the biome generation myself.
* Spawn point fixed to (x:0, y:top, z:0), spawn island reserved so that no one can mine/build there or purchase it.
* Resource islands which cannot be claimed but everyone can mine. This will include the 6 islands adjacent to spawn and a configurable percentage of all other islands.
* A tax system where players need to make ongoing payments to keep ownership of their islands.
* WorldGuard regions working nicely.
* Permissions for IslandCraft features.
* Almost certainly introduced lots of bugs :P

# Open Issues

* It is possible (though rare) to get a structure (village, temple, witch hut, etc.) spawning in the wrong biome near spawn. This is because it is generated before I can swap out the default biome generator (WorldChunkManager) with IslandCraft's one.
* There is currently no way to regenerate islands.
* A command to warp the player to a random island was suggested. This is not in the current version.
* Backwards compatibility. I need to put a lot of effort in to make a robust system for this.

# Installation Procedure

Create a folder for your server. For example "test-server"

## CraftBukkit

Download CraftBukkit. (I used this version for my testing: https://dl.bukkit.org/downloads/craftbukkit/view/02535_1.7.2-R0.3/)
Place the JAR file in your server folder "test-server\craftbukkit-1.7.2-R0.3.jar".

Create a file "test-server\run.bat" and use a text editor to write the following contents:

    java -Xms1024M -Xmx1024M -jar craftbukkit-1.7.2-R0.3.jar -o true
    PAUSE

Run "test-server\run.bat" to let CraftBukkit create all it's files and folders. When it is done initializing, type "stop" into the server console to shut it down again.

## WorldEdit and WorldGuard
_Optional. Only needed if you want IslandCraft-WorldGuard_

Download WorldEdit and WorldGuard. (I used these versions for my testing: http://dev.bukkit.org/bukkit-plugins/worldedit/files/51-world-edit-5-6-jar-only/ and http://dev.bukkit.org/bukkit-plugins/worldguard/files/39-world-guard-5-9-jar-only/). Place these JAR files in your plugins folder as "test-server\plugins\worldedit-5.6.jar" and "test-server\plugins\worldguard-5.9.jar".

## Dynmap
_Optional. Only needed if you want IslandCraft-Dynmap_

Download Dynmap. (I used this version for my testing: http://dev.bukkit.org/bukkit-plugins/dynmap/files/124-v1-9-2/). Place this JAR file in your plugins folder as "test-server\plugins\dynmap-1.9.2.jar".

## IslandCraft

Download IslandCraft. (_link coming soon!_) Place the JAR files in your plugins folder as "test-server\plugins\IslandCraft-*-0.0.2-SNAPSHOT.jar".

Delete the folder "test-server\world". Run "test-server\run.bat". Your test server is now running IslandCraft! :D