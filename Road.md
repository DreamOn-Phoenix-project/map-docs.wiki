Structure of a road item. The item has a base part and a data part.

## Base part
### `struct kdop_item`
See [[kDOP item]].

Flags I know about are:

Bits 0 and 1: Left terrain noise   
Bits 2 and 3: Right terrain noise    
0 = 100%; 1 = 50%; 2 = 0%.

Bits 4 and 5: Left terrain transition  
Bits 6 and 7: Right terrain transition  
0 = 16; 1 = 8; 2 = 4; 3 = 32.

Bits 8 and 9: Left sidewalk size  
Bits 10 and 11: Right sidewalk size  
This is for the legacy system. 0 = 8m; 1 = 4m; 2 = 2m; 3 = 0m.

Bit 12: Right -> vegetation collision  
Bit 13: Left -> vegetation collision  
Bit 14: Water reflection  
Bit 15: Left hand traffic  
Bit 17: Right -> railings -> Invert railing  
Bit 18: Left -> railings -> Invert railing  
Bit 19: Is city road (legacy system flag)  
Bit 20: Right -> model 0 -> Shift  
Bit 21: Left -> model 0 -> Shift  
Bit 22: No AI vehicles  
Bit 24: High-poly road  
Bit 25: Hide in UI map  
Bit 26: No collision  
Bit 27: No boundary  
Bit 28: Right -> No detail vegetation  
Bit 29: Left -> No detail vegetation  
Bit 30: Stretch terrain  

### `u32 road_flags`
Road flags I know about are:

Bit 0: Low poly vegetation  
Bit 1: Superfine  
Bit 2: Ignore cut planes  
Bit 5: Right -> model 1 -> Shift  
Bit 6: Right -> model 1 -> Shift  
Bit 7: No terrain shadows  

Byte 1: DLC guard

Bit 17: Smooth detail vegetation  
Bit 18: Right -> model 0 -> Flip  
Bit 19: Right -> model 1 -> Flip  
Bit 20: Left -> model 0 -> Flip  
Bit 21: Left -> model 1 -> Flip  
Bit 22: Left -> shoulder blocked  
Bit 23: Right -> shoulder blocked  
Bit 24: Left -> railings -> double-sided  
Bit 25: Right -> railings -> double-sided  
Bit 26: Left -> railings -> center part only  
Bit 27: Right -> railings -> center part only  
Bit 28: GPS avoid

### `token road_look`
Unit name of the road.

### `token right_tmpl_variant`
### `token left_tmpl_variant`
Road variant on the right and left side. 
If the template isn't split into two lanes, the left side is not used.

### `token right_edge_right`
### `token right_edge_right`
### `token left_edge_right`
### `token left_edge_right`
Edge models.

### `token right_profile`
Terrain profile on the right side.

### `float right_profile_coef`
Terrain coefficient on the right side.

### `token left_profile`
### `float left_profile_coef`
Same as above for the left side.

### `token right_tmpl_look`
Road look on the right side, or the entire road if the template isn't split into two lanes.

### `token left_tmpl_look`
Road look on the left side.

### `token road_material`
Road material for legacy roads. Has no effect on template roads.

### `token right_railing`
### `s16 right_railing_offset`
### `token left_railing`
### `s16 left_railing_offset`
Railings and their offset, multiplied by 100. This is **repeated three times**, since there are
three models per side.

### `s32 right_road_height`
### `s32 left_road_height`
Road height offsets, multiplied by 100. If the road is not split into two lanes, the left offset only affects the left terrain.

### `u64 node0_uid`
### `u64 node1_uid`
The UIDs of the backward and forward nodes of the road.

### `float length`
Length of the road segment. See [[Polyline item]].

## Data part
