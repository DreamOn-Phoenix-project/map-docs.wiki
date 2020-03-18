The .mbd file is the root of a [[map|Map Format]] and contains the following:

### [[Header]]
See [[Header]].

### `u64 editor_map_id`
Not sure what this does. Seems to change with each editor session.

### `struct start_placement`
Sets the start position for preview mode.
#### `float4 position`
Start position. This field doesn't use global coords and I haven't yet figured out how to translate between them.
#### `quaternion rotation`
Start rotation. 

### `u32 game_tag`
Don't know. Always 2998976734?

### `float time_compression_normal`
Sets the map scale outside cities.

###  `float time_compresion_city`
Sets the map scale inside cities.

### `u8 europe_map_ui_corrections`
Boolean. Is enabled for europe.mbd. Nobody seems to know what this does exactly.