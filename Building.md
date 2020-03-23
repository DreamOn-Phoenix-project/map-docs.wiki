Item file: aux

## Structure

### `struct kdop_item`
See [[kDOP item]].

Flags I know about:

Bit 0: No acc  
Bit 1: Water reflection  
Bit 2: Ignore cut planes  
Bit 3: No collision  
Bit 4: No shadows  
Bit 5: No mirror reflection  
Byte 1: [[DLC guard]]  
Byte 2: Color variant, 1-indexed. 0 means the scheme doesn't have any.  

### `token scheme`
Unit name of the building scheme.

### `token look_override`
Look of the building.

### `array_u64 node_uids`
UIDs of the backward and forward node.

### `float length`
Cached length of this segment, see [[Polyline item]].

### `u32 random_seed`
Seed. Affects schemes that use vegetation.

### `float stretch_coef`
Stretches the scheme along the curve.

For some buildings, this stretches the model; for others, it places the elements further apart.

### `u32 building_height_offset_count`
### `array_float building_height_offsets`
With this, you can set offsets for individual elements of the building. 

Offsets are applied to elements in order, so if you want the third element to have an offset of 5, for example, the content of the list should be [0; 0; 5]. 

The editor has no UI element for this feature - all it has is a button labeled "reset offsets" which does nothing.

