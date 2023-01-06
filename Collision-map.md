The collision map determines whether an in-game tile is walkable or blocked.

## Creating a collision map

Source: https://github.com/Skretzo/runelite/blob/shortest-path-collision-map-dumper/cache/src/main/java/net/runelite/cache/CollisionMapDumper.java

1. Download a cache and XTEA keys from a specific point in time (e.g. latest) from https://archive.openrs2.org/caches.

2. Replace all instances of the words `mapsquares` with `regions` and `key` with `keys` in the `keys.json` file.

3. Run the [CollisionMapDumper](https://github.com/Skretzo/runelite/blob/f5a286d71c8a7e083accc2035078cc1b738a86b9/cache/src/main/java/net/runelite/cache/CollisionMapDumper.java#L88) with program arguments `--cachedir "input-path" --xteapath "keys.json" --outputdir "output-path"`.
   * The dumper treats doors as walkable tiles and not walls, because otherwise it would be impossible to find a path into most buildings. However, the dumper also includes a hand-made list of objects that should be [included](https://github.com/Skretzo/runelite/blob/f5a286d71c8a7e083accc2035078cc1b738a86b9/cache/src/main/java/net/runelite/cache/CollisionMapDumper.java#L512-L513)/[excluded](https://github.com/Skretzo/runelite/blob/f5a286d71c8a7e083accc2035078cc1b738a86b9/cache/src/main/java/net/runelite/cache/CollisionMapDumper.java#L497) from the output collision map. These objects are typically doors that have associated item or skill requirements, and should instead be treated as [transports](Transports).

4. Remove empty collision maps, which are typically inaccessible mapsquares out in the ocean or the void that are filled with only nomove tiles. This will remove about 600 mapsquares or so of the current total of roughly 2100 mapsquares.

5. Zip all the `X_Y` mapsquare files to create the final output [`collision-map.zip`](https://github.com/Skretzo/shortest-path/blob/master/src/main/resources/collision-map.zip).

## Info about the collision map
