If you would like to help out by providing a translation of IslandCraft, the process is relatively simple. All I need is updated versions of these config files:

* https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-Clock/src/main/resources/config.yml
* https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-Compass/src/main/resources/config.yml
* https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-Dynmap/src/main/resources/config.yml
* https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-LocalChat/src/main/resources/config.yml
* https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-PartyChat/src/main/resources/config.yml
* https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-PrivateMessage/src/main/resources/config.yml
* https://github.com/hoqhuuep/IslandCraft/blob/master/IslandCraft-RealEstate/src/main/resources/config.yml

These files are in YAML format, [[this|http://yaml-online-parser.appspot.com/]] is a useful tool for checking that you haven't made any syntax errors. Most of these config.yml files have a "message" section. This allows you to customize every message sent to a player. The messages include [[color codes|http://minecraft.gamepedia.com/Formatting_codes#Color_codes]]. Please keep the same conventions for these. The messages are used as Java [[format strings|http://docs.oracle.com/javase/6/docs/api/java/util/Formatter.html#syntax]] (if this doesn't mean anything to you, just know that "%s" and "%02d" are replaced by parameters such as a player names).

For the IslandCraft-Dynmap config, all you need to update is the "description" sections. These are in HTML format.

Send me a PM with the updated files http://dev.bukkit.org/home/ any translation is greatly appreciated! (Oh, and let me know what language it is!)