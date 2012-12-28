## Purchasing an Iisland
The player must be standing on a purchasable island to purchase it:

    /purchase

Attempting to purchase the ocean will display a helpful message:

    [WARNING] You cannot purchase the ocean

Attempting to purchase a non-purchasable island will also display a helpful message:

    [WARNING] You cannot purchase an island you already own
    [WARNING] You cannot purchase an island owned by another player
    [WARNING] You cannot purchase a reserved island
    [WARNING] You cannot purchase a public island

The player must be holding sufficient funds in their hand to pay for the island.
The cost of an island increases with the number islands the player owns.
* If the player owns no other islands it will cost 1 diamond
* If the player owns 1 other island it will cost 2 diamonds
* If the player owns 2 other islands it will cost 3 diamonds
* If the player owns 'N' other islands it will cost 'N + 1' diamonds

If the player is not holding sufficient funds in their hand they will receive a helpful message:

    [WARNING] You need <N> diamonds in your hand to purchase this island

## Abandoning an Island
The player must be standing on an island they are the owner of to abandon it.

    /abandon

Gives up ownership of the island you are standing on. It will be regenerated in 7 days. Within this time it may be purchased by any player in its current state.

Attempting to abandon the ocean or an island that the player does not own will display a helpful message:

    [WARNING] You cannot abandon the ocean
    [WARNING] You cannot abandon an island you do not own

## Transferring an Island
Transferring an island can be achieved by the owner first abandoning the island, then the receiver purchasing it.

## Naming an Island

    /rename <name>

## Paying Taxes
To pay tax for an island, stand on it and use the following command:

    /tax

* Taxes must be paid to maintain ownership of an island.
* To pay tax for an island the player must stand on that island.
* A player must visit each of their islands in order to pay all their taxes
* Paying tax secures ownership of an island for 1 week.
* Taxes may be paid up to 4 weeks in advance.

The cost of the taxes increases with the number of islands a player owns.
* If a player owns 1 island, they must pay 1 diamond per island per week
* If a player owns 2 islands, they must pay 2 diamonds per island per week
* If a player owns 'N' islands, they must pay 'N' diamonds per island per week

This prevents players from gaining more than a few islands.

    [WARNING] You cannot pay taxes for the ocean
    [WARNING] You need <N> diamonds in your hand to pay the tax for this island
    [WARNING] You cannot pay taxes for an island you do not own

## Examining an Island
To get information about an island, stand on it and use the following command:

    /examine

Result for private islands:

    [INFO] Private Island:
    [INFO]   Location: {x:<x>, z:<z>}
    [INFO]   Biome: <biome>
    [INFO]   Owner: <player>
    [INFO]   Members: [<player>, <player>, ...]
    [INFO]   Taxes Paid: <n> days

Result for public islands:

    [INFO] Public Island:
    [INFO]   Location: {x:<x>, z:<z>}
    [INFO]   Biome: <biome>
    [INFO]   Regeneration: <n> days

Result for reserved islands:

    [INFO] Reserved Island:
    [INFO]   Location: {x:<x>, z:<z>}
    [INFO]   Biome: <biome>

Result for available islands:

    [INFO] Available Island:
    [INFO]   Location: {x:<x>, z:<z>}
    [INFO]   Biome: <biome>
    [INFO]   Regeneration: <n> days

Result for abandoned islands:

    [INFO] Abandoned Island:
    [INFO]   Location: {x:<x>, z:<z>}
    [INFO]   Biome: <biome>
    [INFO]   Previous Owner: <player>
    [INFO]   Regeneration: <n> days

## Adding Members to an Island

    /addmember <player>
    /removemember <player>