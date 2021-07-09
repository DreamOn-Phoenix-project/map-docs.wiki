Item ID: 0x2A (42)  
Item file: base

## Structure
<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr>
<td>
<strong><code>struct kdop_item</code></strong>
</td>
<td>
See [[kDOP item]].

Flags:

Bit 0:  Draw over.  
Bit 1:  Draw outline.  
Bit 3:  Type of map area. Visual (0) for color tiles in the minimap. Navigation (1) for marking entarnce of bir rest areas etc.  

Byte 1: [[DLC guard]]
</td>
</tr>

<tr>
<td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uids</code></strong>
</td>
<td>
<p>Polygon points.</p>
</td>
</tr>


<tr>
<td>
<strong><code>u32 color</code></strong>
</td>
<td>
Color of highlited area in GPS navigation and map.  

0 - Road; 1 - Light; 2 - Dark; 3 - Green.
</td>
</tr>

</table>