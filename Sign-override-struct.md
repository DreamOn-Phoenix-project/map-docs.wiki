## Structure

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u32 id</code></strong>
</td><td>
The ID of the sign item being changed, as defined by its <code>sign_board_template</code>.
</td></tr>

<tr><td>
<strong><code>token area_name</code></strong>
</td><td>
The name of the sign area that is being changed (e.g. "ml7"), as defined by its <code>sign_template_board_binding</code>.
</td></tr>

<tr><td>
<strong><code>u32 attribute_count</code></strong><br>
<strong><code>array_struct attributes</code></strong>
</td><td>
<p>Overridden attributes of this sign item.</p>
<p><strong>For each attribute:</strong></p>

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u16 type</code></strong>
</td><td>
Data type.

* 1 = sbyte  
* 2 = int32  
* 3 = uint32  
* 4 = float  
* 5 = string  
* 6 = uint64  
</td></tr>

<tr><td>
<strong><code>u32 index</code></strong>
</td><td>
Index of the overridden attribute in the sign item's <code>sign_template_*</code> definition.
</td></tr>

<tr><td>
<strong><code>[?] [?]value</code></strong>
</td><td>
The new value of the attribute, with the type specified above.
</td></tr>

</table>

For reasons unbeknownst to mankind, line breaks in strings are encoded as `<br>`. As in, the actual string `<br>`, as if it was an HTML file. 

</td></tr>

</table>