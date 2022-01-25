Each map item begins with a `kdop_item` defining its type, UID, and bounding box, as well as holding various flags.

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u32&nbsp;item_type</code></strong>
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
See [[kDOP bounding box]].
</td></tr>

<tr><td>
<strong><code>u32 flags</code></strong>
</td><td>
Even though this flag field is technically part of the <code>kdop_item</code>, 
it's the main flag field for every item, so many of these flags don't actually relate
to the bounding box itself in any way.
</td></tr>

<tr><td>
<strong><code>u8 view_dist</code></strong>
</td><td>
View distance of the item in meters, divided by 10. Default is 400m. The maximum the game will let you use is 1500m.
</td></tr>

</table>