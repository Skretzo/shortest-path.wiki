## Algorithm
OSRS appears to be using the [Breadth-first search (BFS)](https://en.wikipedia.org/wiki/Breadth-first_search) graph algorithm for calculating paths. The plugin is thus implementing BFS to attempt to accurately recreate the same paths as the in-game character would follow.

However, OSRS pathfinding requires certain considerations and small modifications to traditional BFS:
* The game is using [Chebyshev distance (also known as chessboard distance)](https://en.wikipedia.org/wiki/Chebyshev_distance) for movement, meaning that the distance to directly adjacent tiles and diagonally adjacent tiles both have a length of 1. Consequently, each game tile has 8 neighbour tiles instead of 4.
* The game prioritizes directions in the following order: west, east, south, north, south-west, south-east, north-west, north-east. This order must be preserved in the algorithm's [first-in-first-out (FIFO)](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)) queue.