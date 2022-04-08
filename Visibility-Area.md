Defines a rectangular area which changes rendering behavior for specified items if the camera is within it.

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
Bit 0-1: Area behavior. 
&nbsp;&nbsp;0 = "Show hidden objects" (ignore cut planes of child objects when within area)
&nbsp;&nbsp;1 = "Hide objects" (don't render child objects when within area)
&nbsp;&nbsp;2 = "Show objects" (only render child objects when within area)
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
UIDs of the child objects of this area. Can reference both base items and aux items.
</td></tr>

</table>