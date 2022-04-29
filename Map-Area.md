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

Bit 0:  Draw over  
Bit 1:  Draw outline  
Bit 3:  Type of map area:  
&nbsp;&nbsp;&nbsp;&nbsp;0 - Visual for color tiles in the minimap  
&nbsp;&nbsp;&nbsp;&nbsp;1 - Navigation for marking entrance of big rest areas etc.  
Bit 4: Secret area

Byte 1: [[DLC guard]]


</td>
</tr>

<tr>
<td>
<strong><code>u32 node_count</code></strong><br>
<strong><code>array_u64 node_uids</code></strong>
</td>
<td>
<p>UIDs of the nodes of the polygon.</p>
</td>
</tr>


<tr>
<td>
<strong><code>u32 color</code></strong>
</td>
<td>
Color of highlighted area in GPS navigation and UI map.  

0 - Road; 1 - Light; 2 - Dark; 3 - Green.
</td>
</tr>

</table>