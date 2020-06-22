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

Bit 0: No acc  
Bit 1: Water reflection  
Bit 2: Ignore cut planes  
Bit 3: No collision  
Bit 4: No shadows  
Bit 5: No mirror reflection  
Byte 1: [[DLC guard]]  
Byte 2: Color variant, 1-indexed. 0 means the scheme doesn't have any.  
</td></tr>

<tr><td>
<strong><code>token scheme</code></strong>
</td><td>
Unit name of the building scheme.
</td></tr>


<tr><td>
<strong><code>token look_override</code></strong>
</td><td>
Look of the building.
</td></tr>

<tr><td>
<strong><code>array_u64 node_uids</code></strong>
</td><td>
UIDs of the backward and forward node.
</td></tr>

<tr><td>
<strong><code>float length</code></strong>
</td><td>
Cached length of this segment, see [[Polyline item]].
</td></tr>

<tr><td>
<strong><code>u32 random_seed</code></strong>
</td><td>
Seed. Affects schemes that use vegetation.
</td></tr>

<tr><td>
<strong><code>float stretch_coef</code></strong>
</td><td>
Stretches the scheme along the path.<br>
For some buildings, this stretches the model; for others, it places the elements further apart.
</td></tr>

<tr><td>
<strong><code>u32 building_height_offset_count</code></strong><br>
<strong><code>array_float building_height_offsets</code></strong>
</td><td>
<p>With this, you can set offsets for individual elements of the building.</p>
<p>Offsets are applied to elements in order, so if you want the third element to have an offset of 5, for example, the content of the list should be [0; 0; 5].</p>
<p>The editor has no UI element for this feature (that I know of) except for a Reset Offsets button.</p>
</td></tr>

</table>
