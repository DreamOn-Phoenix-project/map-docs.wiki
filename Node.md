## Structure

### `u64 uid`
The UID of the node.

### `fixed3 position`
The position of the node (global, not relative to the sector) multiplied by 256. 

### `quaternion rotation`
The rotation of the node.

### `u64 backward_item_uid`
### `u64 forward_item_uid`
UIDs of the backward and forward items. 

For polyline items such as roads, the backward item is the road "behind" the node and
the forward item is the road "in front of" the node in direction of the road.

For prefabs, nodes with nothing attached to them hold the prefab as forward item. When something is attached to them, the prefab becomes the backward item and the attached item becomes the forward item - unless it's the origin node, where it's the other way around because it's a red node.

For single node items, the item is the forward item.

### `u32 flags`
Flags I know of are:  

Bit 0: Is red node  
Bit 1: Is country border  
Bit 2: Free rotation  
Byte 1: Forward country  
Byte 2: Backward country

Country IDs can be found in `/def/country`.