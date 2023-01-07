Transports are in-game actions that take the player from one tile to another through objects or by skipping in-between tiles. Examples include agility shortcuts, boats, ships, canoes, teleportation levers, portals, caves or fairy rings.

## Information about the transports data

The data is stored in text files as rows and columns of linked tiles and associated metadata.

* Agility shortcuts, passages, ladders, staircases, doors: [transports.txt](https://github.com/Skretzo/shortest-path/blob/transport-distance/src/main/resources/transports.txt)

| Start<br>X Y Z | Destination<br>X Y Z | Option Target ID | Skill requirements | Item requirements | Quest requirements | Travel time |
| ----------- | ----------- | --------------------------------- | ---------- | -------------- | --------------- | - |
| 3142 3513 0 | 3137 3516 0 | Climb-into Underwall tunnel 16530 | 21 Agility |                |                 | 7 |
| 3137 3516 0 | 3142 3513 0 | Climb-into Underwall tunnel 16529 | 21 Agility |                |                 | 7 |
| 3303 3117 0 | 3304 3115 0 | Go-through Shantay pass 4031      |            | 1 Shantay pass |                 |   |
| 3304 3117 0 | 3304 3115 0 | Go-through Shantay pass 4031      |            | 1 Shantay pass |                 |   |
| 2877 3482 0 | 2876 9878 0 | Climb-down Stairs 57              |            |                | Fishing Contest |   |
| 2876 9879 0 | 2877 3482 0 | Climb-up Stairs 56                |            |                | Fishing Contest |   |
| 3228 3224 2 | 3228 3224 1 | Climb-down Ladder 16679           |            |                |                 | 2 |
| 3228 3224 1 | 3228 3224 2 | Climb-up Ladder 16684             |            |                |                 | 2 |

* Boats, ships, canoes: [boats.txt](https://github.com/Skretzo/shortest-path/blob/transport-distance/src/main/resources/boats.txt)

| Start<br>X Y Z | Destination<br>X Y Z | Option Target ID | Skill requirements | Item requirements | Quest requirements | Travel time |
| ----------- | ----------- | -------------------------------- | -------------- | ------------ | -------- | -- |
| 3029 3217 0 | 2956 3146 0 | Pay-fare Captain Tobias 3644     |                | 30 Coins     |          | 10 |
| 2956 3146 0 | 3029 3217 0 | Pay-Fare Customs officer 3648    |                | 30 Coins     |          | 10 |
| 3132 3510 0 | 3109 3415 0 | Paddle Canoe Canoe Station 12166 | 12 Woodcutting | 1 Bronze axe |          | 30 |
| 3132 3510 0 | 3199 3344 0 | Paddle Canoe Canoe Station 12166 | 27 Woodcutting | 1 Bronze axe |          | 30 |
| 3680 3536 0 | 2162 5114 1 | Talk-to Pirate Pete 601          |                |              | Rum Deal |  9 |
| 2162 5114 1 | 3680 3536 0 | Talk-to Pirate Pete 602          |                |              | Rum Deal |  9 |

* Teleportation levers and portals: [teleports.txt](https://github.com/Skretzo/shortest-path/blob/transport-distance/src/main/resources/teleports.txt)

| Start<br>X Y Z | Destination<br>X Y Z | Option Target ID | Skill requirements | Item requirements | Quest requirements | Travel time |
| ----------- | ----------- | ----------------------- | - | - | - | - |
| 2595 3087 2 | 3109 3159 0 | Enter Magic Portal 2156 |   |   |   | 1 |
| 2595 3088 2 | 3109 3159 0 | Enter Magic Portal 2156 |   |   |   | 1 |
| 2561 3311 0 | 3154 3924 0 | Pull Lever 1814         |   |   |   | 5 |
| 3153 3923 0 | 2562 3311 0 | Pull Lever 1815         |   |   |   | 5 |

* Fairy rings: [fairy_rings.txt](https://github.com/Skretzo/shortest-path/blob/transport-distance/src/main/resources/fairy_rings.txt)

| X    | Y    | Z | Fairy code      | Skill requirements | Item requirements | Quest requirements |
| ---- | ---- | - | --------------- | ------------------ | ----------------- | ------------------ |
| 2412 | 4434 | 0 | ZANARIS         |                    |                   |                    |
| 2700 | 3247 | 0 | AIR             |                    |                   |                    |
| 2328 | 4426 | 0 | AIR_DLR_DJQ_AJS |                    |                   |                    |
| 2650 | 4730 | 0 | BJR             |                    |                   | Holy Grail         |

## Gathering the transports data

* The official OSRS Wiki has crowdsourced objects and NPCs with associated transportation methods.
* Manual collection of transportation start and end tiles based on in-game testing.