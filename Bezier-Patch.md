Item file: aux.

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

Bit 0: Ignore cut planes  
Bit 1: Water reflection  
Bit 2-3: Noise power. 0 = 100%; 1 = 50%; 2 = 0%.  
Bit 4: No detail vegetation  
Bit 5: Low poly vegetation  
Bit 6: No collision  
Bit 7: No terrain shadows  
Bit 8: Inner vegetation sphere space  
Bit 9: Smooth detail vegetation  
Bit 10: No vegetation collision
</td></tr>

<tr><td>
<strong><code>float3 control_point</code> x16</strong>
</td><td>
The positions of the 4x4 control points of the item, relative to its center.
</td></tr>

<tr><td>
<strong><code>u16 x_tess</code></strong><br>
<strong><code>u16 z_tess</code></strong>
</td><td>
Amount of terrain quad columns and rows the generated terrain will have.
</td></tr>

<tr><td>
<strong><code>float uv_rotation</code></strong>
</td><td>
UV rotation of terrain textures.
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of this item.
</td></tr>

<tr><td>
<strong><code>u32 rnd_seed</code></strong>
</td><td>
The seed used for placing vegetation.
</td></tr>

<tr><td>
<strong><code>struct vegetation</code></strong>
</td><td>
Vegetation, see [[Vegetation struct]]. <strong>Repeated three times.</strong>
</td></tr>

<tr><td>
<strong><code>u32 veg_sphere_count</code></strong><br>
<strong><code>array_struct veg_spheres</code></strong>
</td><td>
List of vegetation spheres. See [[Vegetation sphere struct]].
</td></tr>

<tr><td>
<strong><code>struct quad_info</code></strong>
</td><td>
Terrain data. See [[Quad info struct]]. <code>size_x</code> and <code>size_y</code> correspond to 
<code>x_tess</code> + 1 and <code>z_tess</code> + 1.
</td></tr>


</table>
