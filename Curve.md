Item file: aux

## Structure

### `struct kdop_item`
See [[kDOP item]].

Flags I know about:

Bit 0: Water reflection  
Bit 1: Ignore cut planes  
Bit 2: No collision  
Bit 3: Invert geometry  
Bit 4: Stepped geometry  
Bit 5: Perlin noise  
Bit 6: No shadows  
Bit 7: No mirror reflection  
Bit 16 to 19: Color variant, 1-indexed. 0 means the curve doesn't have any.  
Bit 20: Low poly vegetation  
Bit 21: Use linear path  
Bit 22: Detail vegetation  

### `token model`
Unit name of the curve model, as defined in `/def/world/curve_model.sii`.

[Here's the official documentation](https://modding.scssoft.com/wiki/Games/ETS2/Modding_guides/1.35#Curve_items) for curve units.

### `array_u64 node_uids`
UIDs of the backward and forward node.

### `float length`
Cached length of the segment.

The maximum length of a curve segment is 1000m.

### `u32 random_seed`
Seed for vegetation etc.

### `float stretch_coef`
Stretches the model along the path.

### `float scale`
Scale of the model. Doesn't affect vegetation models.

### `float fixed_step`
TODO. Doesn't affect vegetation models.

### `token terrain_material`
Terrain material for models like `terrain_decal_*m`.

### `u32 terrain_color`
Terrain color as RGBA.

### `token first_part`
### `token last_part`
### `token center_part_variation`
Sets the first part, last part and center part.

### `token model_look`
Look of the .pmd, if applicable.

### `u32 height_offset_count`
### `array_float height_offsets`
With this, you can set offsets for individual elements of the curve.

Offsets are applied to elements in order, so if you want the third element to have an offset of 5, for example, the content of the list should be [0; 0; 5].

The editor has no UI element for this feature (that I know of) except for a Reset Offsets button.