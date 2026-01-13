## Overview
- Improving the collision map generation
- Fixing player owned house collision data and transports
- Suggest alternative transport options
- Temporary path targets and presets
- Improving the code for adding new transports

## Improving the collision map generation
The collision map generation is currently not perfect. Certain bridges, e.g. in Auburnvale ([issue #193](https://github.com/skretzo/shortest-path/issues/193)), are incorrectly not walkable. This is because the game does some weird stuff to move tiles from a different z plane to the ground floor called link below. [runelite #2](https://github.com/Skretzo/runelite/pull/2) was an attempt to fix this, but it unfortunately introduced regressions elsewhere. [Mej map](https://mejrs.github.io/osrs?m=-1&z=3&p=0&x=1442&y=3360&layer=nomove&layer=grid&layer=objects) seems to implement the bridge correctly ([objects](https://github.com/mejrs/layers_osrs/blob/master/locations/-1/2/0_22_52.png) and [nomove](https://github.com/mejrs/layers_osrs/blob/master/nomove/-1/2/0_22_52.png)), but each tile is 4x4 and I can't find the code that generates it. The current code that generates the collision map is in the [Collision Map Dumper](https://github.com/Skretzo/shortest-path/blob/master/collision-map-update/CollisionMapDumper.java). See [Collision map](https://github.com/Skretzo/shortest-path/wiki/Collision-map) for more info about how the collision map is represented and generated.

```java
public static final int FLAG_BLOCKED = 0x1;
public static final int FLAG_LINK_BELOW = 0x2;
public static final int FLAG_REMOVE_ROOF = 0x4;
public static final int FLAG_VISIBLE_BELOW = 0x8;
public static final int FLAG_FORCE_HIGH_DETAIL = 0x10;

private int method2164(int level, int x, int z) {
    if ((masks[level][x][z] & FLAG_VISIBLE_BELOW) != 0) {
        return 0;
    }
    if (level > 0 && (masks[1][x][z] & FLAG_LINK_BELOW) != 0) {
        return level - 1;
    }
    return level;
}
```

## Fixing player owned house collision data and transports
Currently the pathfinder is using the [template chunks](https://mejrs.github.io/osrs?m=-1&z=2&p=0&x=1965&y=5729&layer=grid) of the POH as location for where the teleports/portals/etc are and assume that they are built if the player has the necessary construction level. This should be improved to store the current POH layout of the player and which teleports/portals/etc are actually built. If possible, this information should be stored in the [shortest path config](https://github.com/Skretzo/shortest-path/blob/master/src/main/java/shortestpath/ShortestPathConfig.java) as hidden entries and not in a `.runelite/shortest-path` folder. A temporary fix could be to display a text above the player character when inside the POH with information about the next transport to use.
```java
@ConfigItem(
    keyName = "getHouseCollisionData",
    name = "",
    description = "",
    hidden = true
)
default String getHouseCollisionData() {
    return "";
}

@ConfigItem(
    keyName = "setHouseCollisionData",
    name = "",
    description = ""
)
void setHouseCollisionData(String data);

@ConfigItem(
    keyName = "getHouseTransports",
    name = "",
    description = "",
    hidden = true
)
default String getHouseTransports() {
    return "";
}

@ConfigItem(
    keyName = "setHouseTransports",
    name = "",
    description = ""
)
void setHouseTransports(String data);
```

## Suggest alternative transport options
Add an option to show a list of the 2-10 best transport options for alternative routes. This has been done in [PR #175](https://github.com/Skretzo/shortest-path/pull/175), but potential solutions that don't require re-computing the path 2-10 times should be explored if possible.

## Temporary path targets and presets
Add an option to set multiple targets, e.g. A to B to C. When you arrive at B the plugin computes B to C. It is beyond the scope of this plugin to solve or approximate the [travelling salesperson problem](https://en.wikipedia.org/wiki/Travelling_salesman_problem), so the total path and order should not be optimized. A separate plugin panel could be added to make path presets, e.g. for farm runs, with triggers for the next path segment based on either location (within radius of farming patch) or actions (harvesting a certain farming patch). This might be more suitable for a separate hub plugin that will use [cross plugin communication](https://github.com/Skretzo/shortest-path/wiki/Cross-plugin-communication).

## Improving the code for adding new transports
Currently, adding new types of transports like hot air balloons and quetzals can be a bit tricky, as the plugin needs changes in several places. The structure of the code should be improved to make this easier. Organization of the plugin could maybe take inspiration from the [quest helper](https://github.com/Zoinkwiz/quest-helper).