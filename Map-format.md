This wiki contains some (unofficial) documentation for the map format of ETS2 and ATS.

I'll be using the output of the editor console command `edit_save_text` as a guideline. 

Nothing in this wiki is guaranteed to be 100% accurate; I'm just piecing things together as I go.

Updated for [[map version|Map format version]] 888 (game version 1.40).

## [[.mbd|mbd]]
The root of a map is the [[.mbd|mbd]] file `(mapname).mbd`. It contains various global settings such as the scale of the map.

## Sectors
The content of a map is divided into individual sectors stored in a subfolder with the same name as the map.
Each sector has a size of 4000×4000 units (1 unit = 1 meter) and consists of four files:

* the [.base, .aux and .snd](https://github.com/sk-zk/map-docs/wiki/base,-aux-and-snd) files, which contain the items and nodes of the sector.
 The structure of all three files is identical; the only difference is which item types they contain.
* the [[.data|data]] file, which contains the cosmetic stuff for [[Road]] and [[Prefab]]
 items specifically.
* the [[.desc|desc]] file, which contains data about the sector itself.

## Data types
There are two types I should explain:

The regular string type in this format is a Pascal string where the length prefix is a uint64.

A [[token]] is an 8-byte string-ish type of up to 12 characters from a limited charset. (If you've got a better description for this thing, let me know.) It's used as an identifier throughout the engine.

Everything else should be self-explanatory.