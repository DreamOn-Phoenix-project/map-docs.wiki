Each map item begins with a `kdop_item` with the following fields:

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u32 item_type</code></strong>
</td><td>
The [[item type ID|Item type IDs]].
</td></tr>

<tr><td>
<strong><code>u64 uid</code></strong>
</td><td>
The UID of the item.
</td></tr>

<tr><td>
<strong><h5><code>struct&nbsp;kdop</code></h5></strong>
</td><td>

The kDOP bounding box of the item, used for rendering and collision detection.

[See here](http://what-when-how.com/advanced-methods-in-computer-graphics/collision-detection-advanced-methods-in-computer-graphics-part-2/) for an explanation.

Calculating it properly in an external library requires loading the models
referenced in the item, and since you just can recalculate them in the editor
by pressing F8, I've decided to ignore them in TruckLib. 

If there are too many items with all values set to 0, the game will crash.

<table>
<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>
<tr><td>
<strong><code>array_float minimums</code></strong><br>
<strong><code>array_float maximums</code></strong>
</td><td>
Five values each.
</td></tr>
</table>

</td></tr>

<tr><td>
<strong><code>u32 flags</code></strong>
</td><td>
Even though this flag field is technically part of the <code>kdop_item</code>, 
it's the main flag field for every item, and a lot of them don't actually relate
to the bounding box in any way.
</td></tr>

<tr><td>
<strong><code>u8 view_dist</code></strong>
</td><td>
View distance of the item in meters, divided by 10. Default is 400m. The maximum the game will let you use is 1500m.
</td></tr>

</table>