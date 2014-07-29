Cutting the fat!

**Expect _fewer_ bugs, crashes, corruption, etcetera. Backwards compatibility from future versions with this version is _NOW_ GUARANTEED. If there are no serious bugs reported in the first couple weeks you can assume this build is suitable for serious servers.**

Please provide your feedback on the BukkitDev Forum here: ...Link coming soon...

# Notable Changes

* Support for Minecraft versions from 1.4.7 to 1.7.10 with a single JAR!
* Threw out everything except terrain generation: https://github.com/hoqhuuep/IslandCraft/wiki#what-happened-to-the-other-features
* Island distribution and generator now customizable by plugin developers
* API for plugin developers to integrate with IslandCraft
* Backward compatibility now guaranteed for future versions so this will be the last time you need to reset your world (unless Mojang releases yet another incredible game changer).

# Open Issues

* It is possible (though rare) to get a structure (village, temple, witch hut, etc.) spawning in the wrong biome near spawn. This is because it is generated before I can swap out the default biome generator (WorldChunkManager) with IslandCraft's one.

# Installation Procedure

Create a folder for your server. For example "test-server"

### CraftBukkit

Download CraftBukkit. (I used this version for most of my testing: https://dl.bukkit.org/downloads/craftbukkit/view/02631_1.7.9-R0.2/ but I have also verified that it works on all Recommended and Beta builds from 1.4.7 to 1.7.10)
Place the JAR file in your server folder "test-server\craftbukkit-1.7.9-R0.2.jar".

Create a file "test-server\run.bat" and use a text editor to write the following contents:

    java -Xms1024M -Xmx1024M -jar craftbukkit-1.7.9-R0.2.jar -o true
    PAUSE

Run "test-server\run.bat" to let CraftBukkit create all it's files and folders. When it is done initializing, type "stop" into the server console to shut it down again.

### Multiverse or Multiworld

...Instructions coming soon...

### IslandCraft

Download IslandCraft. (http://dev.bukkit.org/bukkit-plugins/islandcraft/files/) Place the JAR file in your plugins folder as "test-server\plugins\IslandCraft-Core-1.0.0-beta.jar".

Delete the folder "test-server\world" and the file "test-server\plugins\IslandCraft-Core\IslandCraft-Core.db". Run "test-server\run.bat". Your test server is now running IslandCraft! :D

# Other

Finally, thanks a heap for your support and feedback! I'm glad that other people are as excited to play IslandCraft as I am :)