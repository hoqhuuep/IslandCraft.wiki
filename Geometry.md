Geometry (http://en.wikipedia.org/wiki/Geometry) (Ancient Greek: γεωμετρία; geo- "earth", -metron "measurement") is a branch of mathematics concerned with questions of shape, size, relative position of figures, and the properties of space.

## World

### Size and Shape

The world could either have an infinitely repeating set of islands, or a fixed number followed by endless ocean. If a fixed number is used, the edge of the world could be controlled by [WorldBorder](http://dev.bukkit.org/server-mods/worldborder/). A fixed world could either be square or circular. If the world is infinite, the size is still important to determine how often the islands repeat. The size of a world is either the diameter of the circle or the side-length of the square.

The size and shape of the world should be configurable:

`world-shape: {infinite, square, circle}`

`world-size: <blocks>`

### Scale

As the world will be generated with [Terrain Control](http://dev.bukkit.org/server-mods/terrain-control/) the scale of the world must be 1 pixel per 4x4 blocks.

## Island

### Shape

Islands will be generated with random shapes using a series of Random walks (http://en.wikipedia.org/wiki/Random_walk). They will be limited to a square area.

### Size

The size of an island is the side-length of the square. The margin is the number of blocks between one island and the next.

`island-size: <blocks>`

`island-margin: <blocks>`

## Sample

`world-shape: infinite`

`world-size: 12800`

`island-size: 256`

`island-margin: 64`

![Sample World](http://img600.imageshack.us/img600/6851/testyh.png)


# New Island Shapes (WIP)

A new island generator is in the works based largely on [this excellent article](http://www-cs-students.stanford.edu/~amitp/game-programming/polygon-map-generation/). The code is in dire need of cleaning up and optimisation...

![Sample World](http://img703.imageshack.us/img703/8301/testywu.png)