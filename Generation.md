Essentially need to implement

    public abstract Biome getBiome(final int x, final int z);

[Terrain Control](http://dev.bukkit.org/server-mods/terrain-control/) will do the rest (assuming that [this](https://github.com/Wickth/TerrainControl/issues/115) is implemented).

## Calculating the Seed

`seed`: Calculated from `worldSeed`, `id` and `generation`

    public long calculateIslandSeed(final long worldSeed, final long id, final int generation) {
        final Random seed = new Random(worldSeed);
        seed.setSeed(seed.nextLong() + id);
        seed.setSeed(seed.nextLong() + generation);
        return seed.nextLong();
    }

`id`: Calculated from location

    public long calculateIslandId(final int x, final int z) {
        return x | (long) z << Integer.SIZE;
    }

`generation`: The number of times the island has been regenerated. Begins at 0 for all islands. Needs to be stored.

## Caching and Saving

Each generated island will be saved as a png image. The filename will be simply the seed in hexadecimal plus the extension.

    public File getIslandFile(final long seed) {
        final String pathname = String.format("%016x", seed) + ".png";
        return new File(pathname);
    }

Helper methods for reading and writing images.

    public BufferedImage readImage(final File file) {
        try {
            return ImageIO.read(file);
        } catch (IOException excpetion) {
            getLoggger().log(Level.SEVERE, "Failed to read image: " + file, excpetion);
            return null;
        }
    }

    public void writeImage(final BufferedImage image, final File file) {
        try {
            ImageIO.write(image, "png", file);
        } catch (IOException excpetion) {
            getLoggger().log(Level.SEVERE, "Failed to write image: " + file, excpetion);
        }
    }

While the server is running, islands will be cached in a map for fast access.

    private Map<Long, BufferedImage> cache;

    public BufferedImage getIslandImage(final long seed) {
        BufferedImage image = cache.get(seed);
        if (image == null) {
            File file = getIslandFile(seed);
            if (file.exists()) {
                image = readImage(file);
            } else {
                image = generateIslandImage(seed);
                writeImage(image, file);
            }
            cache.put(seed, image);
        }
        return image;
    }

## Generating the Image

`islandImage`: Generated from seed

    public abstract BufferedImage generateIslandImage(final long seed);
