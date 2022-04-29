Item ID: 0x2F (47)  
Item file: aux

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
Bit 0: Water reflection  
Bit 1: Ignore cut planes  
Bit 2: No shadows  
Bit 3: No mirror reflections  
Bit 4: Low poly only  
Bit 5: No physics
</td></tr>

<tr><td>
<strong><code>string hookup_name</code></strong>
</td><td>
Name of the model type to spawn. Not sure where these are defined.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of the item.
</td></tr>

</table>