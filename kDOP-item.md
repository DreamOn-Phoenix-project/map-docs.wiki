Each map item begins with a `kdop_item` with the following fields:

### `u32 item_type`
The [[item type ID|Item type IDs]].

* Terrain = 0x01  
* Building = 0x02  
* Road = 0x03  
* Prefab = 0x04  
* Model = 0x05  
* Company = 0x06  
* Service = 0x07  
* CutPlane = 0x08  
* Mover = 0x09  
* NoWeatherArea = 0x0B  
* City = 0x0C  
* Hinge = 0x0D  
* AnimatedModel = 0x0F  
* MapOverlay = 0x12  
* Ferry = 0x13  
* Sound = 0x15  
* Garage = 0x16  
* CameraPoint = 0x17  
* Walker = 0x1C  
* Trigger = 0x22  
* FuelPump = 0x23  
* Sign = 0x24  
* BusStop = 0x25  
* TrafficArea = 0x26  
* BezierPatch = 0x27  
* Compound = 0x28  
* Trajectory = 0x29  
* MapArea = 0x2A  
* FarModel = 0x2B  
* Curve = 0x2C 

### `u64 uid`
The UID of the item.

### `struct kdop`
The kDOP bounding box of the item, used for rendering and collision detection.

Calculating it properly in an external library requires loading the models
referenced in the item, and since you can recalculate them in the editor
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