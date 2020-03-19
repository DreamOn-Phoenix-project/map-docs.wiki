Item file: aux.

## Structure

### `struct kdop_item`
See [[kDOP item]].

Flags I know of are:

Bit 0: Use curved path  
Bit 1: Active during day  
Bit 2: Active during night  
Bit 3: Bounce at end  
Bit 4: Follow dir  
Bit 5: Water reflection  
Bit 6: Ignore cut planes  
Bit 7: Ignore bounding volume  
Bit 9: Don't use sound  
Bit 10: Active during nice weather  
Bit 11: Active during bad weather  
Bit 12: Prefer nonmovable animation  
Bit 13: Uniform item placement  
Bit 14: Keep orientation on bounce  

Removed flags:  
Bit 8: Pedestrian

### `u32 tags_count`
### `array_token item_tags`
List of tags.

### `token mover_model`
### `token look`
Self-explanatory.

### `float speed`
Speed of the objects. Not sure about the unit.

### `float end_delay`
Sets for how long objects pause at the end of the path, in seconds.

### `float width`
The width of the path.

### `u32 count`
Amount of objects on the path.

### `u32 lengths_count`
### `array_float lengths`
The length of each individual segment. 

As far as I'm aware, Movers use a Catmull-Rom spline for curved paths. I haven't yet looked into what happens when a node has Free Rotation enabled.

### `u32 node_count`
### `array_u64 node_uids`
The UIDs of the mover's nodes. 

The path of the item is determined solely by the order of nodes in this list.