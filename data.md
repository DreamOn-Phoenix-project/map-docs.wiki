The .data file of a sector contains properties of [[Road]] and [[Prefab]] items which are unimportant to game logic, such as terrain and vegetation.

## Structure

The file contains a [[Header]] followed by the .data payloads of the items. Each entry consists of 

* the UID of the item it's for, 
* the item data.

See [[Road#Data part]] and [[Prefab#Data part]] for more information.

The file ends with a UID of 0xFFFFFFFFFFFFFFFFF as EOF marker.