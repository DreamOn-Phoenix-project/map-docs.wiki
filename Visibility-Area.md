Item ID: 0x30 (48)  
Item file: base

## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>struct kdop_item</code></strong>
</td><td>

See [[kDOP item]].  

Flags:  
Bit 0-1: Area behavior. 0 = show hidden objects; 1 = hide objects; 2 = show objects
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of the item.
</td></tr>

<tr><td>
<strong><code>float width</code><br>
<code>float height</code></strong>
</td><td>
Width and height of the area, divided by 2.
</td></tr>

<tr><td>
<strong><code>u32 children_count</code><br>
<code>u64 child_uid</code> (repeated)</strong>
</td><td>
TODO
</td></tr>

</table>