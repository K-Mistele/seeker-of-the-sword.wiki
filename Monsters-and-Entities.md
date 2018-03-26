# World Tiles
## Overworld
* `f` - forest tile (traversable by player)
* `M` - mountain tile (not traversable by player)
* `o` - water tile (not traversable by player; with colors enabled)
* `.` - water tile (not traversable by player; without colors enabled)

## Dungeons / Generated Tiles
* `□` - structure tile (not traversable by player)
* `|` - vertical wall (not traversable by player)
* `-` - horizontal wall (not traversable by player)
* `w` - spikes (traversable by player, inflicts damage on player)
* `T` - sign (traversable by player, displays a message)
* `>`, `<`, `^`, `v` - directional ridge (traversable in only one direction)
* `[numerals 1 - 8]` - gateway tile (traversable by player, transports player to corresponding gateway tile)