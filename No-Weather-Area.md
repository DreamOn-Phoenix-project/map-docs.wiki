Item ID: 0x0B (11)  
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
See [[kDOP item]].<br>
No flags for this item as far as I'm aware.
</td></tr>

<tr><td>
<strong><code>float width</code></strong><br>
<strong><code>float height</code></strong>
</td><td>
Width and height of the area. Multiplied by 2.
</td></tr>

<tr><td>
<strong><code>s32 fog_mask_preset_id</code></strong>
</td><td>

Changes fog behavior within the area.

0 = no change  
1 = Indoor  
2 = Tunnel  
3 = Overpass  
4 = Open area
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of this item.
</td></tr>

<table>