## Algorithm
OSRS appears to be using the [Breadth-first search (BFS)](https://en.wikipedia.org/wiki/Breadth-first_search) graph algorithm for calculating paths. The plugin is thus implementing BFS to attempt to accurately recreate the same paths as the in-game character would follow. Additionally, it uses a priority queue to handle transports (e.g. teleports), which makes the full algorithm BFS + [Dijkstra](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm).

However, OSRS pathfinding requires certain considerations and small modifications to traditional BFS:
* The game is using [Chebyshev distance (also known as chessboard distance)](https://en.wikipedia.org/wiki/Chebyshev_distance) for movement, meaning that the distance to directly adjacent tiles and diagonally adjacent tiles both have a length of 1. Consequently, each game tile has 8 neighbour tiles instead of 4.

<table>
<tr>
    <td>2</td>
    <td>2</td>
    <td>2</td>
    <td>2</td>
    <td>2</td>
</tr>
<tr>
    <td>2</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>2</td>
</tr>
<tr>
    <td>2</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>2</td>
</tr>
<tr>
    <td>2</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>2</td>
</tr>
<tr>
    <td>2</td>
    <td>2</td>
    <td>2</td>
    <td>2</td>
    <td>2</td>
</tr>
</table>

_Chebyshev distance geometry: numbers represent distance from the centre tile_

* The game prioritizes directions in the following order: west, east, south, north, south-west, south-east, north-west, north-east. This order must be preserved in the algorithm's [first-in-first-out (FIFO)](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)) queue and when checking for available/blocked neighbour tiles from the [collision map](Collision-map).

<table>
<tr>
    <td>7</td>
    <td>4</td>
    <td>8</td>
</tr>
<tr>
    <td>1</td>
    <td>0</td>
    <td>2</td>
</tr>
<tr>
    <td>5</td>
    <td>3</td>
    <td>6</td>
</tr>
</table>

_Direction priority order: 0 = centre, 1 = west, 2 = east, 3 = south, 4 = north, 5 = south-west, 6 = south-east, 7 = north-west, 8 = north-east_

## Simple code version
```java
while (!boundary.isEmpty() || !pending.isEmpty()) {
    Node node = boundary.peekFirst();
    Node p = pending.peek();   // return the minimum priority element without removing it

    if (p != null && (node == null || p.cost < node.cost)) {
        boundary.addFirst(p);
        pending.poll();   // remove the minimum priority element
    }

    node = boundary.removeFirst();

    if (node.position.equals(target)) {
        path = node.getPath();
        break;
    }

    int distance = WorldPointUtil.distanceBetween(node.position, target);
    long heuristic = distance + (long) WorldPointUtil.distanceBetween(node.position, target, 2);
    if (heuristic < bestHeuristic || (heuristic <= bestHeuristic && distance < bestDistance)) {
        path = node.getPath();
        bestDistance = distance;
        bestHeuristic = heuristic;
    }

    addNeighbors(node);
}
```