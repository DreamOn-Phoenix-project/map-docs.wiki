The .data file of a sector contains properties of [[Road]] and [[Prefab]] items which are unimportant to game logic, such as terrain and vegetation.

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
<strong><code>u64 uid</code></strong><br>
<strong><code>struct&nbsp;payload</code></strong>
</td><td>
<p>The UID of the referenced map item followed by its .data payload. See [[Road#Data part]] and [[Prefab#Data part]] for details.</p>
<p>This is repeated until <code>uid</code> is the EOF marker <code>0xFFFFFFFFFFFFFFFFF</code>.</p>
</td></tr>

</table>