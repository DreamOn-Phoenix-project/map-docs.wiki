A [[prefab slave item|Prefab#u32-slave_count]] which is placed for the BusStation spawn point type of a prefab model.

Item file: base.

## Structure
### `struct kdop_item`
See [[kDOP item]].

Flags I know about:

Bit 31: Always 1.

### `token city_name`
The city this is a bus stop for, as defined in `/def/city.sii`.

The map must contain a [[City]] item with the same token, or the game will log the error "Failed to find city for bus stop".

### `u64 prefab_uid`
The UID of the prefab this item is linked to.

### `u64 node_uid`
The UID of the node of this item.