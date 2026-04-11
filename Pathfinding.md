## Algorithm
OSRS appears to be using the [Breadth-first search (BFS)](https://en.wikipedia.org/wiki/Breadth-first_search) graph algorithm for calculating paths. The plugin is thus implementing BFS to attempt to accurately recreate the same paths as the in-game character would follow. Additionally, it uses a [priority queue](https://en.wikipedia.org/wiki/Priority_queue) to handle transports (e.g. teleports), which makes the full algorithm BFS + [Dijkstra](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm).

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
Below is a simplified version of the code for the pathfinding algorithm. `boundary` is a first-in-first-out (FIFO) queue to handle the BFS for standard walking, while `pending` is a priority queue to handle the Dijkstra for transports (e.g. teleports and boats). The pending transports are ordered based on cumulative minimum cost, which is based on the number of ticks (0.6 seconds) it takes to use the transport and the cost of the previous node. Whichever node from the FIFO boundary queue or pending priority queue has the lowest cost will be the next node to visit in the search. If the current node position is the same as the target destination the search stops. Otherwise it will continue until all reachable tiles have been explored. The logic with `remainingDistance` (which uses [Euclidean squared distance](https://en.wikipedia.org/wiki/Euclidean_distance#Squared_Euclidean_distance)), `travelledDistance` (which uses Chebyshev distance) and `x` and `y` coordinates is only used to resolve ties when the target destination is unreachable. This is necessary because the game will no longer prioritize straight-line movement over diagonal movement when trying to get as close as possible to the target destination. Finally, the neighbours of the current node are added in the west, east, ... , north-east prioritization order to the FIFO boundary queue or pending priority queue depending on whether they are standard nodes or transport nodes.
```java
while (!boundary.isEmpty() || !pending.isEmpty()) {
    Node node = boundary.peekFirst();
    Node p = pending.peek();   // return the minimum priority element without removing it

    if (p != null && (node == null || p.cost < node.cost)) {
        node = pending.poll();   // remove and return the minimum priority element
    } else {
        node = boundary.removeFirst();
    }

    updateWildernessLevel(node);

    if (node.position.equals(target)) {
        path = node.getPath();
        break;
    }

    int travelledDistance = node.cost;
    int x = node.positionX;
    int y = node.positionY;
    int dx = target.positionX - x;
    int dy = target.positionY - y;
    int remainingDistance = dx * dx + dy * dy;
    if ((remainingDistance < bestRemainingDistance) ||
        (remainingDistance == bestRemainingDistance && travelledDistance < bestTravelledDistance) ||
        (remainingDistance == bestRemainingDistance && travelledDistance == bestTravelledDistance && x < bestX) ||
        (remainingDistance == bestRemainingDistance && travelledDistance == bestTravelledDistance && x == bestX && y < bestY)) {
        path = node.getPath();
        bestRemainingDistance = remainingDistance;
        bestTravelledDistance = travelledDistance;
        bestX = x;
        bestY = y;
    }

    addNeighbors(node);
}
```