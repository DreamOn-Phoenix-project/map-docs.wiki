Each map item begins with a `kdop_item` with the following fields:

### `u32 item_type`
The [[item type ID|Item type IDs]].

### `u64 uid`
The UID of the item.

### `struct kdop`
The kDOP bounding box of the item, used for rendering and collision detection.

[See here](http://what-when-how.com/advanced-methods-in-computer-graphics/collision-detection-advanced-methods-in-computer-graphics-part-2/) for an explanation.

Calculating it properly in an external library requires loading the models
referenced in the item, and since you just can recalculate them in the editor
by pressing F8, I've decided to ignore them in TruckLib. 

If there are too many items with all values set to 0, the game will crash.

#### `array_float minimums`
#### `array_float maximums`
Five values each. 

### `u32 flags`
Even though this flag field is technically part of the `kdop_item`, 
it's the main flag field for every item, and most of them don't relate
to the bounding box in any way.

### `u8 view_dist`
View distance of the item in meters, divided by 10. Default is 400m. The maximum the game will let you use is 1500m.