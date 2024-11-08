The shortest path plugin can be used in other plugins through the [Plugin Message event](https://github.com/runelite/runelite/blob/master/runelite-client/src/main/java/net/runelite/client/events/PluginMessage.java).

### Plugin specific namespace and named keys:
- `shortestpath` is the namespace that can be used to specify the Shortest Path plugin.
  - `path` is the name that can be used to display a path.
    - `start` is the [Map](https://docs.oracle.com/javase/8/docs/api/?java/util/Map.html) key that specifies the path WorldPoint start location (defaults to current location of the player if omitted).
    - `target` is the [Map](https://docs.oracle.com/javase/8/docs/api/?java/util/Map.html) key that specifies the path WorldPoint end location.
  - `clear` is the name that can be used to remove the currently displayed path. This will also clear any config overrides.
  - `config` is the optional [Map](https://docs.oracle.com/javase/8/docs/api/?java/util/Map.html) key that specifies the config override [Map](https://docs.oracle.com/javase/8/docs/api/?java/util/Map.html) key and value pairs (defaults to using the plugin configured config options).  
The following are all valid config override keys:
    - boolean `drawCollisionMap`, `drawMap`, `drawMinimap`, `drawTiles`, `drawTransports`, `showTransportInfo`
    - [Color](https://docs.oracle.com/javase/8/docs/api/index.html?java/awt/Color.html) `colourCollisionMap`, `colourPath`, `colourPathCalculating`, `colourText`, `colourTransports`
    - int `tileCounterStep`
    - [TileCounter](https://github.com/Skretzo/shortest-path/blob/master/src/main/java/shortestpath/TileCounter.java) `showTileCounter`
    - [TileStyle](https://github.com/Skretzo/shortest-path/blob/master/src/main/java/shortestpath/TileStyle.java) `pathStyle`

### Example of how to request displaying a path:
```java
Map<String, Object> data = new HashMap<>();
data.put("start", new WorldPoint(3164, 3483, 0));
data.put("target", new WorldPoint(2834, 3271, 0));
eventBus.post(new PluginMessage("shortestpath", "path", data));
```

### Example of how to request displaying a path and override three config options:
```java
Map<String, Object> data = new HashMap<>();
data.put("start", new WorldPoint(3164, 3483, 0));
data.put("target", new WorldPoint(2834, 3271, 0));
Map<String, Object> configOverride = new HashMap<>();
configOverride.put("colourPath", new Color(255, 255, 0));
configOverride.put("showTileCounter", "Disabled");
configOverride.put("useTeleportationItems", "Inventory (perm)");
data.put("config", configOverride);
eventBus.post(new PluginMessage("shortestpath", "path", data));
```

### Example of how to request removing a path:
```java
eventBus.post(new PluginMessage("shortestpath", "clear"));
```