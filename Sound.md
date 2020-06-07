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

Flags I know about: None.
</td></tr>

<tr><td>
<strong><code>token snd_data</code></strong>
</td><td>
Unit name, as defined in `/def/world/sound_item_data.sii`.
</td></tr>

<tr><td>
<strong><code>float min_distance</code></strong>
</td><td>
Full intensity radius.
</td></tr>

<tr><td>
<strong><code>float max_distance</code></strong>
</td><td>
Activation distance.
</td></tr>


<tr><td>
<strong><code>u32 sound_flags</code></strong>
</td><td>
Bit 0: 3D<br>
Bit 1: Looped<br> 
Bit 2: Stream
</td></tr>

<tr><td>
<strong><code>u64 node_uid</code></strong>
</td><td>
UID of the node of the item.
</td></tr>

</table>