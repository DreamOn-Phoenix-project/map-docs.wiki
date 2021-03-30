The .mbd file ("map binary data") is the root of a [[map|Map Format]] and contains the following:

## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong>Header</strong>
</td><td>
See [[Header]].
</td></tr>

<tr><td>
<strong><code>u64 editor_map_id</code></strong>
</td><td>
Not sure what this does. Seems to change with each editor session.
</td></tr>

<tr><td>
<strong><code>struct start_placement</code></strong>
</td><td>
<p>Sets the start position for preview mode.</p>

<table>
<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>float4 position</code></strong>
</td><td>
Start position. This field doesn't use global coords and I haven't yet figured out how to translate between them.
</td></tr>

<tr><td>
<strong><code>quaternion rotation</code></strong>
</td><td>
Start rotation.
</td></tr>
</table>

</td></tr>

<tr><td>
<strong><code>u32 game_tag</code></strong>
</td><td>
Don't know. Always 0xB2C0C0DE (2998976734)?
</td></tr>

<tr><td>
<strong><code>float time_compression_normal</code></strong>
</td><td>
Sets the map scale outside cities.
</td></tr>

<tr><td>
<strong><code>float time_compresion_city</code></strong>
</td><td>
Sets the map scale inside cities.
</td></tr>

<tr><td>
<strong><code>u8 europe_map_ui_corrections</code></strong>
</td><td>
Boolean. Is enabled in <code>europe.mbd</code>. Nobody seems to know what this does exactly but
I'm guessing it might be related to Britain having a different scale in ETS2.
</td></tr>

</table>
