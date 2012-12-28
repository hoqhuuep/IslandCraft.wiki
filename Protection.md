Protection will be handled by [WorldGuard](http://dev.bukkit.org/server-mods/worldguard/).

## Where
When an island is:
* Purchased
* Set as reserved
* Set as public
* Set as abandoned

A visible region for that island will be created. Also protected regions will be created for that island and all adjacent islands.

## Protected Regions
* Protected regions do not have enter/leave messages and are not visible on Dynmap.
* No players will have permissions outside of protected regions
* No players will have permissions on reserved, available or abandoned islands
* All players will have permissions on public islands
* Owners and members will have permissions on private islands
* Protected regions of adjacent islands will overlap
* A player must have permissions in all overlapping protected regions to have permissions there

### Protection Against Player Damage
* Players must not be able to place blocks
* Players must not be able to break blocks

### Protection Against Player Interaction
* Players must not be able to use beds
* Players must not be able to use chests/furnaces/jukeboxes
* Players must not be able to use levers/buttons/repeaters/noteblocks(tuning)
* Players _will_ be able to use workbenches/enderchests/noteblocks(playing)
* Players must not be able to lure or kill animals
* Pretty much nothing except move and kill players

### Protection Against Non-Player Damage
* Ghasts will not do block damage unless targeting a member/owner of the region
* Creepers will not do block damage unless targeting a member/owner of the region
* Endermen _will_ do block damage if they spawned in that region
* Enderdragons will do not do block damage
* TNT will not do block damage unless it was placed in that region
* Fire will not spread between regions
* Pistons will not be able to push blocks between regions

## Visible Regions
Visible regions are smaller regions containing the area of an island which does not overlap any regions from adjacent islands.
* When a player enters a visible region they will receive a message: "Welcome to <island>"
* When a player leaves a visible region they will receive a message: "Now leaving <island>"
* Visible regions will be displayed on [Dynmap](http://dev.bukkit.org/server-mods/dynmap/)

## Sub-Regions
Owners of islands will be able to create sub-regions to relax some of the rules for some players. This can be useful when creating bridges/tunnels between adjacent islands. Will probably use the default WorldGuard player interface for this.