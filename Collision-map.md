The collision map determines whether an in-game tile is walkable or blocked.

## Information about the collision map

The collision map is a simplified representation of the in-game collision map.
* Each tile is represented by a 1 bit flag as either `0` (blocked tile) or `1` (walkable tile).
* Each direction is represented by two 1 bit flags, one for west/east movement and one for north/south movement.
  * Diagonals are determined based on a combination of west/east and north/south movement, but information about [one-way movement is lost (e.g. corner pillars)](https://oldschool.runescape.wiki/w/File:Pathing_blocking_pillar.gif).
* Each plane (z-levels 0, 1, 2, 3) is represented by 4 tiles, one for each possible plane.
* Each mapsquare (64 x 64 tiles) is a separate collision map file `i_j`, where i and j are mapsquare coordinate indices.

The resulting collision map files are byte arrays that each consist of `width * height * planes * directions = 64 * 64 * 4 * 2 = 32768` bits for collision data and a prefix of 16 bytes for mapsquare `minX`, `minY`, `maxX` and `maxY` coordinates. Each byte array is compressed using gzip.

This is what the collision map data looks like for Lumbridge at ground level in north/south and west/east direction:
![illustration_collision_map_data_lumbridge](https://user-images.githubusercontent.com/53493631/211123643-fbb557f4-af72-4f16-9b04-fc10b42cabfe.png)

## Creating a collision map

Source: https://github.com/Skretzo/runelite/blob/shortest-path-collision-map-dumper/cache/src/main/java/net/runelite/cache/CollisionMapDumper.java

1. Download a cache and XTEA keys from a specific point in time (e.g. latest) from https://archive.openrs2.org/caches.

2. Replace all instances of the words `mapsquare` with `region` and `key` with `keys` in the `keys.json` file.

3. Run the [CollisionMapDumper](https://github.com/Skretzo/runelite/blob/f5a286d71c8a7e083accc2035078cc1b738a86b9/cache/src/main/java/net/runelite/cache/CollisionMapDumper.java#L88) with program arguments `--cachedir "input-path" --xteapath "keys.json" --outputdir "output-path"` (PS: Java 16 does not seem to work).
   * The dumper treats doors as walkable tiles and not walls, because otherwise it would be impossible to find a path into most buildings. However, the dumper also includes a hand-made list of objects that should be [included](https://github.com/Skretzo/runelite/blob/f5a286d71c8a7e083accc2035078cc1b738a86b9/cache/src/main/java/net/runelite/cache/CollisionMapDumper.java#L512-L513)/[excluded](https://github.com/Skretzo/runelite/blob/f5a286d71c8a7e083accc2035078cc1b738a86b9/cache/src/main/java/net/runelite/cache/CollisionMapDumper.java#L497) from the output collision map. These objects are typically doors that have associated item or skill requirements, and should instead be treated as [transports](Transports).

4. Remove empty collision maps, which are typically inaccessible mapsquares out in the ocean or the void that are filled with only nomove tiles. This will remove about 600 mapsquares or so of the current total of roughly 2100 mapsquares.

5. Zip all the `i_j` mapsquare files to create the final output [`collision-map.zip`](https://github.com/Skretzo/shortest-path/blob/master/src/main/resources/collision-map.zip).
