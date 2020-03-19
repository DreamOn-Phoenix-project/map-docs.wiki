Item file: aux.

## Structure

### `struct kdop_item`
See [[kDOP item]].

Flags I know about are:

Bit 0: Left hand traffic  
Bit 1: Water reflection  
Bit 2: Ignore cut planes  
Bit 3: No model hookups  

Bit 4 and 5: Static LOD  
0 = Default; 1 = LOD from 50m; 2 = LOD from 100m  

Bit 12: Detail vegetation  
Bit 13: No collision  
Bit 14: No shadows  
Bit 15: No mirror reflection  

### `token model`
### `token model_look`
### `token model_variant`
Self-explanatory.

### `u32 add_parts_count`
### `array_token add_parts`
List of enabled additional parts.

### `u64 node_uid`
UID of the node of this item.

### `float scale_x`
### `float scale_y`
### `float scale_z`
Relative scale of the model.

### `token terrain_material`
Apparently, there are models with terrain?

### `u32 terrain_color`
Color for said terrain; as RGBA.