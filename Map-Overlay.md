Item ID: 0x12 (18)  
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

Bit 0-7:  Hide for zoom level 0-7 respectively

Byte 1: [[DLC guard]]  

Byte 2: Overlay type.  
&nbsp;&nbsp;&nbsp;&nbsp;0 - Road name: item will display an image;  
&nbsp;&nbsp;&nbsp;&nbsp;1 - Parking: item will display a rest area symbol;  
&nbsp;&nbsp;&nbsp;&nbsp;2 - City name: item will display the name of a city like a City item;  
&nbsp;&nbsp;&nbsp;&nbsp;4 - User text: item will display user text

Bit 19: Secret overlay
</td>
</tr>

<tr>
<td>
<strong><code>token look_name</code></strong><br>
</td>
<td>
The road name image / city name to use.
</td>
</tr>


<tr>
<td>
<strong><code>u64 node_uid</code></strong>
</td>
<td>
The UID of the node of this item.
</td>
</tr>

</table>