The .layer file stores the associated editor layer of map items.^

Note that `edit_save_text` outputs the binary version of this file as well.

# Structure
The file begins with the usual [[header|Header]]. 

After this, it contains a [[token|Token]] referencing the map item, followed by one byte storing the layer. This is repeated until the EOF marker `0xFFFFFFFFFFFFFFFF`.

There are 9 layers, from 0 to 8 inclusively, but layer 0 is the layer to which items are assigned by default, so it is not stored in this file.


