The header of [[.mbd|mbd]], [[.base|base and aux]], [[.aux|base and aux]] and [[.data|data]] files contains the following:

<table>

<thead>
<th>Field(s)</th>
<th>Description</th>
</thead>

<tr><td>
<strong><code>u32 core_map_version</code></strong>
</td><td>
The [[map format version]]. The current version as of 1.36.1 is 876.
</td></tr>

<tr><td>
<strong><code>token game_id</code></strong>
</td><td>
Always <code>euro2</code>, in both ETS2 and ATS.
</td></tr>

<tr><td>
<strong><code>u32 game_map_version</code></strong>
</td><td>
Always 3. Don't know what this does.
</td></tr>

</table>