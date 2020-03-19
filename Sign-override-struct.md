### `u32 id`
The ID of the sign item being changed, as defined by its `sign_board_template`.

### `token area_name`
The name of the sign area that is being changed (e.g. "ml7"), as defined by its `sign_template_board_binding`.

### `u32 attribute_count`
### `array_struct attributes`
Overridden attributes of this sign item.

**For each attribute:**

#### `u16 type`
Data type.

* 1 = sbyte  
* 2 = int32  
* 3 = uint32  
* 4 = float  
* 5 = string  
* 6 = uint64  

#### `u32 index`
Index of the overridden attribute in the sign item's `sign_template_*` definition.

#### `[?] [?]value`
The new value of the attribute, with the type specified above.

