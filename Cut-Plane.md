Item file: base.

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

Bit 0: One side only  
Bit 1: Rotated limits  
Byte 2: Start node angle as sbyte; divided by 3; must be between -180 and 180.  
Byte 3: End node angle; same as above.

<tr><td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uids</code></strong>
</td><td>
UIDs of nodes of this item.
</td></tr>

</table>
