The .base and .aux files contain the items and nodes of a sector. The structure of the two files is identical; the only difference is which item types they contain.

### [[Header]]
See [[Header]].

### `u32 item_count`
### `array_struct items`
Contains the items of the sector.

.base contains the following item types: 
[[Bus Stop]], [[City]], [[Company]], [[Cut Plane]], [[Ferry]], [[Garage]], [[Map Area]], 
[[Map Overlay,]] [[Prefab]], [[Road]], [[Service]], [[Sign]] (if it has a traffic rule), 
[[Traffic Area]], [[Trajectory]], [[Trigger]].

.aux contains the following item types:
[[Animated Model]], [[Bezier Patch]], [[Building]], [[Camera Point]], [[Compound]], [[Curve]], 
[[Far Model]], [[Hinge]], [[Model]], [[Mover]], [[No Weather Area]],
[[Sign]] (if it doesn't have a traffic rule), [[Sound]], [[Terrain]], [[Walker]].

Each entry starts with a [[`kdop_item`|k-DOP item]], followed by item-specific data.

### `u32 node_count`
### `array_struct nodes`

Contains the [[nodes|Node]] of the sector.