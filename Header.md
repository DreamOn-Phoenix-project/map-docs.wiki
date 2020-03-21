The header of .mbd, .base, .aux and .data files contains the following:

#### `u32 core_map_version`
The [[map format version]]. The current version as of 1.36.1+ is 876.

#### `token game_id`
Always "euro2", in both ETS2 and ATS.

#### `u32 game_map_version`
Always 3. Don't know what this does.