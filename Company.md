A [[prefab slave item|Prefab#u32-slave_count]] for company prefabs.

Item file: base.

## Structure
### `struct kdop_item`
See [[kDOP item]].

Flags I know about:

Bit 31: Always 1.

### `token company_name`
Name of the company.

### `token city_name`
The city this company is in, as defined in `/def/city.sii`.

If the company is not inside a [[City]] item, the game will complain about it: "Company at position x;y;z is not inside city area".

### `u64 prefab_uid`
The UID of the prefab this item is linked to.

### `u64 node_uid`
The UID of the main node of this item.

This node is linked to the CompanyPoint spawn point type of the prefab model.

### `u32 node_count`
### `array_u64 node_uids`

Repeated six times, with UIDs of nodes which represent the following spawn point types:

* UnloadEasy
* UnloadMedium
* UnloadHard
* Trailer
* (unknown)
* LongTrailer