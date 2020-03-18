The .desc file of a sector. Note that this is the only file which does not contain the usual [[header]].

### `u32 sector_desc_version`
Currently 2.

### `fixed2 min_boundary`
### `fixed2 max_boundary`
Not sure what these are for. Has something to do with items sticking out the edges of the sector bounds, I think.
Default values are (0,0) and (4000,4000).

### `u32 flags`
Sectors have flags apparently, but I've never come across one.

### `token climate_profile`
Climate profile to use for this sector. Default value is "default". Climates are defined in /def/climate.sii.
