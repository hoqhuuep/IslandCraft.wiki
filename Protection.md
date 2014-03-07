Protection is handled by [WorldGuard](http://dev.bukkit.org/server-mods/worldguard/).

## Where
When an island is:
* Purchased
* Set as reserved
* Set as public
* Set as abandoned

A visible region is created for that island. Also protected regions are created for that island and all adjacent islands.

## IslandCraft-WorldGuard
* Protected regions do not have enter/leave messages and are not visible on [Dynmap](http://dev.bukkit.org/server-mods/dynmap/).
* No players have permissions outside of protected regions
* No players have permissions on reserved, available or abandoned islands
* All players have permissions on public islands
* Owners and members have permissions on private islands
* Protected regions of adjacent islands overlap
* A player must have permissions in all overlapping protected regions to have permissions there

### Protection Against Player Damage
* Players cannot place blocks
* Players cannot break blocks

### Protection Against Player Interaction
* Players cannot use beds
* Players cannot use chests/furnaces/jukeboxes
* Players cannot use levers/buttons/repeaters/noteblocks(tuning)
* Players _can_ use workbenches/enderchests/noteblocks(playing)
* Players cannot lure or kill animals
* In summary, players cannot do anything except move and kill players

### Protection Against Non-Player Damage
* Ghasts cannot break blocks, unless targeting a member/owner of the region
* Creepers cannot break blocks, unless targeting a member/owner of the region
* Endermen _can_ break and place blocks if they spawned in that region
* Enderdragons cannot do block damage, not that they should be in the overworld...
* TNT cannot break blocks, unless it is placed in that region
* Fire cannot spread between regions
* Pistons cannot push or pull blocks between regions

## IslandCraft-Dynmap
Visible regions are smaller regions containing the area of an island which does not overlap any regions from adjacent islands.
* When a player enters a visible region they receive a message: `[INFO] Welcome to <island>`
* When a player leaves a visible region they receive a message: `[INFO] Now leaving <island>`
* Visible regions are displayed on [Dynmap](http://dev.bukkit.org/server-mods/dynmap/)

## Sub-Regions
Owners of islands are able to create sub-regions to relax some of the rules for chosen players. This is useful when creating bridges/tunnels between adjacent islands. This uses the default [WorldGuard](http://dev.bukkit.org/server-mods/worldguard/) player interface.